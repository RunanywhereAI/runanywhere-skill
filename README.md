# RunAnywhere AI Skill for Claude Code

A Claude Code skill for integrating [RunAnywhere](https://github.com/RunanywhereAI/runanywhere-sdks) on-device AI across the eight RunAnywhere SDKs.

## What this skill covers

RunAnywhere is eight SDKs over one C++ core (`runanywhere-commons`), reached through a stable C ABI. A capability registry routes each call to the best engine on the device, so the same app code lands on the Hexagon NPU, Apple Neural Engine, Metal, CUDA, WebGPU, or CPU without branching.

Capabilities the references document, all running locally: LLM generation with token streaming, vision language models, speech-to-text, text-to-speech, voice activity detection, the composed voice agent pipeline, embeddings, RAG, rerank, structured JSON output, tool calling, LoRA adapters, image generation (diffusion), diarization, and segmentation. Coverage differs per SDK, so `RunAnywhere.capabilities()` at runtime is the truth source for the installed build. Wake word is not supported on any SDK.

Inference engines behind the registry: QHexRT (Snapdragon Hexagon NPU), MLX (Apple silicon), llama.cpp (Metal, CUDA, WebGPU, WASM, CPU), sherpa plus ONNX Runtime (speech and embeddings), Core ML (diffusion), Platform (Apple Foundation Models, system TTS), and an optional Cloud hybrid-STT engine. Everything is offline by default: the cloud STT cascade, the RunAnywhere Console control plane, and Connect LAN hosting are all opt-in.

## Platforms and published versions

All SDKs ship on one version line, currently **0.20.14**. Pin the core package and its backend packages to the same version.

| Platform | Install | Latest published (2026-08-10) | Namespace API in that release | Reference |
|---|---|---|---|---|
| Swift (iOS 17.5+, macOS 14.5+) | SPM, `RunanywhereAI/runanywhere-sdks` | 0.20.14 | Yes | `references/swift.md` |
| Kotlin (Android API 24+) | Maven Central, `io.github.sanchitmonga22:runanywhere-sdk` | 0.20.12 | No | `references/kotlin.md` |
| Web (Chromium, Safari, Firefox) | npm, `@runanywhere/web` | 0.20.10 | No | `references/web.md` |
| React Native (iOS, Android) | npm, `@runanywhere/core` | 0.20.10 | No | `references/react-native.md` |
| Flutter (iOS, Android) | pub.dev, `runanywhere` | 0.20.10 | No | `references/flutter.md` |
| rcli (macOS, Linux, Windows) | `brew install runanywhereai/tap/rcli` | 0.20.10 | No | `references/cli.md` |
| Python (Windows, macOS, Linux) | source install only, not on PyPI | none | Yes (source tree) | `references/python.md` |
| Electron (Windows x64, Linux x64) | build from source, unpublished preview | none | Yes (source tree) | SKILL.md |

### The publish lag matters

PR #605 (merged 2026-08-07; v0.20.13 is the first tag containing it) made the namespace API canonical on every SDK: `RunAnywhere.llm`, `.models`, `.stt`, `.tts`, `.vlm`, `.vad`, `.voice`, and friends. The old flat verbs became deprecated forwarders or were deleted.

Only Swift installs that surface today. Kotlin, Web, React Native, Flutter, and the Homebrew rcli are all still serving pre-#605 artifacts, so an app pinned to the latest published version cannot call the namespace API yet. Each of those platform references teaches the namespace API as the canonical surface, carries a "Published version note" right after its install section, and ends with a "Deprecated surface" appendix documenting what actually compiles against today's published artifact. Re-check the registry before you write code: versions move.

Two known-false claims in upstream docs, current as of 2026-08-10: the SDK README's `pip install runanywhere` (no such PyPI package), and the Kotlin README's 0.20.14 Maven coordinates (not on Maven Central yet).

## Installing this skill

Claude Code discovers skills from directories on disk. There is no skill-install CLI subcommand.

Personal, available in every project:

```bash
git clone https://github.com/RunanywhereAI/runanywhere-skill.git ~/.claude/skills/runanywhere-ai
```

Project-scoped, checked in with the repo that uses it:

```bash
git clone https://github.com/RunanywhereAI/runanywhere-skill.git .claude/skills/runanywhere-ai
```

Update in place with `git -C ~/.claude/skills/runanywhere-ai pull`. Start a new session afterwards so the skill is re-read.

The directory name is the skill name, so keep it `runanywhere-ai`. Claude loads the skill on its own when a task involves on-device AI, local LLM inference, GGUF models, llama.cpp, VLM, on-device STT or TTS, offline or privacy-first AI, or the RunAnywhere SDK by name. You can also invoke it explicitly with `/runanywhere-ai`.

## Structure

```text
runanywhere-ai/
├── SKILL.md                # Entry point: platform picker, core pattern, cross-platform quick reference
├── README.md               # This file
└── references/
    ├── swift.md            # iOS and macOS, Swift Package Manager
    ├── kotlin.md           # Android, Gradle
    ├── web.md              # Browser WebAssembly, three-package npm install
    ├── react-native.md     # iOS and Android via npm
    ├── flutter.md          # iOS and Android via pub.dev
    ├── python.md           # CPython, alpha, source install
    ├── cli.md              # rcli terminal CLI, doubles as a cross-SDK smoke test
    └── models.md           # Model registration shapes, catalogs, quantization, device sizing
```

Electron (preview, unpublished) and `runanywhere-commons` (the internal C++ core, not a consumer SDK) get a short section each in SKILL.md rather than a standalone reference.

Progressive disclosure: SKILL.md carries the workflow and the cross-platform API table, one platform reference loads on demand, and `models.md` loads when the question is which model to ship. Only the files a task needs enter context.

## How it is used

| Ask | What the skill loads and does |
|---|---|
| "Add an on-device chatbot to my iOS app" | `swift.md`: SPM setup, `LlamaCPP.register()`, `RunAnywhere.models.download/load`, `RunAnywhere.llm.generateStream` with terminal-event metrics |
| "Set up speech-to-text in React Native" | `react-native.md`: npm install, ONNX backend registration, `RunAnywhere.stt.transcribe` plus the live stream API, and the deprecated-surface note for the published 0.20.10 build |
| "Build a voice assistant on Android" | `kotlin.md`: Gradle coordinates, backend registration, `RunAnywhere.voice.createSession(...)` then `session.start()` |
| "Add on-device vision to my web app" | `web.md`: three-package install, COOP/COEP headers, model plus mmproj registration, `RunAnywhere.vlm.generate` |
| "Which model fits a 4 GB Android phone?" | `models.md`: registration shapes, catalog families, quantization tiers, RAM rules of thumb |
| "Is the model broken or is my code broken?" | `cli.md`: `rcli` shares the core and the model home with the desktop SDKs, so it isolates model faults from integration faults |

## Accuracy and maintenance

Every API name, signature, parameter default, enum case, and install coordinate in this skill was transcribed from SDK source at monorepo HEAD `89de67b` (the 0.20.14 line), cross-checked against the example apps, on 2026-08-10. Published artifact versions were checked live against SPM, Maven Central, npm, pub.dev, Homebrew, and PyPI on the same date.

Two sources are deliberately not trusted: the monorepo README (its Web quickstart still shows `completeServicesInitialization` and flat verbs that the v4 source contradicts) and the per-SDK README install lines flagged above. SDK source and the in-repo example apps win.

When the SDKs move, re-verify in this order:

1. [Releases](https://github.com/RunanywhereAI/runanywhere-sdks/releases) for the current version line.
2. The registries in the platform table above for what is actually installable.
3. `sdk/runanywhere-commons/docs/PublicApi{Swift,Kotlin,Web,ReactNative,Flutter}.*` for the cross-SDK API surface snapshots.
4. `RunAnywhere.capabilities()` at runtime for what the installed build can execute.

## Example applications

All in the monorepo, all at the current API surface:

- [iOS](https://github.com/RunanywhereAI/runanywhere-sdks/tree/main/examples/ios/RunAnywhereAI)
- [Android](https://github.com/RunanywhereAI/runanywhere-sdks/tree/main/examples/android/RunAnywhereAI)
- [Web](https://github.com/RunanywhereAI/runanywhere-sdks/tree/main/examples/web/RunAnywhereAI)
- [React Native](https://github.com/RunanywhereAI/runanywhere-sdks/tree/main/examples/react-native/RunAnywhereAI)
- [Flutter](https://github.com/RunanywhereAI/runanywhere-sdks/tree/main/examples/flutter/RunAnywhereAI)
- [Electron](https://github.com/RunanywhereAI/runanywhere-sdks/tree/main/examples/electron/RunAnywhereAI)
- [Python](https://github.com/RunanywhereAI/runanywhere-sdks/tree/main/examples/python/RunAnywhereAI)

## Contributing

Issues and pull requests: [RunanywhereAI/runanywhere-skill](https://github.com/RunanywhereAI/runanywhere-skill/issues).

Before submitting a change:

- [ ] Transcribe every API name and signature from SDK source at a named commit, not from memory.
- [ ] Cite the platform's published artifact version if the change touches install coordinates.
- [ ] Keep the namespace API canonical and confine legacy verbs to the deprecated-surface appendix.
- [ ] Check that every URL resolves.
- [ ] Update this README if the file layout changes.

## Resources

- Website: [runanywhere.ai](https://runanywhere.ai)
- Docs: [docs.runanywhere.ai](https://docs.runanywhere.ai) ([Swift](https://docs.runanywhere.ai/swift/introduction), [Kotlin](https://docs.runanywhere.ai/kotlin/introduction), [Flutter](https://docs.runanywhere.ai/flutter/introduction), [React Native](https://docs.runanywhere.ai/react-native/introduction))
- SDK monorepo: [RunanywhereAI/runanywhere-sdks](https://github.com/RunanywhereAI/runanywhere-sdks)
- Model bundles: [huggingface.co/runanywhere](https://huggingface.co/runanywhere)
- Discord: [discord.gg/N359FBbDVd](https://discord.gg/N359FBbDVd)

## License

The RunAnywhere SDK ships under the [RunAnywhere License 1.0](https://github.com/RunanywhereAI/runanywhere-sdks/blob/main/LICENSE): an Apache 2.0 grant subject to the conditions in Part II, which limit free use for larger commercial organizations. This skill repository carries no separate license file.
