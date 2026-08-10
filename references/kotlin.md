# RunAnywhere Kotlin SDK Reference

On-device AI for Android: LLM, VLM, STT, TTS, VAD, voice sessions, embeddings, reranking, RAG, and LoRA. The SDK is an Android library (`com.android.library`), not a JVM/desktop artifact.

Verified against monorepo HEAD `89de67b` (0.20.14 line) on 2026-08-10.

## Install

Add to your app module's `build.gradle.kts`:

```kotlin
dependencies {
    // Core SDK (required)
    implementation("io.github.sanchitmonga22:runanywhere-sdk:0.20.14")

    // LLM + VLM via llama.cpp (~34 MB)
    implementation("io.github.sanchitmonga22:runanywhere-llamacpp:0.20.14")

    // STT, TTS, VAD via ONNX/Sherpa (~25 MB)
    implementation("io.github.sanchitmonga22:runanywhere-onnx:0.20.14")

    // Optional: Qualcomm Hexagon NPU (QNN). Qualcomm devices only.
    implementation("io.github.sanchitmonga22:runanywhere-qhexrt-android:0.20.14")
}
```

Artifact ids are set in `sdk/runanywhere-kotlin/build.gradle.kts:521` (`runanywhere-sdk`), `sdk/runanywhere-kotlin/modules/runanywhere-core-llamacpp/build.gradle.kts:299`, `sdk/runanywhere-kotlin/modules/runanywhere-core-onnx/build.gradle.kts:332`, and `sdk/runanywhere-kotlin/modules/runanywhere-core-qhexrt/build.gradle.kts:220`. The Maven group is `io.github.sanchitmonga22` unless the build runs under JitPack, in which case it publishes as `com.github.RunanywhereAI.runanywhere-sdks` (repo-root `jitpack.yml` plus `build.gradle.kts:42-48`).

> **Published version note.** The newest artifacts actually on Maven Central are **0.20.12**, which predates PR #605 and therefore has **no namespace API at all**. Everything in this document below the Install section (`RunAnywhere.models`, `.llm`, `.stt`, `.tts`, `.vad`, `.vlm`, `.voice`, `.rag`, `.lora`, `.embeddings`, `.rerank`) requires **0.20.13 or newer**: `v0.20.13` is the first git tag containing the #605 merge commit `a9b542f`. Neither 0.20.13 nor 0.20.14 has been published to Maven Central, so the namespace API is **not yet installable from Maven Central at all**. The SDK README already prints 0.20.14 coordinates, but pinning them will fail to resolve until the next publish. Until then either build the tag yourself (JitPack coordinates above) or use the pre-#605 flat verbs documented in [Deprecated surface (works on published 0.20.12)](#deprecated-surface-works-on-published-02012).

## Requirements

| Requirement | Minimum |
|-------------|---------|
| Android | API 24+ (Android 7.0+) |
| Kotlin | 2.0+ (SDK compiles with 2.4.0) |
| JVM / Java | 17 (`JavaVersion.VERSION_17`, `jvmToolchain(17)`) |

Manifest permissions:

```xml
<!-- Model downloads and SDK auth -->
<uses-permission android:name="android.permission.INTERNET" />

<!-- Microphone: STT, VAD, voice sessions -->
<uses-permission android:name="android.permission.RECORD_AUDIO" />
```

Not supported on this platform: hosting a Connect session (Android is a Connect *client* only; the host is the macOS Swift app).

## Initialize

Two steps, in this order: register backends, then initialize. Registering after `initialize()` races model loads against backend registration and fails with "No provider can handle the request".

`LlamaCPP.register()` and `ONNX.register()` are `suspend` functions, so initialization runs from a coroutine.

```kotlin
import com.runanywhere.sdk.core.onnx.ONNX
import com.runanywhere.sdk.llm.llamacpp.LlamaCPP
import com.runanywhere.sdk.public.RunAnywhere
import com.runanywhere.sdk.public.api.Environment
import kotlinx.coroutines.CoroutineScope
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.SupervisorJob
import kotlinx.coroutines.launch

class MyApplication : Application() {
    private val scope = CoroutineScope(SupervisorJob() + Dispatchers.Default)

    override fun onCreate() {
        super.onCreate()
        scope.launch { setupSdk() }
    }

    private suspend fun setupSdk() {
        // 1. Backends first. Tolerate a missing native lib so a slimmed build still boots.
        runCatching { LlamaCPP.register() }
        runCatching { ONNX.register() }

        // 2. Keyless development: no apiKey, no baseUrl. Always resolves to the
        //    development envelope regardless of the `environment` argument.
        RunAnywhere.initialize(context = this@MyApplication)
    }
}
```

Production, with a control plane:

```kotlin
RunAnywhere.initialize(
    context = this,
    apiKey = BuildConfig.RUNANYWHERE_API_KEY,
    baseUrl = BuildConfig.RUNANYWHERE_BASE_URL,
    environment = Environment.SDK_ENVIRONMENT_PRODUCTION,
)
```

`initialize` overloads (`RunAnywhere.kt:412-470`):

| Signature | Notes |
|-----------|-------|
| `initialize(apiKey: String? = null, baseUrl: String? = null, environment: Environment = SDK_ENVIRONMENT_PRODUCTION)` | No Android context wired; storage paths unset |
| `initialize(context: Context, apiKey: String? = null, baseUrl: String? = null, environment: Environment = SDK_ENVIRONMENT_PRODUCTION)` | Canonical on Android. Retains the application context, never the activity |
| `initialize(apiKey: String, baseUrl: URL, ...)` and `initialize(context: Context, apiKey: String, baseUrl: URL, ...)` | Same, with a typed `java.net.URL` control plane |

The call returns as soon as local inference is usable. Auth, device registration, and catalog fetch continue in the background and retry, so there is no second phase to remember.

`Environment` is a typealias for `ai.runanywhere.proto.v1.SDKEnvironment`. Cases carry the proto prefix and there is **no staging value**: only `SDK_ENVIRONMENT_UNSPECIFIED` (0), `SDK_ENVIRONMENT_DEVELOPMENT` (1), and `SDK_ENVIRONMENT_PRODUCTION` (3).

Useful properties on `RunAnywhere`: `isReady`, `isInitialized`, `isActive`, `version`, `environment`, `events: Flow<SdkEvent>`.

Debug logging (extension functions declared in `RunAnywhereLogging.kt`, package `com.runanywhere.sdk.public.extensions`):

```kotlin
import com.runanywhere.sdk.public.extensions.setDebugMode
import com.runanywhere.sdk.public.extensions.setLocalLoggingEnabled

if (BuildConfig.DEBUG) RunAnywhere.setDebugMode(true) else RunAnywhere.setLocalLoggingEnabled(false)
```

