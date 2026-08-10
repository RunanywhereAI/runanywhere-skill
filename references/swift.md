# RunAnywhere Swift SDK Reference

On-device LLM, VLM, STT, TTS, VAD, and voice-agent inference for iOS and macOS.

The canonical surface is the namespace API: `RunAnywhere.models`, `.llm`, `.vlm`, `.stt`, `.tts`, `.vad`, `.voice`, plus `.embeddings`, `.rerank`, `.rag`, `.lora`, `.images`, `.diarization`, `.segmentation`. Swift is the only platform where this API is installable from a published artifact today (SPM `from: "0.20.14"`). The older flat verbs (`RunAnywhere.generate(prompt:options:)`, `RunAnywhere.transcribe(audio:)`, ...) still compile but are deprecated and proto-typed. See the appendix at the end.

## Requirements

| Requirement | Minimum |
|-------------|---------|
| iOS | 17.5+ |
| macOS | 14.5+ |
| Swift | 6.2 |
| Xcode | 26+ |

tvOS and watchOS are not in the package's platform list and are not supported.

## Install

Single SPM package, `runanywhere-sdks`. Pin the current release line, `0.20.14`. In Xcode: **File > Add Package Dependencies...** then enter `https://github.com/RunanywhereAI/runanywhere-sdks`.

```swift
// Package.swift
dependencies: [
    .package(url: "https://github.com/RunanywhereAI/runanywhere-sdks", from: "0.20.14")
],
targets: [
    .target(name: "YourApp", dependencies: [
        .product(name: "RunAnywhere", package: "runanywhere-sdks"),
        .product(name: "RunAnywhereLlamaCPP", package: "runanywhere-sdks"),
        .product(name: "RunAnywhereONNX", package: "runanywhere-sdks"),
    ])
]
```

| Product | Module to import | Capabilities |
|---------|------------------|--------------|
| `RunAnywhere` | `RunAnywhere` | Required. Core API, model lifecycle, events |
| `RunAnywhereLlamaCPP` | `LlamaCPPRuntime` | LLM and VLM via llama.cpp + Metal (GGUF) |
| `RunAnywhereONNX` | `ONNXRuntime` | STT, TTS, VAD via ONNX Runtime / Sherpa, plus the CoreML diffusion engine |
| `RunAnywhereMLX` | `MLXRuntime` | Apple MLX LLM, VLM, STT, TTS, embeddings |
| `RunAnywhereNeuRT` | `NeuRTRuntime` | Apple Neural Engine LLM + CoreML diffusion |

Products are separate so the linker drops runtimes the app never imports. The SDK README currently shows `0.20.11`; the repository `VERSION` and the tag are `0.20.14`. Prefer the newest release tag.

## Initialize

`initialize` is synchronous and throwing. It returns as soon as local inference is usable; auth, device registration, and catalog sync (Phase 2) continue on a background task the SDK owns. `completeServicesInitialization()` is deprecated and no longer needed.

```swift
public static func initialize(
    apiKey: String? = nil,
    baseUrl: String? = nil,
    environment: SDKEnvironment = .production
) throws
```

```swift
import RunAnywhere
import LlamaCPPRuntime

@main
struct MyApp: App {
    init() {
        // Register backends BEFORE any await. Suspending first lets another task
        // reach a generate/load call with only the Platform provider registered,
        // which fails with -422 "No provider can handle the request".
        LlamaCPP.register(priority: 100)
        ONNX.register(priority: 100)

        do {
            // Keyless development mode, no backend account needed.
            try RunAnywhere.initialize(environment: .development)

            // Production instead:
            // try RunAnywhere.initialize(apiKey: "<YOUR_API_KEY>",
            //                            baseUrl: "https://api.runanywhere.ai",
            //                            environment: .production)
        } catch {
            print("SDK init failed: \(error)")
        }
    }

    var body: some Scene { WindowGroup { ContentView() } }
}
```

`SDKEnvironment` is a typealias for the generated `RASDKEnvironment`. Only `.development` (default log level `.debug`, keyless allowed) and `.production` (default log level `.warning`, full auth and telemetry) are deployable, per `RASDKEnvironment.deployableCases`. There is no `.staging`.

Set `RUNANYWHERE_SWIFT_LOCAL_ONLY=1` (`1`/`true`/`yes`) in the process environment to skip Phase 2 entirely and run fully local.

```swift
RunAnywhere.isReady            // Bool: local inference usable
RunAnywhere.version            // String
RunAnywhere.deviceId           // String, "" when identity is unavailable
RunAnywhere.environment        // SDKEnvironment?
await RunAnywhere.reset()      // unload models, close sessions, clear state
RunAnywhere.capabilities()     // SDKCapabilities
```

`capabilities()` reports `modalities`, `backends` (`.llamaCpp, .onnx, .mlx, .coreml, .sherpa, .foundationModels`), `audioFormats`, `streaming`, `tools`, `rag`, and an `unavailable` list naming each gap with a reason (for example `loadOptions.contextLength`, `generateStructured.constrained`, `backend.qhexrt`).

## Backend registration

Each backend module exposes a `@MainActor` `register(priority:)`. The `priority` argument is accepted but ignored (C++ owns provider priority). Call every backend the app needs before `initialize`.

