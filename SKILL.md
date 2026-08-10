---
name: runanywhere-ai
description: Integrate RunAnywhere on-device AI across all eight SDKs: Swift (iOS/macOS), Kotlin (Android), Web (WebAssembly), React Native, Flutter, Python (alpha), Electron (preview), and the rcli terminal CLI. Covers LLM text generation, VLM vision (all platforms), STT, TTS, VAD, voice agents, embeddings, reranking, RAG, image generation, and LoRA adapters, running on llama.cpp (GGUF), MLX, sherpa/ONNX, Qualcomm Hexagon NPU, Apple Neural Engine, and Core ML. Use when implementing offline AI features, local LLM inference, on-device speech processing, privacy-first AI, vision language models, or when mentions of "RunanywhereAI", "on-device AI", "local inference", "offline AI", "GGUF models", "llama.cpp", "MLX", "rcli", "VLM", or "on-device vision" appear.
---

# RunAnywhere AI Integration

RunAnywhere is one C++ core (`runanywhere-commons`) behind a stable `rac_*` C ABI, with eight thin SDK bindings on top. Business logic lives in the core, so every SDK exposes the same public surface: one namespace per capability, one verb per action, one `initialize` call.

Inference is offline by default. The network is used only to download models. An API key plus the RunAnywhere Console control plane (auth, OTA model deployment, telemetry) and the optional Cloud hybrid-STT engine are strictly opt-in.

## Choose a platform

| Platform | Status | Reference |
|----------|--------|-----------|
| Swift (iOS 17.5+, macOS 14.5+) | Stable | [swift.md](references/swift.md) |
| Kotlin (Android API 24+) | Stable | [kotlin.md](references/kotlin.md) |
| Web (Chromium, Safari, Firefox) | Beta | [web.md](references/web.md) |
| React Native (iOS, Android) | Beta | [react-native.md](references/react-native.md) |
| Flutter (iOS, Android) | Beta | [flutter.md](references/flutter.md) |
| Python (Windows, macOS, Linux) | Alpha | [python.md](references/python.md) |
| rcli terminal CLI (macOS, Linux, Windows) | Stable | [cli.md](references/cli.md) |
| Electron (Windows x64, Linux x64) | Preview | no reference file, see below |

**Electron.** `@runanywhere/electron` is an unpublished preview: `private: true`, package version `0.1.0`, not on npm. It is an N-API addon over the `rac_*` C ABI that runs inference in an Electron utility process and streams results to the renderer over a `MessagePort`. Build it from source in `sdk/runanywhere-electron` (`npm install && npm run build && npm run bundle:native`), and point at a custom native build with `RUNANYWHERE_NATIVE_PATH`. The API is post-#605: `RunAnywhere.initialize()`, then `RunAnywhere.llm.generateStream(prompt, { model })` yielding `token` and `completed` events. `RunAnywhereMain.connect(webContents)` is local IPC inside one app, unrelated to LAN Connect. Contract caveat: bridged streams cannot be consumed with `for await` across `contextBridge`, call `next()`. `RunAnywhere.images` throws on this SDK. Read `sdk/runanywhere-electron/README.md` before writing code.

**Commons.** `sdk/runanywhere-commons` is the internal C/C++ core, explicitly not a consumer-facing SDK. Do not write integration code against it. It matters only as context: the engine plugin registry, hardware-aware routing, the primitive/vtable capability table, and the fact that RAG and the voice agent are composed pipelines rather than core primitives. Cross-SDK API audit snapshots live in `sdk/runanywhere-commons/docs/PublicApi{Swift.swift,Kotlin.kt,Web.ts,ReactNative.ts,Flutter.dart}`, but they were last regenerated before #605 and still show the flat pre-namespace surface; trust the SDK source over them.

## Version line and publish lag

All SDKs ship on one version line. The monorepo `VERSION` is `0.20.14`. PR #605 ("Align the public API across all eight SDKs", merge commit `a9b542f`) made the namespace API canonical everywhere; the first tag containing it is `v0.20.13`.

**What is actually installable today matters more than the repo state.** Most published artifacts still lag #605 and ship only the older flat verbs.