## Backend registration

| Backend | Object | Artifact | Serves |
|---------|--------|----------|--------|
| llama.cpp | `com.runanywhere.sdk.llm.llamacpp.LlamaCPP` | `runanywhere-llamacpp` | GGUF LLM and VLM |
| ONNX / Sherpa | `com.runanywhere.sdk.core.onnx.ONNX` | `runanywhere-onnx` | STT, TTS, VAD, embeddings |
| Qualcomm NPU | `com.runanywhere.sdk.npu.qhexrt.QHexRT` | `runanywhere-qhexrt-android` | QNN / Hexagon |

`LlamaCPP.register()` and `ONNX.register()` must run **before** `RunAnywhere.initialize`. `QHexRT.register()` is the exception: it runs **after** initialize, because its DSP skel installer needs the application context that `initialize(context = ...)` installs. Registration is rejected internally on parts outside the device-validated V75/V79/V81 set, so calling it unconditionally is safe.

```kotlin
import com.runanywhere.sdk.npu.qhexrt.QHexRT

RunAnywhere.initialize(context = this)
QHexRT.register()
```

`ONNX` and `LlamaCPP` also expose `unregister()`.

## Models

Import the namespace extension property explicitly: `import com.runanywhere.sdk.public.api.models`.

### Register

`RunAnywhere.models.register(model: ModelRegistration): ModelInfo`. Build the argument with one of three factories.

```kotlin
import com.runanywhere.sdk.public.api.InferenceFramework
import com.runanywhere.sdk.public.api.ModelCategory
import com.runanywhere.sdk.public.api.ModelRegistration
import com.runanywhere.sdk.public.api.models

// Single downloadable file
val info = RunAnywhere.models.register(
    ModelRegistration.url(
        id = "qwen3-0.6b",
        name = "Qwen3 0.6B",
        url = "https://huggingface.co/Qwen/Qwen3-0.6B-GGUF/resolve/main/Qwen3-0.6B-Q8_0.gguf",
        framework = InferenceFramework.INFERENCE_FRAMEWORK_LLAMA_CPP,
        category = ModelCategory.MODEL_CATEGORY_LANGUAGE,
    ),
)
```

The three factories and their required parameters:

| Factory | Required | Optional |
|---------|----------|----------|
| `ModelRegistration.url(...)` | `name`, `url`, `framework` | `category` (default `MODEL_CATEGORY_LANGUAGE`), `id`, `memoryBytes`, `downloadBytes`, `supportsThinking`, `supportsLora`, `cuaProfile` |
| `ModelRegistration.archive(...)` | `name`, `url`, `framework`, `structure: ArchiveStructure` | `archiveType`, `category`, `id`, `memoryBytes`, `supportsThinking`, `supportsLora`, `cuaProfile` |
| `ModelRegistration.multiFile(...)` | `id`, `name`, `framework`, `files: List<ModelFileDescriptor>` | `category`, `memoryBytes`, `downloadBytes`, `contextLength`, `supportsThinking`, `cuaProfile` |

The `url` factory passes through to the commons registry factory, which resolves `hf.co/org/repo[:quant]` references: quant selection, `mmproj` pairing for multimodal GGUF, sharded GGUF sets, and checksums. So a bare folder reference works in place of a direct file URL.

`InferenceFramework` (aliased as `Backend`) values you will actually use on Android: `INFERENCE_FRAMEWORK_LLAMA_CPP` (2), `INFERENCE_FRAMEWORK_ONNX` (1), `INFERENCE_FRAMEWORK_SHERPA` (23), `INFERENCE_FRAMEWORK_QHEXRT` (24).

### Download

`RunAnywhere.models.download(id: String): Flow<DownloadEvent>`. Cancelling the flow stops the transfer and preserves resume bytes. The stream always ends in `Completed` or `Failed`, never a fabricated success.

```kotlin
import com.runanywhere.sdk.public.api.DownloadEvent

RunAnywhere.models.download("qwen3-0.6b").collect { event ->
    when (event) {
        is DownloadEvent.Started -> showSpinner()
        is DownloadEvent.Progress -> {
            // `fraction` prefers overallProgress, falls back to the byte ratio,
            // and is null when the size is unknown. Show an indeterminate bar then.
            setProgress(event.fraction)
            setRate(event.bytesPerSecond)     // null until measured, never a fake 0
            setEta(event.etaSeconds)          // null when size or rate is unknown
            if (event.totalFiles > 1) {
                setFileLabel("${event.currentFileIndex + 1} of ${event.totalFiles}")
            }
            if (event.retryAttempt > 0) setRetryBadge(event.retryAttempt)
        }
        is DownloadEvent.Verifying -> setStage("Verifying")
        is DownloadEvent.Extracting -> setStage("Extracting", event.percent)
        is DownloadEvent.Completed -> finish(event.model)
        is DownloadEvent.Failed -> showError(event.error)
        is DownloadEvent.Cancelled -> dismiss()
    }
}
```