```swift
LlamaCPP.register(priority: 100)          // LLM + VLM, RunAnywhereLlamaCPP
ONNX.register(priority: 100)              // STT + TTS + VAD, RunAnywhereONNX
let mlxOK = MLX.register(priority: 100)   // returns Bool; false in the iOS Simulator
NeuRT.register(priority: 100)             // Apple Neural Engine LLM + CoreML diffusion
```

`MLX.register` is `@discardableResult -> Bool` and returns `false` on the iOS Simulator, where the MLX Metal runtime is unavailable. Gate MLX model registration on that result. Wrap optional backends in `#if canImport(ONNXRuntime)` style guards when the product is conditionally linked.

## Models

Nothing is preloaded. A model must be registered before it can be downloaded or loaded, and `models.download(id:)` throws `modelNotFound` for an unregistered id.

### Register

```swift
public func register(_ registration: ModelRegistration) async throws -> ModelInfo
```

Three payload builders. `.url` also accepts an `hf.co/org/repo[:quant]` reference, which commons resolves (quant selection, mmproj pairing, sharded GGUF sets, per-file checksums).

```swift
// Single download URL or hf.co reference.
try await RunAnywhere.models.register(
    .url("https://huggingface.co/LiquidAI/LFM2-350M-GGUF/resolve/main/LFM2-350M-Q4_K_M.gguf",
         name: "LFM2 350M", framework: .llamaCpp, category: .language,
         id: "lfm2-350m-q4", memoryRequirementBytes: 400_000_000,
         supportsThinking: false, supportsLora: false)
)

// Archive whose on-disk layout the URL cannot imply.
try await RunAnywhere.models.register(
    .archive("https://example.com/piper-en-us.tar.bz2",
             structure: .directoryBased,   // .singleFileNested / .directoryBased / .nestedDirectory
             name: "Piper US English", framework: .onnx, category: .speechSynthesis,
             archiveType: .tarBz2,         // .zip / .tarBz2 / .tarGz / .tarXz
             id: "piper-en-us")
)

// Several files, each with its own URL (MLX repos, sharded weights).
try await RunAnywhere.models.register(
    .multiFile(descriptors,                // [RAModelFileDescriptor]
               id: "mlx-qwen3-0.6b-4bit", name: "MLX Qwen3 0.6B 4bit",
               framework: .mlx, category: .language,
               memoryRequirementBytes: 650_000_000, supportsThinking: true)
)
```

`ModelCategory` cases: `.language`, `.speechRecognition`, `.speechSynthesis`, `.vision`, `.imageGeneration`, `.multimodal`, `.audio`, `.embedding`, `.voiceActivityDetection`, `.speakerDiarization`, `.semanticSegmentation`, `.rerank`.

`InferenceFramework` cases used on Apple platforms: `.llamaCpp`, `.onnx`, `.mlx`, `.coreml`, `.sherpa`, `.foundationModels`, `.systemTts`, `.piperTts`, `.swiftTransformers`, `.builtIn`.

For gated Hugging Face repos call `RunAnywhere.setHfToken("hf_...")` before downloading. Passing `nil` restores the environment lookup (`HF_TOKEN`, then the `hf` CLI token file).

### Download

```swift
public func download(id: String) async throws -> AsyncThrowingStream<DownloadEvent, Error>
```

Every event carries the same `operationId` and a monotonic `sequence`. The stream always ends in `.completed`, `.failed`, or `.cancelled`.

```swift
for try await event in try await RunAnywhere.models.download(id: "lfm2-350m-q4") {
    switch event {
    case .started(let operationId, _):     print("started \(operationId)")
    case .progress(let p):                 // DownloadProgressSnapshot
        let pct = p.percent.map { String(format: "%.0f%%", $0) } ?? "..."   // 0...100, nil if unknown
        print("\(pct)  \(p.bytesDone)/\(p.bytesTotal)  file \(p.currentFileIndex + 1)/\(p.totalFiles)")
        if let rate = p.bytesPerSecond { print("\(rate) B/s") }
        if let eta = p.etaSeconds { print("\(eta)s left") }
        if p.retryAttempt > 0 { print("retry \(p.retryAttempt)") }
    case .verifying, .extracting:          print("finishing up")
    case .completed(_, _, let model):      print("ready: \(model.id)")
    case .failed(_, _, let error):         print("failed: \(error.message)")
    case .cancelled:                       print("cancelled")
    }
}
```

`DownloadProgressSnapshot` fields: `operationId`, `sequence`, `bytesDone`, `bytesTotal`, `file: String?`, `bytesPerSecond: Float?`, `etaSeconds: Int64?`, `retryAttempt`, `currentFileIndex`, `totalFiles`, plus computed `fraction: Float?`, `percent: Float?`, `isIndeterminate: Bool`. Optionals are `nil` when genuinely unknown, never a placeholder zero.

Downloads run on a background `URLSession`, so they survive app suspension and are re-attached during Phase 2 on the next launch. `await RunAnywhere.models.isResumable(id:)` reports whether resuming would save real work, so a UI can honestly label the button "Resume" instead of "Get".

### Load, unload, inspect

Generation verbs auto-load, and auto-download, when `options.model` names a registered model. Call `load` only to control when that cost is paid.