| Platform | Install channel | Latest published | Namespace API installable? |
|----------|-----------------|------------------|----------------------------|
| Swift | SPM `github.com/RunanywhereAI/runanywhere-sdks`, `from: "0.20.14"` | 0.20.14 | Yes |
| Kotlin | Maven Central `io.github.sanchitmonga22:runanywhere-{sdk,llamacpp,onnx}` | 0.20.12 | No, pre-#605 |
| Web | npm `@runanywhere/web`, `@runanywhere/web-llamacpp`, `@runanywhere/web-onnx` | 0.20.10 | No, pre-#605 |
| React Native | npm `@runanywhere/core`, `@runanywhere/llamacpp`, `@runanywhere/onnx`, `@runanywhere/mlx` | 0.20.10 | No, pre-#605 |
| Flutter | pub.dev `runanywhere`, `runanywhere_llamacpp`, `runanywhere_onnx`, `runanywhere_mlx` | 0.20.10 | No, pre-#605 |
| Python | not on PyPI, source install only | source tree 0.20.14 | Yes, source only |
| Electron | not on npm, build from source | source tree, package `0.1.0` | Yes, source only |
| rcli | `brew install runanywhereai/tap/rcli`, or install script | 0.20.10 via Homebrew | No via brew; the install script resolves the latest release |

Rules that follow from this:

- Swift is the only platform where the namespace API is installable from a published artifact today.
- Pin the core package and every backend package to the **same** version. Backends declare peer dependencies on the core.
- Each platform reference documents the namespace API in its body and carries a "Deprecated surface" appendix with the flat verbs that work on that platform's currently published version. Read the appendix before writing code against an npm/Maven/pub install.
- `pip install runanywhere` currently fails. PyPI returns 404 as of 2026-08-10 despite what the SDK README says.
- Check [Releases](https://github.com/RunanywhereAI/runanywhere-sdks/releases) and re-verify the registry at integration time.

## The namespace API

Every SDK exposes the same fourteen namespaces off `RunAnywhere`:

`llm` · `vlm` · `stt` · `tts` · `vad` · `embeddings` · `rerank` · `images` · `diarization` · `segmentation` · `voice` · `rag` · `models` · `lora`

Plus `cua` (computer-use action parser; `RunAnywhere.CUA` on Swift). `agents`, `wakeword`, and `realtime` are deliberately **not** part of the surface on any platform. There is no wake-word support.

`RunAnywhere.capabilities()` is the truth source for what an installed build can execute. It is generated from backend probes, not from namespace presence (React Native's and Kotlin's are still static per-build manifests), and it lists unavailable modalities with a reason. Call it before branching on a capability instead of catching a generic failure. Available on all SDKs (partial on Electron, not applicable to rcli).

The three-step pattern still holds and now extends to the new SDKs: **initialize, download and load a model, then generate/transcribe/synthesize.** Generation verbs auto-load and auto-download whatever `options.model` names, so `models.download` and `models.load` exist mainly to pay that cost when you choose to.

## Quick reference

| Task | Call | Availability |
|------|------|--------------|
| Initialize | `RunAnywhere.initialize(...)` (Kotlin also takes `context`) | All |
| Tear down | `RunAnywhere.reset()` | All SDKs |
| Probe the build | `RunAnywhere.capabilities()` | All SDKs (partial on Electron) |
| Register a backend | `LlamaCPP.register()` / `ONNX.register()` from the matching backend package | Swift, Kotlin, Web, RN, Flutter. Flutter spells them `LlamaCpp` and `Onnx`. Web is awaited and takes `{ acceleration }`. Extra backends: `MLX` (Swift, Flutter, RN), `NeuRT` (Swift), `QHexRT` (Kotlin, Flutter, RN) |
| Register a model | `RunAnywhere.models.register(...)` | All SDKs; `rcli models register <url>` |
| Download a model | `RunAnywhere.models.download(id)` returning a `DownloadEvent` stream | All |
| Load / unload | `RunAnywhere.models.load(id, options)` / `.unload(id)` / `.unloadAll(category)` | All |
| Inspect | `RunAnywhere.models.list(filter)`, `.get(id)`, `.state()`, `.delete(id)` | All |
| Generate text | `RunAnywhere.llm.generate(prompt, options)` | All |
| Stream text | `RunAnywhere.llm.generateStream(prompt, options)` | All |
| Multi-turn chat | `RunAnywhere.llm.generate(messages, options)`; the SDK owns the chat template | All SDKs (not rcli; its REPL turns are independent) |
| Structured JSON | `RunAnywhere.llm.generateStructured(prompt, schema, mode, options)` | All SDKs (not rcli) |
| Tool calling | `RunAnywhere.llm.tools.register(tool, executor)` / `.unregister(name)` | All SDKs (not rcli) |
| Vision | `RunAnywhere.vlm.generate(image, prompt, options)` / `.generateStream(...)` | All eight, including rcli |
| Transcribe a file | `RunAnywhere.stt.transcribe(audio, options)` | All |
| Live transcription | `RunAnywhere.stt.openStream(format, options)` / `.transcribeStream(...)` | All except Python (batch only; streaming raises) |
| Synthesize speech | `RunAnywhere.tts.synthesize(text, options)` / `.synthesizeStream(...)` | All |
| Speak and stop | `RunAnywhere.tts.speak(text, options)` returning a `SpeechHandle`, `RunAnywhere.tts.stop()` | All except Python (raises, no playback path) and rcli (no speak verb) |
| Detect speech | `RunAnywhere.vad.detect(audio, options)` / `.openStream(format, options)` | All |
| Voice session | `RunAnywhere.voice.createSession({ stt, llm, tts })` then `session.start()` / `.say()` / `.interrupt()` / `.close()` | All; Python's session is file-PCM `process_turn(audio)` plus `close()`, no `start()` mic loop |
| Embeddings | `RunAnywhere.embeddings.embed(texts, options)` | All |
| Rerank | `RunAnywhere.rerank.rerank(query, documents, topN)` | Swift, Kotlin, Flutter, RN, Web, Electron; `rcli rerank`; raises on Python |
| RAG | `RunAnywhere.rag.open(embeddingModel, llmModel, config)` then `session.ingest/search/query/queryStream` | Swift, Kotlin, Flutter, RN, Web, Electron, Python; `rcli rag` (absent on the Windows build) |
| Image generation | `RunAnywhere.images.generate(prompt, options)` / `.generateStream(...)` | Swift, Kotlin, Flutter, RN; `rcli image generate`; throws on Electron, raises on Python |
| LoRA | `RunAnywhere.lora.apply(adapterId, scale)` / `.remove(id)` / `.list()` | Swift, Kotlin, Flutter, RN, Web, Electron, Python (`list` is a client-side mirror on Electron and Python); `rcli lora` |
| Diarization | `RunAnywhere.diarization.diarize(audio, options)` | Swift, Kotlin, RN, Electron, Python; `rcli diarize` (gated on Flutter; the Web namespace exists but reports unavailable) |
| Segmentation | `RunAnywhere.segmentation.segment(image, options)` | Swift, Kotlin, RN, Electron, Python; `rcli segment` (gated on Flutter; the Web namespace exists but reports unavailable) |
| Gated HF downloads | `RunAnywhere.setHfToken(token)` on Swift, Kotlin, Flutter; `RunAnywhere.setHuggingFaceToken(token)` on Web; `RunAnywhere.auth.setHuggingFaceToken(token)` on RN | Swift, Kotlin, Flutter, RN, Web |

`DownloadEvent` is typed, not a bare percentage. On Web the variants are `started`, `progress` (`bytesDone`, `bytesTotal`, optional `file`), `verifying`, `extracting` (optional `percent`), `completed` (`modelId`), `failed` (`error`), and `cancelled`, all carrying `operationId` and `sequence`. Kotlin delivers the same shape as a `Flow<DownloadEvent>`. Drive real progress UI off these fields.

Streaming generation ends in a terminal event that carries the metrics (`tokensPerSecond`, token counts). Read them there rather than timing the loop yourself.

Structured output has three enforcement modes: `validationOnly` (the default), `repair` (one retry prompt when the first pass does not validate), and `constrained`. `constrained` needs engine-level constrained decoding, which is not wired in yet, so it throws `notSupported`. Use `validationOnly` or `repair`.

## Common tasks

### LLM in a Swift iOS app

1. Read [swift.md](references/swift.md).
2. Add the SPM package pinned to `0.20.14` with the `RunAnywhere` and `RunAnywhereLlamaCPP` products.
3. `LlamaCPP.register()`, then `try RunAnywhere.initialize(environment: .development)`.
4. Register a model with `RunAnywhere.models.register(...)`, or pass `options.model` and let generation download it.
5. `try await RunAnywhere.llm.generate(prompt:options:)`, or `generateStream` for token-by-token UI.

### Speech-to-text in React Native

1. Read [react-native.md](references/react-native.md), including its deprecated-surface appendix, because npm is still at 0.20.10.
2. Install `@runanywhere/core` and `@runanywhere/onnx` at matching versions.
3. `ONNX.register()`, then `RunAnywhere.initialize({ environment: SDKEnvironment.SDK_ENVIRONMENT_DEVELOPMENT })`. The RN environment field is the proto enum, not a string.
4. Register and download a Whisper or Parakeet bundle.
5. `RunAnywhere.stt.transcribe(audio, options)` for files, `stt.openStream(format, options)` for live audio.

### Voice assistant on Android

1. Read [kotlin.md](references/kotlin.md).
2. Add `io.github.sanchitmonga22:runanywhere-sdk`, `-llamacpp`, and `-onnx` at matching versions.
3. `LlamaCPP.register()` and `ONNX.register()`, then `RunAnywhere.initialize(context, environment = SDKEnvironment.SDK_ENVIRONMENT_DEVELOPMENT)`.
4. `val session = RunAnywhere.voice.createSession(...)`, then `session.start()`. Handle its events, and use `say()`, `interrupt()`, `close()`. There is no `startVoiceSession()`.
5. The session downloads and loads its three models and ensures a VAD is resident before the microphone opens.

### On-device LLM on the Web

1. Read [web.md](references/web.md). Do not follow the monorepo README's web quickstart: it still shows `completeServicesInitialization()` and flat `RunAnywhere.generate({ prompt })`, both of which the current source contradicts. `initialize()` folds both phases and there is no second phase.
2. Install `@runanywhere/web`, `@runanywhere/web-llamacpp`, `@runanywhere/web-onnx` at matching versions.
3. Configure the bundler for the WASM artifacts and set COOP/COEP headers for `SharedArrayBuffer`.
4. `await RunAnywhere.initialize({ environment: 'development' })`, then `await LlamaCPP.register({ acceleration: 'auto' })` and `await ONNX.register({ acceleration: 'auto' })`. There is no `debug` field on `InitializeOptions`.
5. `RunAnywhere.models.register(...)`, `for await (const e of RunAnywhere.models.download(id))`, then `RunAnywhere.llm.generateStream(prompt, options)`.

### VLM on any platform

1. Read the platform reference plus the VLM roster in [models.md](references/models.md).
2. Register the two-file GGUF pair: the language model plus its `mmproj` vision projector.
3. `RunAnywhere.vlm.generate(image, prompt, options)`. On Web, build the image with `RunAnywhere.ImageInput` and grab camera frames with the `VideoCapture` instance class from `@runanywhere/web/browser` (construct it, `await camera.start()`, then `camera.captureFrame(maxDimension)`).
4. `startVLMWorkerRuntime`, `setVLMLoader`, and `VLMWorkerBridge` no longer exist. Worker plumbing is internal to `LlamaCPP.register()`.

### Smoke-test a model before touching app code

`rcli` shares the C++ core and the model home with the desktop SDKs, so it isolates "the model is broken" from "my integration is broken" in one command.

```bash
brew install runanywhereai/tap/rcli
rcli models download qwen3
rcli llm generate --model qwen3 "Reply with exactly: RCLI WORKS" --reasoning off
rcli backends            # registered inference backends per primitive
rcli info                # environment and version, also spelled `rcli doctor`
```

## Engines and formats

Engines plug into a capability registry and declare, per modality, what they can run. At inference time the highest-priority engine that serves the modality on the current device wins. Your app does not branch.

| Engine | Modalities | Runs on |
|--------|-----------|---------|
| QHexRT | LLM, VLM, STT, TTS, embeddings, inpainting | Snapdragon Hexagon NPU v75 / v79 / v81 (Kotlin, Flutter, RN only) |
| MLX | LLM, VLM, STT, TTS, embeddings | Apple silicon, safetensors (Swift, Flutter, RN, rcli) |
| llama.cpp | LLM, VLM | Metal on Apple, CUDA opt-in on Windows/Linux, WebGPU and WASM in the browser, CPU with NEON/AVX |
| sherpa + ONNX | STT, TTS, VAD, embeddings | All platforms |
| Core ML | Image generation (diffusion) | iOS, macOS |
| Platform | Apple Foundation Models, system TTS | iOS, macOS, Android |
| Cloud | Hybrid STT (opt-in) | All platforms |

LiteRT and ExecuTorch are reserved enum values only, not shipping engines.

Formats by modality: LLM and VLM use GGUF via llama.cpp (VLM needs model plus `mmproj`), MLX uses safetensors, Apple Neural Engine bundles come through NeuRT/Core ML, and STT/TTS/VAD/embeddings use ONNX via sherpa or ONNX Runtime. The framework field is the proto enum `InferenceFramework` (`INFERENCE_FRAMEWORK_LLAMA_CPP`, `..._ONNX`, and so on) in TS/Kotlin/Dart, and `RAInferenceFramework` with cases like `.llamaCpp`, `.onnx`, `.mlx`, `.coreml`, `.sherpa`, `.qhexrt` in Swift. `LLMFramework` no longer exists.

## Model quick picks

The SDK ships **no** built-in model catalog. The app owns the model list; the SDK owns the registration shape (`ModelRegistration`) and the verb (`RunAnywhere.models.register`). The example apps are the canonical seeds. Full rosters, exact repos, byte counts, and registration shapes are in [models.md](references/models.md).

| Budget | Reasonable picks |
|--------|------------------|
| Phone, tight (under ~1 GB) | LFM2.5 230M Q4_K_M, LFM2 350M Q4_K_M, SmolLM2 360M Instruct Q8_0, Qwen3 0.6B Q4_K_M, Bonsai 1.7B Q1_0 |
| Phone, comfortable (1-3 GB) | LFM2.5 1.2B Instruct, LFM2 1.2B Tool (tool calling), Qwen3 1.7B, Llama 3.2 3B Instruct |
| Desktop / high end (3 GB+) | Qwen3 4B, Nemotron Mini 4B, LFM2.5 2.6B, Mistral 7B, Bonsai 27B Q1_0 |
| Browser | Anything clearing the additive 4 GiB WASM32 gate; LFM2.5 230M is the smallest seeded row |
| VLM | `lfm2-vl-450m-q8_0`, `smolvlm2-256m-video-instruct-q8_0`, `qwen2.5-vl-3b-instruct-q4_k_m` |
| STT | `sherpa-onnx-whisper-tiny.en`, or the NVIDIA Parakeet/Canary INT8 bundles |
| TTS | `vits-piper-en_US-lessac-medium`, `vits-piper-en_GB-alba-medium` |
| VAD | `silero-vad`, one model everywhere, 2,327,524 bytes |

Catalog hygiene the example apps enforce: one quantization per model, standardized on Q4_K_M with Q6_K and Q8_0 outliers. Declare exact byte counts, not rounded ones, because the declared size feeds the post-download size guard. Rule of thumb for sizing: device RAM should be roughly 2x the model size; the repo states 2 GB minimum and 4 GB or more recommended.

## Errors

Every SDK throws `SDKException`, wire-compatible across platforms because it wraps the same proto `SDKError` envelope. Useful accessors: `code` (proto `ErrorCode`), `cAbiCode` (the signed-negative `rac_result_t`), `category`, `retryable`, and `fieldPath` (`"<Message>.<field>"` for validation failures). Python additionally surfaces `recovery_suggestion`.

Read `retryable` before offering a retry. `false` means the same call fails the same way and the user needs a different next step, which is exactly the case for most permanently failed downloads.

Common failure shapes: no backend registered for a modality (register the backend package before calling), a model that is absent (let `options.model` auto-download, or call `models.download` first), insufficient memory (drop to a smaller model or a lower quantization), and a declared size that does not match the artifact (fix the byte count in the registration).

## Debugging

Development environment means debug-level logging on Swift and Kotlin.

```swift
try RunAnywhere.initialize(environment: .development)
```
```kotlin
RunAnywhere.initialize(context, environment = SDKEnvironment.SDK_ENVIRONMENT_DEVELOPMENT)
```
```typescript
await RunAnywhere.initialize({ environment: 'development' })
```

Kotlin and React Native take the proto enum `SDKEnvironment.SDK_ENVIRONMENT_DEVELOPMENT`. Web takes the string `'development'`. Flutter takes the proto enum. There is no `debug` flag anywhere.

Platform logs:

```bash
# iOS/macOS: subsystem is "com.runanywhere", category per component
log stream --predicate 'subsystem CONTAINS "com.runanywhere"' --info --debug

# Android: the SDK logs under several tags, not just "RunAnywhere"
adb logcat | grep -E "RunAnywhereBridge|CppBridge|PlatformBridge|ToolCalling"

# rcli: verbose, or one JSON document on stdout for scripting
rcli -v llm generate --model qwen3 "hello"
rcli --json models state
```

On Web, use the browser console. `SDKLogger` and `LogLevel` are available from the `@runanywhere/web/internal` entrypoint for core diagnostics only, not for app code.

When an SDK integration misbehaves, reproduce it with `rcli` first. Same core, same model home, far fewer moving parts.

## Example apps and resources

| Platform | Source | Get it |
|----------|--------|--------|
| iOS | [examples/ios/RunAnywhereAI](https://github.com/RunanywhereAI/runanywhere-sdks/tree/main/examples/ios/RunAnywhereAI) | [App Store](https://apps.apple.com/us/app/runanywhere/id6756506307) |
| Android | [examples/android/RunAnywhereAI](https://github.com/RunanywhereAI/runanywhere-sdks/tree/main/examples/android/RunAnywhereAI) | [Google Play](https://play.google.com/store/apps/details?id=com.runanywhere.runanywhereai) |
| Web | [examples/web/RunAnywhereAI](https://github.com/RunanywhereAI/runanywhere-sdks/tree/main/examples/web/RunAnywhereAI) | build from source |
| React Native | [examples/react-native/RunAnywhereAI](https://github.com/RunanywhereAI/runanywhere-sdks/tree/main/examples/react-native/RunAnywhereAI) | build from source |
| Flutter | [examples/flutter/RunAnywhereAI](https://github.com/RunanywhereAI/runanywhere-sdks/tree/main/examples/flutter/RunAnywhereAI) | build from source |
| Electron | [examples/electron/RunAnywhereAI](https://github.com/RunanywhereAI/runanywhere-sdks/tree/main/examples/electron/RunAnywhereAI) | build from source (Windows) |
| Python | [examples/python/RunAnywhereAI](https://github.com/RunanywhereAI/runanywhere-sdks/tree/main/examples/python/RunAnywhereAI) | terminal examples |

Prefer the in-repo examples over any README snippet: they are built and run against the current source. The Android, Flutter, and React Native apps include an NPU section that detects the device's Hexagon arch.

Minimal starters to copy from: [Swift](https://github.com/RunanywhereAI/swift-starter-example) · [Kotlin](https://github.com/RunanywhereAI/kotlin-starter-example) · [Flutter](https://github.com/RunanywhereAI/flutter-starter-example) · [React Native](https://github.com/RunanywhereAI/react-native-starter-app) · [Web](https://github.com/RunanywhereAI/web-starter-app). The web starter predates the #605 surface.

- Website: [runanywhere.ai](https://runanywhere.ai)
- Docs: [docs.runanywhere.ai](https://docs.runanywhere.ai) ([swift](https://docs.runanywhere.ai/swift/introduction) · [kotlin](https://docs.runanywhere.ai/kotlin/introduction) · [flutter](https://docs.runanywhere.ai/flutter/introduction) · [react-native](https://docs.runanywhere.ai/react-native/introduction))
- Source: [github.com/RunanywhereAI/runanywhere-sdks](https://github.com/RunanywhereAI/runanywhere-sdks)
- Models: [huggingface.co/runanywhere](https://huggingface.co/runanywhere/models)
- Discord: [discord.gg/N359FBbDVd](https://discord.gg/N359FBbDVd)