`DownloadEvent.Progress` fields (PR #641), all optional past the byte counts:

| Field | Type | Meaning |
|-------|------|---------|
| `bytesDone` / `bytesTotal` | `Long` | Bytes for the *current file* |
| `file` | `String?` | Current file name |
| `bytesPerSecond` | `Float?` | Measured throughput. Null until known |
| `etaSeconds` | `Long?` | Projected seconds remaining. Null when unknown |
| `retryAttempt` | `Int` | 0 on first attempt; above 0 means it recovered from a failure |
| `overallProgress` | `Float?` | 0.0 to 1.0 across every file in the plan |
| `currentFileIndex` | `Int` | 0-based position in the planned file list |
| `totalFiles` | `Int` | 1 for a single-file model |
| `fraction` | `Float?` (computed) | `overallProgress`, else the byte ratio, else null |

Prefer `fraction` over `bytesDone / bytesTotal`: a multi-file model's byte counts are per-file, so a raw ratio fills and resets once per file and reads as a stall.

### Load and unload

```kotlin
val loaded = RunAnywhere.models.load("qwen3-0.6b")   // downloads first if bytes are absent
println("${loaded.id} on ${loaded.actualBackend}")

RunAnywhere.models.unload("qwen3-0.6b")              // one model by id, idempotent
RunAnywhere.models.unloadAll(ModelCategory.MODEL_CATEGORY_LANGUAGE)  // by category
RunAnywhere.models.unloadAll()                       // everything
loaded.close()                                       // same residency as unload(id)
```

`load(id: String, options: LoadOptions? = null): LoadedModel`. `LoadedModel` carries `id`, `category`, `requestedBackend`, `actualBackend`, `actualDevice`, `runtimeVersion`, `abiVersion`, `fallbackReason`, and a suspending `close()`.

`LoadOptions` accepts `backendPreferences: List<BackendPreference>`, `accelerator: AcceleratorPolicy?`, `contextLength: Int?`, `threads: Int?`, `forceReload: Boolean`, plus the deprecated `framework` and `useGpu` aliases. Only the **first** backend preference reaches commons today. Passing `contextLength`, `threads`, `accelerator`, or more than one backend preference **throws** `SDKException.invalidConfiguration` rather than being silently dropped, because the native load ABI cannot carry them yet.

Explicit register then download then load is optional for catalog models: `models.load` auto-downloads missing bytes, and naming a model in `LlmOptions.model` auto-loads (downloading if needed).

### Inspect

```kotlin
import com.runanywhere.sdk.public.api.ModelFilter

val all = RunAnywhere.models.list()
val onDisk = RunAnywhere.models.list(ModelFilter(downloadedOnly = true))
val chat = RunAnywhere.models.list(ModelFilter(category = ModelCategory.MODEL_CATEGORY_LANGUAGE))

val info = RunAnywhere.models.get("qwen3-0.6b")      // ModelInfo?, null when unregistered
val isDownloaded = info?.local_path?.isNotEmpty() == true

val state = RunAnywhere.models.state()
println(state.loaded)                                 // Map<ModelCategory, ModelInfo>
println(state.storageUsedBytes to state.storageFreeBytes)

RunAnywhere.models.delete("qwen3-0.6b")               // removes files, keeps registration
RunAnywhere.models.unregister("qwen3-0.6b")           // metadata only; unload + delete first
```

`ModelFilter(category, framework, downloadedOnly, search)`. `ModelInfo` is the proto record, so its fields are snake_case: `id`, `name`, `category`, `format`, `framework`, `local_path`, `download_size_bytes`, `memory_required_bytes`.

## Text generation

`import com.runanywhere.sdk.public.api.llm`.

```kotlin
import com.runanywhere.sdk.public.api.LlmOptions
import com.runanywhere.sdk.public.api.llm

val result = RunAnywhere.llm.generate(
    "Explain quantum computing in two sentences.",
    LlmOptions(model = "qwen3-0.6b", maxOutputTokens = 150, temperature = 0.7f),
)
println(result.text)
println("${result.outputTokens} tokens at ${result.tokensPerSecond} tok/s, TTFT ${result.timeToFirstTokenMs}ms")
```

Multi-turn, using `ChatMessage` (oldest first; the last message is the turn the model answers):

```kotlin
import com.runanywhere.sdk.public.api.ChatMessage
import com.runanywhere.sdk.public.api.ChatRole

val reply = RunAnywhere.llm.generate(
    listOf(
        ChatMessage(ChatRole.SYSTEM, "You are terse."),
        ChatMessage(ChatRole.USER, "What is a GGUF file?"),
        ChatMessage(ChatRole.ASSISTANT, "A quantized model container for llama.cpp."),
        ChatMessage(ChatRole.USER, "Why is it fast to load?"),
    ),
)
```

### Streaming

`generateStream` returns `Flow<GenerationEvent>`. The terminal `Completed` event carries the metrics block; there is no separate metrics awaitable. Cancelling the collecting coroutine dispatches the native cancel.

```kotlin
import com.runanywhere.sdk.public.api.GenerationEvent
import com.runanywhere.sdk.public.api.GenerationResult

var completed: GenerationResult? = null
RunAnywhere.llm.generateStream("Write a haiku about batteries.", LlmOptions(temperature = 0.9f))
    .collect { event ->
        when (event) {
            is GenerationEvent.Started -> clearOutput()
            is GenerationEvent.TextDelta -> append(event.text)
            is GenerationEvent.ReasoningDelta -> appendThinking(event.text)
            is GenerationEvent.Completed -> completed = event.result
            is GenerationEvent.Failed -> throw event.error
            else -> Unit
        }
    }
completed?.let { report(it.tokensPerSecond, it.timeToFirstTokenMs, it.finishReason) }
```

`GenerationEvent` cases: `Started`, `OutputItemAdded`, `TextDelta`, `ReasoningDelta`, `ToolCallAdded`, `ToolArgumentsDelta`, `ToolArgumentsDone`, `Usage`, `Completed`, `Failed`, `Cancelled`. Every case exposes `requestId`; the delta cases add `sequence`, `itemId`, `index`.

A stream that ends without a terminal event emits `Failed`, never a synthesized success. Treat a null `completed` after collection as a failure, not as a finished answer.

### Options and results

`LlmOptions` (defaults read from the IDL `rac_default` annotations):

| Field | Type | Default |
|-------|------|---------|
| `model` | `String?` | `null` (auto-loads when named, downloading if needed) |
| `maxOutputTokens` | `Int` | `LlmOptions.DEFAULT_MAX_OUTPUT_TOKENS` (512 fallback) |
| `temperature` | `Float` | `DEFAULT_TEMPERATURE` (0.7f fallback) |
| `topP` | `Float` | `DEFAULT_TOP_P` (1.0f fallback) |
| `topK`, `minP`, `frequencyPenalty`, `presencePenalty`, `repetitionPenalty`, `seed` | nullable | `null` (engine default applies) |
| `stopSequences` | `List<String>` | empty |
| `systemPrompt` | `String?` | `null` |
| `reasoning` | `ReasoningOptions?` | `null` |
| `tools` | `List<ToolDefinition>` | empty (falls back to the `llm.tools` registry) |
| `toolChoice` | `ToolChoice` | `ToolChoice.Auto` |
| `maxToolCalls` | `Int` | `5` |
| `autoExecute` | `Boolean` | `true` |

`ReasoningOptions(mode: ReasoningMode = ON, includeInOutput: Boolean = false, pattern: String? = null)`.

`GenerationResult`: `text`, `thinkingText`, `toolCalls`, `toolResults`, `finishReason`, `rawFinishReason`, `inputTokens`, `outputTokens`, `timeToFirstTokenMs`, `tokensPerSecond`, `requestId`, `model`, `actualBackend`, `actualDevice`. `FinishReason` is one of `STOP`, `LENGTH`, `TOOL_CALLS`, `CANCELLED`, `CONTENT_FILTER`, `UNKNOWN`.

## Structured output and tool calling

### Structured output

```kotlin
import com.runanywhere.sdk.public.api.JsonSchema
import com.runanywhere.sdk.public.api.StructuredOutputMode

val schema = JsonSchema(
    """
    {"type":"object","properties":{"city":{"type":"string"},"celsius":{"type":"number"}},
     "required":["city","celsius"]}
    """.trimIndent(),
)

val out = RunAnywhere.llm.generateStructured(
    prompt = "Report the weather in Lisbon as JSON.",
    schema = schema,
    mode = StructuredOutputMode.REPAIR,
)
if (out.valid) parse(out.value) else log(out.raw)
```

`generateStructured(prompt, schema, mode = VALIDATION_ONLY, options: LlmOptions? = null): StructuredResult`.

| Mode | Behavior |
|------|----------|
| `VALIDATION_ONLY` (default) | Generate freely, then validate |
| `REPAIR` | Validate, then retry once with a repair instruction when invalid |
| `CONSTRAINED` | Throws `SDKException.unsupportedCapability` at preflight. No constrained-decoding engine is wired in yet |

`StructuredResult`: `value` (parsed JSON text), `raw`, `valid`, `mode`, plus the same metrics block as `GenerationResult`.

### Tool calling

Register tools once, then generate normally. The SDK runs the agent loop inside `llm.generate` when tools are active.

```kotlin
import com.runanywhere.sdk.public.api.llm
import com.runanywhere.sdk.public.extensions.LLM.RAToolValue
import com.runanywhere.sdk.public.extensions.LLM.ToolDefinition
import com.runanywhere.sdk.public.extensions.LLM.ToolParameter
import com.runanywhere.sdk.public.extensions.LLM.ToolParameterType
import com.runanywhere.sdk.public.extensions.LLM.string

// No arguments
RunAnywhere.llm.tools.register(
    ToolDefinition(
        name = "get_battery_level",
        description = "Returns the current battery charge level as a percentage.",
        parameters = emptyList(),
        category = "Utility",
    ),
) { mapOf("percent" to RAToolValue.int(batteryPercent())) }

// With arguments
RunAnywhere.llm.tools.register(
    ToolDefinition(
        name = "calculate",
        description = "Evaluates a math expression with + - * / and parentheses.",
        parameters = listOf(
            ToolParameter(
                name = "expression",
                type = ToolParameterType.STRING,
                description = "The expression to evaluate, e.g. '(3 + 4) * 2'.",
                required = true,
            ),
        ),
    ),
) { args -> mapOf("result" to RAToolValue.string(calculate(args["expression"]?.string.orEmpty()))) }

val answer = RunAnywhere.llm.generate("What is 17 * 23, and how charged is my phone?")
```

`ToolsNamespace`: `register(tool: ToolDefinition, executor: suspend (Map<String, ToolValue>) -> Map<String, ToolValue>)`, `unregister(name: String)`, `list(): List<ToolDefinition>`.

The wire `ToolDefinition` carries `parameters` as one raw JSON Schema **string**. The `ToolDefinition(name, description, parameters: List<ToolParameter>, category)` factory function in `com.runanywhere.sdk.public.extensions.LLM` serializes Kotlin `ToolParameter`s into that schema for you. `ToolParameterType` is `STRING`, `NUMBER`, `INTEGER`, `BOOLEAN`, `ARRAY`, `OBJECT`.

`ToolValue` builders: `RAToolValue.string(v)`, `.int(v)`, `.double(v)`, `.bool(v)`, `.array(values)`, `.object(fields)`. Readers: `.string`, `.number`, `.int`, `.bool`, `.array`, `.object`.

Per-call control lives on `LlmOptions`: `tools` (inline definitions that override the registry), `toolChoice` (`Auto`, `None`, `Required`, `Forced(name)`), `maxToolCalls`, and `autoExecute`. Setting `autoExecute = false` returns the parsed call on `GenerationResult.toolCalls` instead of invoking it.

## VLM (vision-language)

Runs GGUF multimodal models through the `runanywhere-llamacpp` artifact. Register the model under `MODEL_CATEGORY_MULTIMODAL`; the namespace falls back to a resident `MODEL_CATEGORY_VISION` model when no multimodal one is loaded.

```kotlin
import com.runanywhere.sdk.public.api.ImageInput
import com.runanywhere.sdk.public.api.vlm

val caption = RunAnywhere.vlm.generate(
    ImageInput.bitmap(photo),
    "What is in this photo?",
)
println(caption.text)
```

Streaming, which is also the only honest cancellation path (cancelling the flow drops the request lease and calls the native cancel):

```kotlin
var completed: GenerationResult? = null
RunAnywhere.vlm.generateStream(ImageInput.file(jpegPath), "Describe this scene.")
    .collect { event ->
        when (event) {
            is GenerationEvent.TextDelta -> append(event.text)
            is GenerationEvent.Completed -> completed = event.result
            is GenerationEvent.Failed -> throw event.error
            else -> Unit
        }
    }
```

Signatures: `generate(image: ImageInput, prompt: String, options: LlmOptions? = null): GenerationResult` and `generateStream(image, prompt, options): Flow<GenerationEvent>`.

`ImageInput` factories: `file(path)`, `bytes(data)` (JPEG/PNG/WebP), `rawRgb(data, width, height)`, `rawRgba(data, width, height)`, `bitmap(bitmap)`.

A backend whose stream granularity is the whole response emits no deltas at all, so fall back to `completed.text` when the accumulated deltas are blank.

## STT (speech-to-text)

`import com.runanywhere.sdk.public.api.stt`.

### Batch

```kotlin
import com.runanywhere.sdk.public.api.AudioInput
import com.runanywhere.sdk.public.api.SttOptions
import com.runanywhere.sdk.public.api.stt

val transcription = RunAnywhere.stt.transcribe(
    AudioInput.pcm16(recordedBytes, sampleRate = 16_000),
    SttOptions(language = "en", punctuation = true, wordTimestamps = true),
)
println(transcription.text)
println("${transcription.durationMs}ms, confidence ${transcription.confidence}")
transcription.words.forEach { println("${it.text} [${it.startMs}-${it.endMs}]") }
```

`AudioInput` factories: `pcm16(bytes, sampleRate = 16_000, channels = 1)`, `float32(samples: FloatArray, sampleRate)`, `float32Bytes(bytes, sampleRate)`, `wav(bytes)`, `file(path)`.

`SttOptions(language: String? = null, punctuation, wordTimestamps, diarization = false, maxSpeakers: Int? = null, translateToEnglish = false)`. `language` is a BCP-47 tag; null auto-detects.

`Transcription(text, language, confidence, words: List<Word>, durationMs)`. `Word(text, startMs, endMs, confidence, speakerId)`.

`RunAnywhere.stt.state(): SttState` reports `isReady`, `modelId`, `supportsStreaming`, `languages`.

### Live stream

`openStream(format: AudioFormatSpec, options: SttOptions? = null): SttStream`. Raw PCM only; passing a `CONTAINER` encoding throws `SDKException.invalidConfiguration`. Use `transcribe` for containers.

```kotlin
import com.runanywhere.sdk.public.api.AudioEncoding
import com.runanywhere.sdk.public.api.AudioFormatSpec
import com.runanywhere.sdk.public.api.AudioFrame
import com.runanywhere.sdk.public.api.TranscriptionEvent

val stream = RunAnywhere.stt.openStream(
    AudioFormatSpec(AudioEncoding.PCM16, sampleRate = 16_000, channels = 1),
    SttOptions(language = "en"),
)

launch {
    stream.events.collect { event ->
        when (event) {
            is TranscriptionEvent.Partial ->
                showPartial(event.alternatives.firstOrNull()?.text.orEmpty())
            is TranscriptionEvent.TranscriptFinal -> commit(event.segment.text)
            is TranscriptionEvent.Failed -> showError(event.error)
            is TranscriptionEvent.Completed -> done()
            else -> Unit
        }
    }
}

mic.frames.collect { pcm -> stream.pushFrame(AudioFrame(pcm, pcm.size)) }
stream.finish()   // no more audio; backend finalizes
stream.close()
```

`SttStream`: `events: Flow<TranscriptionEvent>`, `pushFrame(AudioFrame)`, `flush()`, `finish()`, `close()`. `AudioFrame(samples: ByteArray, sampleCount: Int, timestampMs: Long? = null)`.

`TranscriptionEvent` cases: `Started`, `SpeechStarted`, `Partial`, `TranscriptFinal`, `SpeechEnded`, `Usage`, `Completed`, `Failed`, `Cancelled`. A `TranscriptFinal` ends an **utterance**, not the session: commons closes a window on trailing silence and keeps the session open for the next phrase, so expect several finals before `Completed`.

## TTS (text-to-speech)

`import com.runanywhere.sdk.public.api.tts`.

```kotlin
import com.runanywhere.sdk.public.api.TtsOptions
import com.runanywhere.sdk.public.api.tts

// Synthesize to a buffer
val audio = RunAnywhere.tts.synthesize("Deployment finished.", TtsOptions(speed = 1.1f))
println("${audio.data.size} bytes at ${audio.sampleRate}Hz, ${audio.durationMs}ms")

// Play through the device. Returns immediately with a handle.
val speech = RunAnywhere.tts.speak("Deployment finished.")
speech.waitForPlayout()
speech.error?.let { throw it }

// Interrupt via the handle. There is no global tts.stop().
speech.interrupt()
```

Streaming synthesis, so playback can begin before the tail is ready:

```kotlin
RunAnywhere.tts.synthesizeStream(longText).collect { chunk ->
    player.enqueue(chunk.data)
    if (chunk.isFinal) player.drain()
}
```

| Member | Signature |
|--------|-----------|
| `synthesize` | `suspend (text: String, options: TtsOptions? = null): Audio` |
| `synthesizeStream` | `(text: String, options: TtsOptions? = null): Flow<AudioChunk>` |
| `speak` | `(text: String, options: TtsOptions? = null): SpeechHandle` (not suspending) |
| `voices` | `suspend (): List<Voice>` |

`TtsOptions(voice: String? = null, language, speed, pitch, format: AudioFormat, sampleRate)`. The rate knob is `speed`, not `rate`. Every default is read from the IDL: `TtsOptions.DEFAULT_LANGUAGE`, `DEFAULT_SPEED`, `DEFAULT_PITCH`, `DEFAULT_FORMAT`, `DEFAULT_SAMPLE_RATE`.

`Audio(data: ByteArray, sampleRate: Int, format: AudioFormat, durationMs: Long)`. `AudioChunk(data, index, isFinal)`.

`SpeechHandle`: `id`, `error: SDKException?`, `interrupted: Boolean`, `suspend interrupt()`, `suspend waitForPlayout()`.

## VAD (voice activity detection)

```kotlin
import com.runanywhere.sdk.public.api.VadOptions
import com.runanywhere.sdk.public.api.vad

val verdict = RunAnywhere.vad.detect(AudioInput.pcm16(frame))
if (verdict.isSpeech) startTurn()
println("${verdict.probability} over ${verdict.segments.size} segments")
```

`detect(audio: AudioInput, options: VadOptions? = null): VadResult`.

`VadOptions(activationThreshold: Float? = null, minSpeechMs, minSilenceMs, prefixPaddingMs)`. A null `activationThreshold` uses the model's calibrated default; the three duration knobs default from the IDL (`VadOptions.DEFAULT_MIN_SPEECH_MS`, `DEFAULT_MIN_SILENCE_MS`, `DEFAULT_PREFIX_PADDING_MS`).

`VadResult(isSpeech: Boolean, probability: Float, segments: List<Segment>)`, `Segment(startMs, endMs)`.

Live detection mirrors STT: `openStream(format: AudioFormatSpec, options: VadOptions? = null): VadStream`, raw PCM only.

```kotlin
import com.runanywhere.sdk.public.api.VadEvent

val stream = RunAnywhere.vad.openStream(AudioFormatSpec(AudioEncoding.PCM16))
launch {
    stream.events.collect { event ->
        when (event) {
            is VadEvent.SpeechStarted -> onTurnStart(event.timestampMs)
            is VadEvent.SpeechEnded -> onTurnEnd(event.timestampMs)
            is VadEvent.Activity -> meter(event.probability)
            is VadEvent.Failed -> showError(event.error)
            VadEvent.Completed -> done()
        }
    }
}
mic.frames.collect { pcm -> stream.pushFrame(AudioFrame(pcm, pcm.size)) }
stream.finish()
```

Each pushed frame is processed immediately against one persistent detector, so transitions surface as they happen.

## Voice session

Full VAD, STT, LLM, TTS turn loop. The session owns its models, its VAD, and the microphone.

```kotlin
import com.runanywhere.sdk.public.api.AgentState
import com.runanywhere.sdk.public.api.ModelRef
import com.runanywhere.sdk.public.api.VoiceEvent
import com.runanywhere.sdk.public.api.voice

// createSession downloads and loads each model and ensures a VAD is resident.
val session = RunAnywhere.voice.createSession(
    stt = ModelRef("whisper-tiny"),
    llm = ModelRef("qwen3-0.6b"),
    tts = ModelRef("piper-en", voice = "en_US-amy-medium"),
    generation = LlmOptions(maxOutputTokens = 120),
)

session.start()   // the ONLY thing that opens the microphone
session.events.collect { event ->
    when (event) {
        is VoiceEvent.UserTranscribed -> showUser(event.text, event.isFinal)
        is VoiceEvent.AgentStateChanged -> when (event.state) {
            AgentState.LISTENING -> setStatus("Listening")
            AgentState.THINKING -> setStatus("Thinking")
            AgentState.SPEAKING -> setStatus("Speaking")
        }
        is VoiceEvent.AgentResponse -> showAgent(event.text)
        is VoiceEvent.SpeechStarted -> micActive(true)
        is VoiceEvent.SpeechEnded -> micActive(false)
        is VoiceEvent.Error -> if (event.recoverable) warn(event.message) else fail(event.message)
    }
}
```

`createSession(stt: ModelRef, llm: ModelRef, tts: ModelRef, vad: VadOptions? = null, turnHandling: TurnHandlingOptions? = null, generation: LlmOptions? = null, downloadIfNeeded: Boolean = true): VoiceSession`.

`ModelRef(id: String, voice: String? = null)`. Only the `tts` ref's `voice` is used.

`VoiceSession`: `events: Flow<VoiceEvent>`, `start()`, `say(text: String): SpeechHandle` (speak outside the turn loop), `suspend interrupt()`, `suspend close()`. Subscribing to `events` does **not** open the microphone; `start()` does. `interrupt()` suspends until the interrupted response, its tools, and its playout have all settled.

`TurnHandlingOptions(endpointing: Endpointing = Endpointing(), interruption: Interruption = Interruption())`, with `Endpointing(minDelayMs = 500, maxDelayMs = 3_000)` and `Interruption(enabled = true, minDurationMs = 500)`.

Caveat worth knowing: the `vad`, `turnHandling`, and `generation` arguments are accepted but the commons voice-agent compose ABI does not carry them yet; the SDK logs a debug line and composes with defaults. Barge-in itself does work: the core reports `INTERRUPT_REASON_USER_BARGE_IN` and the session stops playout.

## Other capabilities on Android

### Embeddings and reranking

Both need a model resident under the matching category (ONNX backend).

```kotlin
import com.runanywhere.sdk.public.api.embeddings
import com.runanywhere.sdk.public.api.rerank

val vectors = RunAnywhere.embeddings.embed(listOf("hello", "goodbye"))
println(vectors.first().vector.size)

val ranked = RunAnywhere.rerank.rerank("battery life", passages, topN = 3)
println(passages[ranked.first().index])
```

`embed(texts: List<String>, options: EmbedOptions? = null): List<Embedding>` with `EmbedOptions(normalize: NormalizeMode = L2, pooling: PoolingMode = MEAN)`. `rerank(query: String, documents: List<String>, topN: Int? = null): List<RankedResult>` where `RankedResult(index, relevanceScore)` points back into `documents`.

### RAG

```kotlin
import com.runanywhere.sdk.public.api.RagDocument
import com.runanywhere.sdk.public.api.RagEvent
import com.runanywhere.sdk.public.api.rag

val rag = RunAnywhere.rag.open(
    embeddingModel = ModelRef("all-minilm-l6-v2"),
    llmModel = ModelRef("qwen3-0.6b"),   // null for a retrieval-only session
)
rag.ingest(RagDocument("Battery replacement is covered for 24 months."))
rag.ingest(RagDocument.file("/sdcard/manual.txt"))

val answer = rag.query("How long is the battery covered?")
println(answer.answer)
answer.sources.forEach { println("${it.score}: ${it.text}") }

rag.queryStream("Summarize the warranty.").collect { event ->
    when (event) {
        is RagEvent.Retrieved -> showSources(event.matches)
        is RagEvent.TextDelta -> append(event.text)
        is RagEvent.Completed -> finish(event.result)
        is RagEvent.Failed -> throw event.error
    }
}
rag.close()
```

`RagSession` also exposes `search(query, topK)` for retrieval without generation, plus `stats(): RagStats(documentCount, chunkCount, indexSizeBytes)` and `clear()`. `RagConfig(topK, chunkSize, chunkOverlap, similarityThreshold, rerank, multiQuery)` configures the session at `open`. Sessions are in-memory for their lifetime; on-disk index persistence was removed, so there is no persist path to set.

### LoRA adapters

```kotlin
import com.runanywhere.sdk.public.api.lora

RunAnywhere.lora.apply("chat-style-v2", scale = 0.8f)
println(RunAnywhere.lora.list().applied)   // List<AppliedAdapter(id, scale)>
RunAnywhere.lora.remove("chat-style-v2")
RunAnywhere.lora.removeAll()
```

`apply` no longer auto-downloads on a cache miss. Download the adapter first (through the models domain) so the catalog entry has a `local_path`, otherwise `apply` throws `SDKException.invalidArgument`.

### Capability probe

```kotlin
val caps = RunAnywhere.capabilities()
if ("vlm" in caps.modalities) enableVisionTab()
caps.unavailable.forEach { println("${it.name}: ${it.reason}") }
```

`capabilities(): SDKCapabilities` returns `modalities`, `backends`, `audioFormats`, `streaming`, `tools`, `rag`, `unavailable`. Android ships every v4 modality (`llm`, `vlm`, `stt`, `tts`, `vad`, `embeddings`, `rerank`, `images`, `diarization`, `segmentation`, `voice`, `rag`, `models`, `lora`, `cua`). Permanently absent by contract: `agents`, `wakeword`, `realtime`.

This is a static per-build manifest, not a runtime probe. A listed namespace can still fail an individual call with `unsupportedCapability` when the resolved engine cannot honor a specific option.

### HuggingFace token

```kotlin
RunAnywhere.setHfToken(token)   // "" clears it; null resets to the HF_TOKEN env fallback
```

The token is attached only to `huggingface.co` API requests, never to subdomains or CDN hosts, never overriding a caller `Authorization`, and it is never logged. Needed for gated or private repos.

### SDK event stream

```kotlin
import com.runanywhere.sdk.public.api.SdkEvent

RunAnywhere.events.collect { event ->
    when (event) {
        SdkEvent.Ready -> onReady()
        is SdkEvent.ModelLoaded -> log("loaded ${event.id} (${event.category})")
        is SdkEvent.ModelUnloaded -> log("unloaded ${event.id}")
        is SdkEvent.Error -> if (event.recoverable) warn(event.message) else fail(event.message)
    }
}
```

### Connect (trusted LAN client)

`com.runanywhere.sdk.public.connect.ConnectSession` is an Android **client** for a language model hosted by a macOS Swift app on the same network. Android does not host in this release.

```kotlin
import com.runanywhere.sdk.public.connect.ConnectSession

val connect = ConnectSession(context)             // creating it never touches the network
connect.state.collect { render(it) }              // StateFlow<ConnectState>
connect.startBrowsing()                           // opt-in; may trigger local-network permission UI
connect.connect(host)                             // host from state.availableHosts
connect.stopBrowsing(); connect.disconnect(); connect.stop()
```

Generation over the link uses the proto-shaped `generateStream(request: RALLMGenerateRequest): Flow<RALLMStreamEvent>` and `cancelGeneration(requestId: String): Boolean` on the session, not the `RunAnywhere.llm` namespace. Discovery uses Android NSD for `_runanywhere-connect._tcp`. `ConnectState` carries `status`, `availableHosts`, `activeHost`, `activeModel`, `isConnected`, `protocolVersion`, `activeSessionId`. Trust model is **trusted LAN only**: no TLS, no pairing PIN. Do not use across untrusted networks. React Native and Flutter ship no Connect client.

## Error handling

There is one exception type. The old taxonomy (`ModelNotFoundException`, `InsufficientMemoryException`, and friends) never existed in this SDK.

```kotlin
import ai.runanywhere.proto.v1.ErrorCode
import com.runanywhere.sdk.foundation.errors.SDKException

try {
    RunAnywhere.models.load(modelId)
    val result = RunAnywhere.llm.generate(prompt)
} catch (e: SDKException) {
    when (e.code) {
        ErrorCode.ERROR_CODE_MODEL_NOT_FOUND -> promptDownload()
        ErrorCode.ERROR_CODE_INSUFFICIENT_MEMORY -> suggestSmallerModel()
        ErrorCode.ERROR_CODE_NOT_INITIALIZED -> initializeSdk()
        ErrorCode.ERROR_CODE_NETWORK_UNAVAILABLE -> showOffline()
        ErrorCode.ERROR_CODE_DOWNLOAD_FAILED -> offerRetry()
        else -> showError(e.errorDescription ?: e.failureReason)
    }
    e.recoverySuggestion?.let { hint(it) }
}
```

`SDKException` wraps the proto-canonical `SDKError`. Members:

| Member | Type | Meaning |
|--------|------|---------|
| `error` | `ai.runanywhere.proto.v1.SDKError` | Wire payload |
| `code` | `ErrorCode` | Positive magnitude of the C ABI code |
| `category` | `ErrorCategory` | Coarse routing bucket |
| `cAbiCode` | `Int?` | Negative `rac_result_t` for round-tripping |
| `nestedMessage` | `String?` | Underlying error message |
| `errorDescription` | `String?` | Human-readable message, null when blank |
| `failureReason` | `String` | `"[CATEGORY] CODE"` one-liner for logs |
| `recoverySuggestion` | `String?` | Guidance for common actionable codes |
| `fieldPath` | `String?` | Dot-path to the failing field on validation errors |
| `telemetryProperties` | `Map<String, String>` | Safe-to-ship telemetry |

`ErrorCategory` values: `UNSPECIFIED`, `NETWORK`, `VALIDATION`, `MODEL`, `COMPONENT`, `IO`, `AUTH`, `INTERNAL`, `CONFIGURATION` (all prefixed `ERROR_CATEGORY_`).

Common `ErrorCode` values (prefixed `ERROR_CODE_`): `NOT_INITIALIZED` (100), `INVALID_CONFIGURATION` (103), `INVALID_API_KEY` (104), `MODEL_NOT_FOUND` (110), `MODEL_LOAD_FAILED` (111), `MODEL_NOT_LOADED` (116), `GENERATION_FAILED` (130), `GENERATION_CANCELLED` (136), `NETWORK_UNAVAILABLE` (150), `DOWNLOAD_FAILED` (153), `TIMEOUT` (155), `INSUFFICIENT_STORAGE` (180).

Cancellation is ordinary coroutine cancellation. Cancel the collecting coroutine or the flow, and the SDK dispatches the native cancel before the blocking JNI worker is joined.

## ProGuard / R8

The SDK ships `consumer-rules.pro`, which is applied automatically. It already keeps `com.runanywhere.sdk.**` (classes, interfaces, enums, constructors, companions, names), JNI native methods, Kotlin metadata, and `ai.onnxruntime.**`. **No manual rules are needed.** In particular, do not add a `-keep class com.llamacpp.**` rule: that package does not exist. The llama.cpp binding lives at `com.runanywhere.sdk.llm.llamacpp`.

## Resources

- Docs: [docs.runanywhere.ai/kotlin/introduction](https://docs.runanywhere.ai/kotlin/introduction)
- Maven Central: [central.sonatype.com/artifact/io.github.sanchitmonga22/runanywhere-sdk](https://central.sonatype.com/artifact/io.github.sanchitmonga22/runanywhere-sdk)
- Source: [sdk/runanywhere-kotlin/](https://github.com/RunanywhereAI/runanywhere-sdks/tree/main/sdk/runanywhere-kotlin)
- Example app: [examples/android/RunAnywhereAI/](https://github.com/RunanywhereAI/runanywhere-sdks/tree/main/examples/android/RunAnywhereAI)
- Issues: [github.com/RunanywhereAI/runanywhere-sdks/issues](https://github.com/RunanywhereAI/runanywhere-sdks/issues)
- Discord: [discord.gg/N359FBbDVd](https://discord.gg/N359FBbDVd)

---

## Deprecated surface (works on published 0.20.12)

Use this section only when you are pinned to `io.github.sanchitmonga22:*:0.20.12`, the newest version currently on Maven Central. These are flat extension functions on the `RunAnywhere` object, imported from `com.runanywhere.sdk.public.extensions.*`, and they speak in raw Wire proto types with snake_case fields.

On 0.20.12 these verbs are the **only** public surface and carry no deprecation annotation. On 0.20.13+ they all still compile but are annotated `@Deprecated` pointing at the namespace equivalents, and several signatures changed. Migrate as soon as a post-#605 artifact is available.

### Init on 0.20.12

The parameter is spelled `baseURL` (not `baseUrl`) and the default environment is `SDK_ENVIRONMENT_DEVELOPMENT` (not production):

```kotlin
LlamaCPP.register()
RunAnywhere.initialize(
    context = this,
    environment = SDKEnvironment.SDK_ENVIRONMENT_DEVELOPMENT,
)
```

### Verb map

| 0.20.12 flat verb | Signature as published | Namespace replacement (0.20.13+) |
|---|---|---|
| `registerModel` | `suspend (id: String? = null, name: String, url: String, framework: InferenceFramework, modality: ModelCategory = MODEL_CATEGORY_LANGUAGE, artifactType: ModelArtifactType? = null, memoryRequirement: Long? = null, supportsThinking: Boolean = false, supportsLora: Boolean = false, downloadSize: Long? = memoryRequirement): RAModelInfo` | `models.register(ModelRegistration.url(...))` |
| `downloadModel` | `suspend (model: RAModelInfo, onProgress: (suspend (DownloadProgress) -> Unit)? = null): DownloadProgress` | `models.download(id): Flow<DownloadEvent>` |
| `downloadModelStream` | `(model: RAModelInfo): Flow<DownloadProgress>` | `models.download(id)` |
| `loadModel` | `suspend (request: RAModelLoadRequest): RAModelLoadResult`, also `suspend (model: RAModelInfo)` | `models.load(id, LoadOptions?)` |
| `unloadModel` | `suspend (request: ModelUnloadRequest): ModelUnloadResult` | `models.unload(id)` / `models.unloadAll(category)` |
| `listModels` | `suspend (request: ModelListRequest = ModelListRequest()): ModelListResult` | `models.list(ModelFilter?)` |
| `getModel` | `suspend (request: ModelGetRequest): ModelGetResult` | `models.get(id)` |
| `currentModel` | `suspend (request: CurrentModelRequest = CurrentModelRequest()): CurrentModelResult` | `models.state()` |
| `generate` | `suspend (prompt: String, options: RALLMGenerationOptions? = null): RALLMGenerationResult` | `llm.generate(prompt, LlmOptions?)` |
| `generateStream` | `(prompt: String, options: RALLMGenerationOptions? = null): Flow<RALLMStreamEvent>` | `llm.generateStream(prompt, LlmOptions?)` |
| `cancelGeneration` | `suspend ()` | Cancel the flow or its coroutine |
| `transcribe` | `suspend (audio: ByteArray, options: RASTTOptions = RASTTOptions.defaults()): RASTTOutput` | `stt.transcribe(AudioInput, SttOptions?)` |
| `transcribeStream` | `(audio: Flow<ByteArray>, options: RASTTOptions = RASTTOptions.defaults()): Flow<RASTTPartialResult>` | `stt.openStream(AudioFormatSpec, SttOptions?)` |
| `synthesize` | `suspend (text: String, options: RATTSOptions = RATTSOptions.defaults()): RATTSOutput` | `tts.synthesize(text, TtsOptions?)` |
| `synthesizeStream` | `(text: String, options: RATTSOptions = RATTSOptions.defaults()): Flow<RATTSOutput>` | `tts.synthesizeStream(text, TtsOptions?)` |
| `speak` | `suspend (text: String, options: RATTSOptions = RATTSOptions.defaults()): TTSSpeakResult` | `tts.speak(text, TtsOptions?): SpeechHandle` |
| `stopSpeaking` / `stopSynthesis` | `suspend ()` | `SpeechHandle.interrupt()` |
| `detectVoiceActivity` | `suspend (audioData: ByteArray, options: RAVADOptions? = null): RAVADResult` | `vad.detect(AudioInput, VadOptions?)` |
| `streamVAD` | `(audio: Flow<ByteArray>, options: RAVADOptions? = null): Flow<RAVADResult>` | `vad.openStream(AudioFormatSpec, VadOptions?)` |
| `resetVAD` | `suspend ()` | No namespace equivalent |

The `RA*` names are typealiases declared in `com.runanywhere.sdk.public.types` (`SwiftAliases.kt`): `RALLMGenerationOptions` = `LLMGenerationOptions`, `RASTTOptions` = `STTOptions`, `RATTSOptions` = `TTSOptions`, `RAVADOptions` = `VADOptions`, `RAModelInfo` = `ModelInfo`, `RAModelLoadRequest` = `ModelLoadRequest`.

### Proto field names on 0.20.12

These are Wire protos, so fields are snake_case positional arguments. Several were renamed after 0.20.12, which is the usual source of "it compiled last week" breakage:

| Options proto | 0.20.12 fields | Renamed at HEAD |
|---|---|---|
| `LLMGenerationOptions` | `max_tokens`, `temperature`, `top_p`, `top_k`, `repetition_penalty`, `system_prompt`, `stop_sequences`, `streaming_enabled`, `seed`, `min_p`, `n_threads`, `tool_calling` | `max_tokens` becomes `max_output_tokens` |
| `STTOptions` | `language`, `language_code`, `enable_punctuation`, `enable_word_timestamps`, `enable_diarization`, `max_speakers`, `translate_to_english`, `sample_rate` | unchanged for these fields |
| `TTSOptions` | `voice`, `language_code`, `speaking_rate`, `pitch`, `volume`, `audio_format`, `sample_rate`, `speaker_id` | `speaking_rate` becomes `speed` |
| `VADOptions` | `threshold`, `min_speech_duration_ms`, `min_silence_duration_ms`, `max_speech_duration_ms` | `threshold` becomes `activation_threshold`; `prefix_padding_ms` added |

Example, written against 0.20.12 exactly:

```kotlin
import com.runanywhere.sdk.public.extensions.generate
import com.runanywhere.sdk.public.extensions.downloadModelStream
import com.runanywhere.sdk.public.extensions.loadModel
import com.runanywhere.sdk.public.types.RALLMGenerationOptions
import com.runanywhere.sdk.public.types.RAModelInfo
import com.runanywhere.sdk.public.types.RAModelLoadRequest

RunAnywhere.downloadModelStream(RAModelInfo(id = modelId)).collect { progress ->
    setProgress(progress.overall_progress)   // not `.progress`
}
RunAnywhere.loadModel(
    RAModelLoadRequest(model_id = modelId, category = ModelCategory.MODEL_CATEGORY_LANGUAGE),
)
val result = RunAnywhere.generate(
    "What is the capital of France?",
    RALLMGenerationOptions(max_tokens = 150, temperature = 0.7f),
)
println(result.text)
```

### Removed outright, on every version

These appear in older tutorials and do not exist in 0.20.12 or later: `chat()`, `loadLLMModel()`, `loadSTTModel()`, `loadTTSVoice()`, `transcribeWithOptions()`, `generateStreamWithMetrics()`, `configureVAD()`, `configureVoiceAgent()`, `startVoiceSession()` / `stopVoiceSession()` / `VoiceSessionEvent`, `availableModels()`, `isModelDownloaded()`, `getModelInfo()`, `getModelPath()`. (`VADConfiguration` survives only as the wire proto `ai.runanywhere.proto.v1.VADConfiguration`, and `VoiceAgentConfiguration` only as a typealias for the `VoiceAgentComposeConfig` proto; neither has a public configure verb.) There is also no `SDKEnvironment.STAGING`, no `InferenceFramework.LLAMA_CPP` (it is `INFERENCE_FRAMEWORK_LLAMA_CPP`), and no `com.runanywhere.sdk.core.types` package.