```swift
let handle = try await RunAnywhere.models.load(id: "lfm2-350m-q4")
print(handle.actualBackend, handle.fallbackReason ?? "no fallback")
try await handle.close()                                  // same as models.unload(id:)

// LoadOptions selects placement.
try await RunAnywhere.models.load(
    id: "mlx-qwen3-0.6b-4bit",
    options: LoadOptions(backendPreferences: [BackendPreference(backend: .mlx)], forceReload: false)
)

try await RunAnywhere.models.unload(id: "lfm2-350m-q4")   // idempotent
try await RunAnywhere.models.unloadAll(category: .language)
try await RunAnywhere.models.unloadAll()                  // everything

let llms = try await RunAnywhere.models.list(filter: ModelFilter(category: .language, downloadedOnly: true))
if let info = await RunAnywhere.models.get(id: "lfm2-350m-q4") {
    print(info.name, info.downloadSizeBytes, info.memoryRequiredBytes, info.localPath)
}

let state = await RunAnywhere.models.state()              // ModelsState
print(state.loaded[.language]?.id ?? "none", state.storageUsedBytes, state.storageFreeBytes)

try await RunAnywhere.models.delete(id: "lfm2-350m-q4")      // remove files
try await RunAnywhere.models.unregister(id: "lfm2-350m-q4")  // registry entry only; unload + delete first
await RunAnywhere.models.refresh(rescanLocal: true, includeRemoteCatalog: false, pruneOrphans: false)
```

Only `backendPreferences.first` reaches the native load ABI today. Setting `contextLength`, `threads`, `accelerator`, or more than one `backendPreferences` entry throws `invalidConfiguration` at preflight rather than being silently dropped.

There is no `isModelLoaded` property. Use `models.state()` or `RunAnywhere.componentLifecycleSnapshot(_:)`.

## Text generation

```swift
let result = try await RunAnywhere.llm.generate(
    prompt: "Explain quantum computing in two sentences",
    options: LlmOptions(model: "lfm2-350m-q4", maxOutputTokens: 200, temperature: 0.7)
)
print(result.text, result.inputTokens, result.outputTokens)
print(result.timeToFirstTokenMs, result.tokensPerSecond, result.finishReason)

// Conversations: system turns become options.systemPrompt, and the list must
// end with a .user turn or the call throws invalidInput.
let reply = try await RunAnywhere.llm.generate(messages: [
    ChatMessage(role: .system, content: "You are terse."),
    ChatMessage(role: .user, content: "Capital of France?"),
    ChatMessage(role: .assistant, content: "Paris."),
    ChatMessage(role: .user, content: "And of Japan?")
])
```

`GenerationResult` fields: `text`, `thinkingText: String?`, `toolCalls: [ToolCall]`, `finishReason` (`.stop` / `.length` / `.toolCalls` / `.cancelled`), `inputTokens`, `outputTokens`, `timeToFirstTokenMs: Int64`, `tokensPerSecond: Float`, `requestId`, `model`.

### Streaming

`generateStream` returns `AsyncThrowingStream<GenerationEvent, Error>`. The terminal `.completed` event carries the full `GenerationResult` with the metrics.

```swift
let stream = try await RunAnywhere.llm.generateStream(
    prompt: "Write a haiku about Metal shaders",
    options: LlmOptions(maxOutputTokens: 150)
)

var answer = ""
var thinking = ""
for try await event in stream {
    switch event {
    case .textDelta(_, _, _, _, let text):
        answer += text
    case .reasoningDelta(_, _, _, _, let text):
        thinking += text
    case .toolCallAdded(_, _, _, _, let call):
        print("tool: \(call.name)")
    case .completed(_, let result):
        print("\n\(result.outputTokens) tokens at \(result.tokensPerSecond) tok/s")
    case .failed(_, let partial, let error):
        print("failed after \(partial?.count ?? 0) chars: \(error.message)")
    case .cancelled(_, let partial):
        print("cancelled: \(partial ?? "")")
    default:
        break
    }
}
```

`GenerationEvent` cases: `.started`, `.outputItemAdded`, `.textDelta`, `.reasoningDelta`, `.toolCallAdded`, `.toolArgumentsDelta`, `.toolArgumentsDone`, `.usage`, `.completed`, `.failed`, `.cancelled`. Cancel by cancelling the consuming `Task`; the stream's termination handler cancels the native generation.

`generateStream(messages:options:)` takes the same `[ChatMessage]` shape.

### LlmOptions

| Field | Type | Default |
|-------|------|---------|
| `model` | `String?` | `nil` (use whatever is resident) |
| `maxOutputTokens` | `Int` | `512` |
| `temperature` | `Float` | `0.7` |
| `topP` | `Float` | `1.0` |
| `topK` / `minP` / `seed` | `Int?` / `Float?` / `Int?` | `nil` |
| `frequencyPenalty` / `presencePenalty` / `repetitionPenalty` | `Float?` | `nil` (`repetitionPenalty` maps to `repeat_penalty`) |
| `stopSequences` | `[String]` | `[]` |
| `systemPrompt` | `String?` | `nil` |
| `reasoning` | `ReasoningOptions?` | `nil` |
| `structuredOutput` | `StructuredOutput?` | `nil` |
| `tools` | `[ToolDefinition]` | `[]` (empty uses the `llm.tools` registry) |
| `toolChoice` / `maxToolCalls` / `autoExecute` | `ToolChoice` / `Int` / `Bool` | `.auto` / `5` / `true` |

There is no `streamingEnabled` and no `preferredFramework`. Backend choice belongs on `LoadOptions.backendPreferences`.

`ReasoningOptions(mode:includeInOutput:pattern:)` defaults to `.on`, `false`, `nil`. `pattern` is the tag name without brackets, so `"think"` means `<think>`/`</think>`.

## Structured output

```swift
public func generateStructured(
    prompt: String,
    schema: JsonSchema,                                  // JsonSchema == String (raw JSON Schema)
    mode: StructuredEnforcementMode = .validationOnly,
    options: LlmOptions? = nil
) async throws -> StructuredResult
```

`StructuredEnforcementMode`: `.validationOnly` (default) generates freely then validates; `.repair` validates then retries once with a repair instruction; `.constrained` throws `notSupported` because engine-constrained decoding is not wired in.

```swift
struct Recipe: Decodable { let name: String; let ingredients: [String] }

let schema = """
{"type":"object","properties":{"name":{"type":"string"},
 "ingredients":{"type":"array","items":{"type":"string"}}},
 "required":["name","ingredients"]}
"""

let structured = try await RunAnywhere.llm.generateStructured(
    prompt: "Give me a chocolate chip cookie recipe", schema: schema, mode: .repair
)
print(structured.valid, structured.raw)
let recipe = try structured.decode(Recipe.self)
```

`StructuredResult` fields: `value: Data` (parsed JSON as UTF-8), `raw: String`, `valid: Bool`, `mode`, plus the same token and timing metrics as `GenerationResult`, and `decode(_:)`.

There is no `Generatable` protocol and no return-type-driven inference.

## Tool calling

Register once, then any `llm.generate` picks tools up unless `options.tools` overrides the registry or `toolChoice` is `.none`.

```swift
let weather = ToolDefinition(
    name: "get_weather",
    description: "Current weather for a city",
    parameters: [
        ToolParameter(name: "city", type: .string, description: "City name"),
        ToolParameter(name: "unit", type: .string, description: "Units",
                      required: false, enumValues: ["celsius", "fahrenheit"])
    ]
)

await RunAnywhere.llm.tools.register(weather) { args in
    let city = args["city"]?.string ?? ""
    return ["temperature": RAToolValue(21), "summary": RAToolValue("Clear in \(city)")]
}

let result = try await RunAnywhere.llm.generate(
    prompt: "What is the weather in Lisbon?",
    options: LlmOptions(toolChoice: .auto, maxToolCalls: 3)
)
print(result.text, result.toolCalls.map(\.name))

await RunAnywhere.llm.tools.unregister(name: "get_weather")
let registered = await RunAnywhere.llm.tools.list()
await RunAnywhere.llm.tools.clear()
```

`ToolExecutor` is `@Sendable ([String: RAToolValue]) async throws -> [String: RAToolValue]`. `RAToolValue` has convenience inits for `String`, `Int`, `Double`, `Bool`, plus `.array(_:)` / `.object(_:)` and readers `.string`, `.number`, `.int`, `.bool`, `.array`, `.object`.

`ToolChoice` cases: `.auto`, `.none`, `.required`, `.forced(name:)`. With `autoExecute: true` (the default) matched tools run inside the generate call instead of leaking a raw tool call to the caller.

## VLM

`vlm` shares `LlmOptions` and `GenerationResult` with `llm`. It loads `.multimodal`, falling back to `.vision`.

```swift
let result = try await RunAnywhere.vlm.generate(
    image: .file("/path/to/photo.jpg"),
    prompt: "What is in this picture?",
    options: LlmOptions(maxOutputTokens: 128)
)
print(result.text)

let stream = try await RunAnywhere.vlm.generateStream(image: .uiImage(photo), prompt: "Read the sign")
for try await event in stream {
    if case .textDelta(_, _, _, _, let text) = event { print(text, terminator: "") }
}
```

`ImageInput` builders: `.file(_:)`, `.bytes(_:)` (JPEG/PNG/WebP), `.rawRgb(_:width:height:)`, `.cgImage(_:)`, `.uiImage(_:)` on UIKit, `.nsImage(_:)` on AppKit, `.pixelBuffer(_:)` for camera frames. The throwing builders raise `invalidInput` when pixels cannot be read.

## STT

Load a `.speechRecognition` model first (`models.load(id:)`); `stt` does not auto-load.

```swift
let transcription = try await RunAnywhere.stt.transcribe(
    .wav(wavBytes),
    options: SttOptions(language: "en", punctuation: true, wordTimestamps: true)
)
print(transcription.text, transcription.language ?? "auto", transcription.confidence)
for word in transcription.words { print(word.text, word.startMs, word.endMs, word.speakerId ?? "-") }
```

`AudioInput` builders: `.pcm16(_:sampleRate:channels:)`, `.float32(_:sampleRate:channels:)`, `.float32(samples:sampleRate:channels:)`, `.wav(_:)`, `.file(_:)`. Sample rate defaults to `16000` and channels to `1`.

`SttOptions`: `language: String?` (`nil` auto-detects), `punctuation` (default `true`), `wordTimestamps` (default `true`), `diarization` (default `false`), `maxSpeakers: Int?`. `translateToEnglish` exists for API stability but has no wire home and no effect.

### Live transcription

```swift
let stream = try await RunAnywhere.stt.openStream(
    format: AudioFormatSpec(encoding: .pcmS16Le, sampleRate: 16000, channels: 1)
)
Task {
    for try await event in stream.events {
        switch event {
        case .speechStarted:  print("speaking")
        case .partial(_, _, _, _, let alternatives): print(alternatives.first ?? "")
        case .transcriptFinal(_, _, let t): print("final: \(t.text)")
        case .speechEnded:    print("silence")
        case .completed:      print("done")
        case .failed(_, let error): print(error.message)
        default: break
        }
    }
}
stream.pushFrame(AudioFrame(samples: pcmBytes, sampleCount: pcmBytes.count / 2))  // audio tap
stream.finish()                                                                  // capture stopped
await stream.close()
```

`openStream` requires raw PCM (`.pcmS16Le` or `.pcmF32Le`); a container encoding throws `invalidInput`. A `.transcriptFinal` ends one utterance, not the session, so the loop keeps running until the audio source finishes. `try await RunAnywhere.stt.state()` reports `isReady`, `modelId`, `supportsStreaming`, and `languages`.

## TTS

```swift
let audio = try await RunAnywhere.tts.synthesize(
    "Hello from RunAnywhere",
    options: TtsOptions(voice: "en_US-amy", language: "en-US", speed: 1.0, pitch: 1.0)
)
// audio.data / audio.sampleRate / audio.format / audio.durationMs
let player = try AVAudioPlayer(data: audio.data)
player.play()
```

`TtsOptions` fields and defaults: `voice: String?` (`nil`), `language: String` (`"en-US"`), `speed: Float` (`1.0`, valid `0.5...2.0`), `pitch: Float` (`1.0`), `format: RAAudioFormat` (`.pcm`), `sampleRate: Int` (`0`, meaning engine default). There is no `rate` and no `volume` knob.

### Speak and interrupt

`speak` synthesizes and plays through the device, returning immediately with an interruptible handle. The handle is live during synthesis too, which is the window that matters for a neural voice.

```swift
let handle = try await RunAnywhere.tts.speak("This is a long sentence you can cut off.")
await handle.interrupt()             // later, from a Stop button
await handle.waitForPlayout()
if let failure = handle.error { print("speech failed: \(failure)") }
print(handle.interrupted)

for try await chunk in try await RunAnywhere.tts.synthesizeStream("Long passage...") {
    // chunk.data / chunk.index / chunk.isFinal
}
let voices = try await RunAnywhere.tts.voices()   // [Voice] == [RATTSVoiceInfo]
```

`speak` throws only for "SDK not ready" and "no voice loaded". Synthesis and playback failures arrive on `handle.error` after `waitForPlayout()` resolves.

## VAD

```swift
let result = try await RunAnywhere.vad.detect(
    .float32(samples: frame),
    options: VadOptions(activationThreshold: 0.5, minSpeechMs: 250, minSilenceMs: 500, prefixPaddingMs: 300)
)
print(result.isSpeech, result.probability, result.segments)
```

Those are the IDL defaults; `activationThreshold: nil` uses the model's calibrated value. VAD needs raw PCM, so `.wav` and `.file` inputs throw `invalidInput`.

Live detection. `vad.openStream` is not throwing: preflight failures arrive as `.failed` on `events`.

```swift
let stream = RunAnywhere.vad.openStream(format: AudioFormatSpec(encoding: .pcmS16Le, sampleRate: 16000))
Task {
    for try await event in stream.events {
        switch event {
        case .speechStarted(let ts): print("start \(ts ?? 0)")
        case .speechEnded(let ts):   print("end \(ts ?? 0)")
        case .activity(let isSpeech, let probability, _): print(isSpeech, probability)
        case .failed(let error): print(error.message)
        case .completed: break
        }
    }
}
stream.pushFrame(AudioFrame(samples: pcm, sampleCount: pcm.count / 2))
stream.finish()
await stream.close()
try await RunAnywhere.vad.reset()   // clear rolling state between recordings
```

## Voice session

One call replaces loading three models, ensuring a VAD, and composing the agent. The session downloads what is missing, ensures the catalogued Silero VAD is resident, and owns the microphone.

```swift
public func createSession(
    stt: ModelRef, llm: ModelRef, tts: ModelRef,
    vad: VadOptions? = nil,
    turnHandling: TurnHandlingOptions? = nil,
    generation: LlmOptions? = nil,
    downloadIfNeeded: Bool = true
) async throws -> VoiceSession
```

```swift
let session = try await RunAnywhere.voice.createSession(
    stt: ModelRef(id: "whisper-base"),
    llm: ModelRef(id: "lfm2-350m-q4"),
    tts: ModelRef(id: "piper-en-us", voice: "en_US-amy")   // voice selects within the TTS model
)

// Subscribe BEFORE start(); reading `events` installs the native callback and
// does not open the microphone.
let events = session.events
let eventTask = Task {
    for try await event in events {
        switch event {
        case .userTranscribed(let text, let isFinal): print("user: \(text) final=\(isFinal)")
        case .agentStateChanged(let state):           print(state)  // .listening / .thinking / .speaking
        case .agentResponse(let text):                print(text, terminator: "")
        case .speechStarted, .speechEnded:            break
        case .inputSilent(let detail):                print("mic is silent: \(detail)")
        case .error(let message, let recoverable):    print(message, recoverable)
        }
    }
}

try session.start()                    // opens the microphone, begins turn-taking
try await session.say("Ready when you are.")   // -> SpeechHandle, outside the turn loop
await session.interrupt()              // cut the agent off, keep the session open
await session.close()                  // stop capture, tear down, release native resources
eventTask.cancel()
```

`ModelRef` is `ExpressibleByStringLiteral`, so `stt: "whisper-base"` works when no voice id is needed.

`.inputSilent` is distinct from `.error`: the pipeline is healthy and the microphone is delivering digital silence (muted, wrong input device, or no device). Render it as a hint, not a failure.

Turn handling is partially carried. `TurnHandlingOptions(endpointing:interruption:)` exists with `Endpointing(minDelayMs: 500, maxDelayMs: 3000)` and `Interruption(enabled: true, minDurationMs: 500)`, but only `vad.activationThreshold` and `endpointing.minDelayMs` reach the compose ABI today. The rest is logged and ignored.

## Other capabilities

### Embeddings and rerank

```swift
// Uses the resident .embedding model; throws modelNotLoaded when none is loaded.
// pooling: .mean / .cls / .last
let vectors = try await RunAnywhere.embeddings.embed(
    ["hello", "world"],
    options: EmbedOptions(normalize: true, pooling: .mean)
)
print(vectors[0].index, vectors[0].vector.count)

let ranked = try await RunAnywhere.rerank.rerank(query: "cats", documents: docs, topN: 5)
for item in ranked { print(docs[item.index], item.relevanceScore) }
```

### RAG

```swift
let session = try await RunAnywhere.rag.open(
    embeddingModel: "minilm",
    llmModel: "lfm2-350m-q4",                 // nil opens a retrieval-only session
    config: RagConfig(retrievalTopK: 5, chunkSize: 512, chunkOverlap: 64)
)
try await session.ingest(document: RagDocument(text: notes, metadata: ["source": "notes"]))
try await session.ingest(documents: [RagDocument.file("/path/manual.txt")])

let matches = try await session.search(query: "battery replacement", topK: 3)
let answer = try await session.query(question: "How do I replace the battery?")
print(answer.answer, answer.sources.map(\.score))

// RagEvent: .retrieved([Match]) / .token(text:kind:) / .completed(RagResult)
for try await event in try await session.queryStream(question: "Summarize the manual") {
    if case .token(let text, _) = event { print(text, terminator: "") }
}

let stats = try await session.stats()   // documentCount / chunkCount / indexSizeBytes
try await session.clear()
await session.close()
```

`RagConfig.persistPath` is kept for API stability but has no wire home and no effect.

### LoRA, images, diarization, segmentation

```swift
// Register the adapter first (models.register or lora.registerArtifact).
try await RunAnywhere.lora.apply(adapterId: "chat-tuned", scale: 0.8)  // nil scale = catalog default
try await RunAnywhere.lora.remove(adapterId: "chat-tuned")
try await RunAnywhere.lora.removeAll()

let image = try await RunAnywhere.images.generate(
    prompt: "a red bicycle",
    options: ImageOptions(width: 512, height: 512, steps: 20, guidanceScale: 7.5)
)
print(image.images.first?.width ?? 0, image.seed)

let speakers = try await RunAnywhere.diarization.diarize(.float32(samples: pcm))
print(speakers.speakerCount, speakers.segments.map(\.speakerId))

let mask = try await RunAnywhere.segmentation.segment(.file(path))
print(mask.width, mask.height, mask.classes.map(\.label))
```

Diffusion needs `RunAnywhereONNX` or `RunAnywhereNeuRT` (CoreML). `ImageOptions.mode` is `.generate` or `.inpaint(input:mask:)`; `reportPartials` is kept for stability but has no effect.

### Connect (trusted LAN)

`ConnectSession` shares one loaded model across devices on a trusted LAN over `_runanywhere-connect._tcp`. macOS hosts; iOS and iPadOS connect as clients. There is no TLS or pairing in this release. React Native, Flutter, Web, and Electron are not Connect participants.

```swift
@MainActor let connect = ConnectSession()   // ObservableObject

// macOS host. A host cannot start without a selected model. The handler type is
// (RALLMGenerateRequest) async throws -> AsyncStream<RALLMStreamEvent>, so it is
// fed by the proto-typed flat verb rather than llm.generateStream.
try await connect.startHosting(model: selectedModel) { request in
    try await RunAnywhere.generateStream(request)
}
connect.stopHosting()

// iOS client. Clients adopt the host's model; no client-side download.
try await connect.startBrowsing()
try await connect.connect(to: connect.availableHosts[0])
let events = try await connect.generateStream(request)   // request: RALLMGenerateRequest
connect.cancelGeneration(requestID: nil)
connect.disconnect()
```

Published state: `status: ConnectSessionStatus`, `availableHosts`, `activeHost`, `activeModel`, `activeClientCount`, `lastError`.

## Events

Two surfaces. `RunAnywhere.events` is an `AsyncStream<SdkEvent>` of folded lifecycle breadcrumbs; `RunAnywhere.eventBus` (`EventBus.shared`) is a Combine publisher over raw `RASDKEvent` protos. There is no typed `subscribe(to:)` and no `ModelDownloadProgressEvent` / `GenerationStartedEvent` type.

```swift
import Combine

for await event in RunAnywhere.events {
    switch event {
    case .ready:                               print("SDK ready")
    case .modelLoaded(let id, let category):   print("loaded \(id) \(category)")
    case .modelUnloaded(let id):               print("unloaded \(id)")
    case .error(let message, let recoverable): print(message, recoverable)
    }
}

RunAnywhere.eventBus.events                  // AnyPublisher<RASDKEvent, Never>
RunAnywhere.eventBus.events(for: .llm)       // filtered by RAEventCategory
RunAnywhere.eventBus.llmEvents               // .llm/.stt/.tts/.model/.error/.sdk/.rag shortcuts
RunAnywhere.eventBus.modelEventPayloads      // AnyPublisher<RAModelEvent, Never>
RunAnywhere.eventBus.voiceEventPayloads      // AnyPublisher<RAVoiceEvent, Never>
RunAnywhere.eventBus.componentLifecycleEventPayloads
let cancellable = RunAnywhere.eventBus.on { event in print(event.category) }
```

Download byte counts come from the `models.download(id:)` stream itself, not from the event bus.

## Error handling

Every SDK error is an `SDKException` struct wrapping the generated `RASDKError` proto. It is not an enum, so `catch RunAnywhereError.modelNotFound` does not compile. Match on `error.code`.

```swift
do {
    try await RunAnywhere.models.load(id: "lfm2-350m-q4")
} catch let error as SDKException {
    switch error.code {
    case .modelNotFound:        print("Register and download it first")
    case .modelNotLoaded:       print("Pass options.model or call models.load(id:)")
    case .modelLoadFailed:      print("Load failed: \(error.message)")
    case .insufficientMemory:   print("Try a smaller model")
    case .notInitialized:       print("Call RunAnywhere.initialize first")
    case .invalidConfiguration: print("Bad options: \(error.fieldPath ?? "")")
    case .downloadFailed, .networkError: print("Network problem")
    default:                    print("[\(error.category)] \(error.code): \(error.message)")
    }
} catch {
    print("Unexpected: \(error)")
}
```

`SDKException` members: `code: RAErrorCode`, `category: RAErrorCategory`, `message: String`, `fieldPath: String?` (dot path such as `"STTOptions.sampleRate"`), `proto: RASDKError`, `underlying: (any Error)?`, `stackTrace: [String]`. It conforms to `LocalizedError`, and `errorDescription` appends the backend's nested detail when present.

Common `RAErrorCode` values by area:

- **Init**: `notInitialized`, `alreadyInitialized`, `initializationFailed`, `invalidConfiguration`, `invalidApiKey`, `invalidParameter`
- **Model**: `modelNotFound`, `modelLoadFailed`, `modelValidationFailed`, `modelIncompatible`, `invalidModelFormat`, `modelNotLoaded`
- **Generation**: `generationFailed`, `generationTimeout`, `contextTooLong`, `tokenLimitExceeded`, `inferenceFailed`, `generationCancelled`
- **Network / storage**: `networkUnavailable`, `networkError`, `downloadFailed`, `timeout`, `partialDownload`, `insufficientStorage`, `storageFull`, `fileNotFound`, `permissionDenied`
- **Hardware / state**: `hardwareUnsupported`, `insufficientMemory`, `componentNotReady`, `invalidState`, `serviceNotAvailable`, `processingFailed`, `notSupported`
- **Validation**: `validationFailed`, `invalidInput`, `invalidFormat`, `emptyInput`, `invalidArgument`
- **Audio / speech**: `audioFormatNotSupported`, `microphonePermissionDenied`, `insufficientAudioData`, `emptyAudioBuffer`, `languageNotSupported`, `voiceNotAvailable`, `streamingNotSupported`, `streamCancelled`
- **Provider**: `noCapableProvider` (C ABI -422), `providerNotFound`, `backendNotFound`, `backendUnavailable`

`RAErrorCategory` values: `.network`, `.validation`, `.model`, `.component`, `.io`, `.auth`, `.internal`, `.configuration`, `.unspecified`.

## Debugging

```bash
# Simulator
log stream --predicate 'subsystem CONTAINS "com.runanywhere"' --info --debug

# Physical device
idevicesyslog | grep "com.runanywhere"
```

`.development` sets the default log level to `.debug`, `.production` to `.warning`. There is no Pulse integration; the package's only dependencies are swift-crypto, Files, DeviceKit, swift-protobuf, mlx-swift, mlx-swift-lm, mlx-audio-swift, and swift-transformers.

## Deprecated surface (works on published 0.20.14)

These still compile and are `@available(*, deprecated)`. They are proto-typed: the arguments are generated `RA*` messages, not plain Swift values. Use the namespace API above for new code.

**Lifecycle.** `initialize(apiKey:baseURL:environment:)` (both the `String` and `URL` overloads) is renamed to `baseUrl`. `completeServicesInitialization() async throws` is no longer needed. `isInitialized` / `isActive` / `areServicesReady` are replaced by `isReady`.

**Models.** `registerModel(id:name:url:framework:modality:artifactType:memoryRequirement:supportsThinking:supportsLora:cuaProfile:) async throws -> RAModelInfo` becomes `models.register(_:)`. `downloadModel(_ model: RAModelInfo, onProgress:) async throws -> RADownloadProgress` and `downloadModelStream(_ model: RAModelInfo) -> AsyncThrowingStream<RADownloadProgress, Error>` become `models.download(id:)`. `loadModel(_ request: RAModelLoadRequest) async -> RAModelLoadResult` becomes `models.load(id:options:)`; `unloadModel(_ request: RAModelUnloadRequest) async -> RAModelUnloadResult` becomes `models.unload(id:)` / `unloadAll(category:)` (the namespace's own `models.unload(category:)` is also deprecated). `currentModel(_:)`, `modelInfoForCategory(_:)`, and `getStorageInfo(_:)` become `models.state()`; `deleteModel(_ modelId: String)` becomes `models.delete(id:)`.

**LLM.** `generate(prompt:options: RALLMGenerationOptions?) async throws -> RALLMGenerationResult` and `generateStream(prompt:options: RALLMGenerationOptions?) async throws -> AsyncStream<RALLMStreamEvent>` become `llm.generate` / `llm.generateStream`. `generate(_ request: RALLMGenerateRequest)` and `generateStream(_ request:)` take the raw proto. `cancelGeneration()` is replaced by cancelling the consuming `Task`, and `aggregateStream(prompt:events:onThinking:onToken:)` by the `.completed` event's result. `generateStructured(prompt:schema:options: RALLMGenerationOptions?) async throws -> RAStructuredOutputResult`, `generateWithStructuredOutput(...)`, and `extractStructuredOutput(text:schema:)` become `llm.generateStructured(prompt:schema:mode:options:)`.

**STT / TTS / VAD.** `transcribe(audio: Data, options: RASTTOptions = .defaults()) async throws -> RASTTOutput` becomes `stt.transcribe(_:options:)`; `transcribeStream(audio: AsyncStream<Data>, options:) -> AsyncStream<RASTTPartialResult>` and the namespace's own `stt.transcribeStream(_:options:)` become `stt.openStream(format:options:)`; `sttState()` becomes `stt.state()`. `synthesize(_:options: RATTSOptions) async throws -> RATTSOutput`, `synthesizeStream(_:options:) -> AsyncStream<RATTSOutput>`, and `speak(_:options:) async throws -> RATTSSpeakResult` become the `tts` namespace verbs; `stopSpeaking()`, `stopSynthesis()`, and `tts.stop()` become `handle.interrupt()`; `ttsState()` becomes `tts.voices()`. `vad.detectStream(_:options:)` becomes `vad.openStream(format:options:)`.

**Voice agent.** `initializeVoiceAgent(_ config: RAVoiceAgentComposeConfig)`, `initializeVoiceAgentWithLoadedModels(...)`, `processVoiceTurn(_ audioData: Data) async throws -> RAVoiceAgentResult`, `streamVoiceAgent() -> AsyncStream<RAVoiceEvent>`, `cleanupVoiceAgent()`, and `ensureDefaultVAD(modelID:)` are all replaced by `voice.createSession(...)` and the returned `VoiceSession`. `getVoiceAgentComponentStates()` becomes `componentLifecycleSnapshot(_:)`.

**Option properties.** `LoadOptions.framework` and `LoadOptions.useGpu` map into `backendPreferences` and `accelerator`; `RagConfig.topK` is renamed `retrievalTopK`.

Names that never existed on any released version and simply do not compile: `RunAnywhere.chat`, `LLMGenerationOptions`, `Generatable`, `RunAnywhereError`, `isModelLoaded`, `loadSTTModel`, `loadTTSModel`, `getModelSize`, `TTSOptions`, string-argument `downloadModel`/`loadModel`, and `eventBus.subscribe(to:)`.

## Resources

- Docs: [docs.runanywhere.ai/swift/introduction](https://docs.runanywhere.ai/swift/introduction)
- Source: [sdk/runanywhere-swift/](https://github.com/RunanywhereAI/runanywhere-sdks/tree/main/sdk/runanywhere-swift)
- Example app: [examples/ios/RunAnywhereAI/](https://github.com/RunanywhereAI/runanywhere-sdks/tree/main/examples/ios/RunAnywhereAI)
- Releases: [github.com/RunanywhereAI/runanywhere-sdks/releases](https://github.com/RunanywhereAI/runanywhere-sdks/releases)
- Issues: [github.com/RunanywhereAI/runanywhere-sdks/issues](https://github.com/RunanywhereAI/runanywhere-sdks/issues)
- Discord: [discord.gg/N359FBbDVd](https://discord.gg/N359FBbDVd)
