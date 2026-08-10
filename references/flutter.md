# RunAnywhere Flutter SDK Reference

On-device LLM, VLM, STT, TTS, VAD, and voice-agent inference for Flutter on iOS and Android.

The canonical surface is the namespace API: `RunAnywhere.models`, `.llm`, `.vlm`, `.stt`, `.tts`, `.vad`, `.voice`, plus `.embeddings`, `.rerank`, `.rag`, `.lora`, `.images`, `.diarization`, `.segmentation`, `.cua`. `RunAnywhere` is an `abstract final class`: the class plus those namespaces is the whole public API. The flat verbs older docs taught (`RunAnywhere.chat`, `downloadModel('id')`, `loadModel('id')`, a `generateStream` yielding `String` tokens) are not on this API: some never existed, the rest were removed rather than deprecated. Those snippets do not compile.

## Requirements

| Requirement | Minimum |
|-------------|---------|
| Flutter | 3.44.0+ (validated on 3.44.6) |
| Dart | 3.12.0+ (`>=3.12.0 <4.0.0`) |
| iOS | 17.5+ |
| Android | API 24 (7.0), API 28+ recommended |
| Xcode | 26+ |
| RAM | 2 GB, 4 GB+ for larger models |

ARM64 devices are recommended. Metal on iOS and NEON on Android are significantly faster than the fallback paths.

## Install

Add the packages you need to `pubspec.yaml`, pinned exactly (not caret ranged: core and backends ship against same-version native binaries).

```yaml
dependencies:
  # 0.20.10 is what resolves from pub.dev today (pre-#605 API, see the note below).
  # 0.20.14 is the line this document describes and is not published yet.
  runanywhere: 0.20.10
  runanywhere_llamacpp: 0.20.10
  runanywhere_onnx: 0.20.10
```

```bash
flutter pub get
cd ios && pod install && cd ..   # iOS only
```

| Package | Purpose |
|---------|---------|
| `runanywhere` | Core SDK. Required. Model registry, all capability namespaces |
| `runanywhere_llamacpp` | LLM and VLM via llama.cpp (GGUF) |
| `runanywhere_onnx` | STT, TTS, VAD via ONNX Runtime and Sherpa-ONNX, plus embeddings |
| `runanywhere_mlx` | Apple MLX: LLM, VLM, embeddings, STT, TTS on physical iOS devices |
| `runanywhere_qhexrt` | Qualcomm Hexagon NPU (V75/V79/V81), Android arm64, optional |

Verified on pub.dev at 0.20.10: `runanywhere`, `runanywhere_llamacpp`, `runanywhere_onnx`, `runanywhere_mlx`. `runanywhere_qhexrt` is on pub.dev at 0.20.9, one release behind the others (verified live 2026-08-10).

> **Published version note.** The namespace API below requires **0.20.13 or newer** (`v0.20.13` is the first tag containing the #605 merge). The newest Flutter packages on pub.dev are **0.20.10** (verified live 2026-08-10), which predates PR #605 and has a different public surface: capability singletons (`RunAnywhere.llm.load`, `RunAnywhere.downloads.start`) plus proto-typed flat verbs. Pinning `0.20.14` in `pubspec.yaml` will not resolve today, and the SDK README's "Pin to 0.20.14" install block names coordinates that are not published. Two options until it ships: pin `0.20.10` and use the [Deprecated surface appendix](#deprecated-surface-works-on-published-02010), or build against the monorepo the way the example app does, with `path:` dependencies into `sdk/runanywhere-flutter/packages/*` (see `examples/flutter/RunAnywhereAI/pubspec.yaml`). The publishable packages declare `resolution: workspace`, so a source build runs through the Dart pub workspace at `sdk/runanywhere-flutter` (`melos bootstrap`, see `docs/DEVELOPMENT.md`).

## Platform setup

### iOS

`ios/Podfile`:

```ruby
platform :ios, '17.5'

target 'Runner' do
  use_frameworks! :linkage => :static

  flutter_install_all_ios_pods File.dirname(File.realpath(__FILE__))
end

post_install do |installer|
  installer.pods_project.targets.each do |target|
    flutter_additional_ios_build_settings(target)
    target.build_configurations.each do |config|
      config.build_settings['IPHONEOS_DEPLOYMENT_TARGET'] = '17.5'
      config.build_settings['GCC_PREPROCESSOR_DEFINITIONS'] ||= [
        '$(inherited)', 'PERMISSION_MICROPHONE=1',
      ]
    end
  end
end
```

Without `use_frameworks! :linkage => :static` the app fails at runtime with "symbol not found". Add `NSMicrophoneUsageDescription` to `ios/Runner/Info.plist`.

### Android

Add `<uses-permission android:name="android.permission.RECORD_AUDIO" />` to `android/app/src/main/AndroidManifest.xml`, and request the runtime permission before any STT, VAD, or voice-session call. The example app uses `permission_handler: ^12.0.3`.

## Initialize

```dart
import 'package:flutter/widgets.dart';
import 'package:runanywhere/runanywhere.dart';

Future<void> main() async {
  WidgetsFlutterBinding.ensureInitialized();

  // Keyless local mode: no API key, no control plane, local inference only.
  await RunAnywhere.initialize(
    environment: SDKEnvironment.SDK_ENVIRONMENT_DEVELOPMENT,
  );

  // Production: API key plus control-plane URL.
  // await RunAnywhere.initialize(
  //   apiKey: '<YOUR_API_KEY>',
  //   baseUrl: 'https://api.runanywhere.ai',
  //   environment: SDKEnvironment.SDK_ENVIRONMENT_PRODUCTION,
  // );

  runApp(const MyApp());
}
```

Signature: `static Future<void> initialize({String? apiKey, String? baseUrl, SDKEnvironment environment = SDKEnvironment.SDK_ENVIRONMENT_PRODUCTION})`.

`initialize` returns once local inference is usable. Auth, device registration, and catalog sync keep running in the background, so there is no second phase to await. A null `apiKey` runs keyless; a null `baseUrl` uses the baked control plane for the environment. It throws `SDKException` when the native core cannot start or the configuration is rejected.

`SDKEnvironment` is a generated proto enum with three values: `SDK_ENVIRONMENT_UNSPECIFIED` (0), `SDK_ENVIRONMENT_DEVELOPMENT` (1), `SDK_ENVIRONMENT_PRODUCTION` (3). Wire number 2 was staging and is reserved. There is no `debug:` parameter.

Other core members: `isReady` (`bool`), `version` (`String`), `deviceId` (`String`, throws before `initialize`), `events` (`Stream<SdkEvent>`), `capabilities()` (`SDKCapabilities`), `reset()` (unload models, close sessions, clear state), `setHfToken(String?)`.

## Backend registration

Register backends after `initialize` and before downloading or loading models. The registration shapes differ per package, and the differences are load-bearing.

```dart
import 'package:runanywhere_llamacpp/runanywhere_llamacpp.dart';
import 'package:runanywhere_mlx/runanywhere_mlx.dart';
import 'package:runanywhere_onnx/runanywhere_onnx.dart';
import 'package:runanywhere_qhexrt/runanywhere_qhexrt.dart';

LlamaCpp.register();                      // synchronous void, do NOT await
final mlxOk = await MLX.register();       // Future<bool>
await Onnx.register();                    // Future<void>, class is Onnx not ONNX
if (QHexRT.isAvailable) {
  final npuOk = await QHexRT.register();  // Future<bool>
}
```

| Class | Signature | Returns |
|-------|-----------|---------|
| `LlamaCpp` | `static void register({int priority = 100})` | nothing, `await` is a compile error |
| `Onnx` | `static Future<void> register({int priority = 100})` | awaitable |
| `MLX` | `static Future<bool> register({int priority = 100})` | false off iOS, in the Simulator, or when unlinked |
| `QHexRT` | `static Future<bool> register()` | false on unsupported parts, gate with `QHexRT.isAvailable` |

All four are idempotent, and all four log and return instead of throwing when their native library is missing or the device is unsupported. Check the boolean from `MLX.register()` and `QHexRT.register()` rather than assuming success. `Onnx.register()` registers the generic ONNX backend (embeddings) and then the Sherpa-ONNX plugin that owns STT, TTS, and Sherpa-backed VAD.

## Models

### Register

`RunAnywhere.models.register(ModelRegistration)` returns `Future<ModelInfo>`. Three shapes:

```dart
// One weight file.
await RunAnywhere.models.register(ModelRegistration.url(
  id: 'qwen3-0.6b-q4_k_m',
  name: 'Qwen3 0.6B Q4_K_M',
  url: '$unsloth/Qwen3-0.6B-Q4_K_M.gguf',
  framework: InferenceFramework.INFERENCE_FRAMEWORK_LLAMA_CPP,
  category: ModelCategory.MODEL_CATEGORY_LANGUAGE,   // the default
  memoryRequirementBytes: 500000000,
  supportsThinking: true,
));

// Archive that unpacks into a model directory (Sherpa STT/TTS bundles).
await RunAnywhere.models.register(ModelRegistration.archive(
  id: 'sherpa-onnx-whisper-tiny.en',
  name: 'Sherpa Whisper Tiny (ONNX)',
  url: '$releases/sherpa-onnx-whisper-tiny.en.tar.gz',
  structure: ArchiveStructure.ARCHIVE_STRUCTURE_NESTED_DIRECTORY,
  archiveType: ArchiveType.ARCHIVE_TYPE_TAR_GZ,
  framework: InferenceFramework.INFERENCE_FRAMEWORK_SHERPA,
  category: ModelCategory.MODEL_CATEGORY_SPEECH_RECOGNITION,
  memoryRequirementBytes: 75000000,
));

// Several files that must all be present (VLM weights plus mmproj).
await RunAnywhere.models.register(ModelRegistration.multiFile(
  id: 'lfm2-vl-450m-q8_0',
  name: 'LFM2-VL 450M',
  files: [
    for (final f in ['LFM2-VL-450M-Q8_0.gguf', 'mmproj-LFM2-VL-450M-Q8_0.gguf'])
      ModelFileDescriptor(url: '$repo/$f', filename: f, isOptional: false),
  ],
  framework: InferenceFramework.INFERENCE_FRAMEWORK_LLAMA_CPP,
  category: ModelCategory.MODEL_CATEGORY_MULTIMODAL,
  memoryRequirementBytes: 600000000,
));
```

URL prefixes above: `$unsloth` is `https://huggingface.co/unsloth/Qwen3-0.6B-GGUF/resolve/main`, `$releases` is `https://github.com/RunanywhereAI/sherpa-onnx/releases/download/runanywhere-models-v1`, `$repo` is `https://huggingface.co/runanywhere/LFM2-VL-450M-GGUF/resolve/main`.

Leave `ModelFileDescriptor.role` unset: `models.register` fills it from the commons filename classifier, so apps never mirror the SDK's naming conventions.

A Hugging Face repo folder is a `ModelRegistration.url` whose URL is the repo root with no `/resolve/...` path. That is how MLX models are registered, for example `url: 'https://huggingface.co/mlx-community/Qwen3-0.6B-4bit'` with `framework: InferenceFramework.INFERENCE_FRAMEWORK_MLX`.

Other constructor fields: `artifactType` (single file only), `contextLength` (multi-file only), `supportsLora`, `source` (default `ModelSource.MODEL_SOURCE_REMOTE`), `cuaProfile`. `id` is optional for `url`/`archive` (derived from the name) and required for `multiFile`.

### Download

`RunAnywhere.models.download(String id)` returns `Stream<DownloadEvent>`. The grammar is `DownloadStarted`, then deltas, then exactly one terminal event. A failed or cancelled transfer never produces a `DownloadCompleted`.

```dart
await for (final event in RunAnywhere.models.download('qwen3-0.6b-q4_k_m')) {
  switch (event) {
    case DownloadProgressEvent(:final bytesDone, :final bytesTotal):
      setState(() => progress = bytesTotal > 0 ? bytesDone / bytesTotal : 0.0);
    case DownloadCompleted(:final model):
      debugPrint('ready at ${model.localPath}');
    case DownloadFailed(:final error):
      throw error;
    case DownloadCancelled():
      throw SDKException.cancelled('Download cancelled');
    case DownloadStarted():
    case DownloadVerifying():
    case DownloadExtracting():
      break;
  }
}
```

Every event carries `operationId` and a monotonic `sequence`. Extra fields: `DownloadProgressEvent(bytesDone, bytesTotal, file)`, `DownloadExtracting(percent)`, `DownloadCompleted(model)` (a `ModelInfo` with its resolved `localPath`), `DownloadFailed(error)` (an `SDKException`). `DownloadStarted`, `DownloadVerifying`, and `DownloadCancelled` carry nothing else.

`DownloadProgressEvent.percent` is `@Deprecated`. Compute `bytesDone / bytesTotal` and guard the zero case: `bytesTotal` is 0 when the server sent no length.

### Load and unload

```dart
final loaded = await RunAnywhere.models.load('qwen3-0.6b-q4_k_m');
print('${loaded.id} on ${loaded.actualBackend}');

await RunAnywhere.models.unload('qwen3-0.6b-q4_k_m');   // one model by id
await RunAnywhere.models.unloadAll(ModelCategory.MODEL_CATEGORY_LANGUAGE);
await RunAnywhere.models.unloadAll();                    // every category
```

One entry point for every modality: `load` routes the id to the right component by the model's own `category`. There is no `loadSTTModel` / `loadTTSVoice` / `isModelLoaded`.

`load(String id, {LoadOptions? options})` returns `LoadedModel` (`id`, `category`, `requestedBackend`, `actualBackend`, `actualDevice`, `runtimeVersion`, `abiVersion`, `fallbackReason`, `close()`). `LoadedModel.close()` and `models.unload(id)` release the same residency.

`LoadOptions({backendPreferences, accelerator, contextLength, threads, forceReload, framework, useGpu})`. Only the first `BackendPreference` reaches commons today; the other placement knobs are not carried by the native load ABI yet. `framework` and `useGpu` are deprecated aliases for `backendPreferences` and `accelerator`.

Loading is skippable: `llm.generate`, `stt.transcribe`, and friends auto-load (and download) the right model when nothing is resident. Call `load` explicitly when you want to pay that cost up front.

### Inspect

```dart
final all = await RunAnywhere.models.list();               // List<ModelInfo>
final llms = await RunAnywhere.models.list(
    const ModelFilter(category: ModelCategory.MODEL_CATEGORY_LANGUAGE));
final info = await RunAnywhere.models.get('qwen3-0.6b-q4_k_m');  // ModelInfo?

final state = await RunAnywhere.models.state();
final residentLlm = state.loaded[ModelCategory.MODEL_CATEGORY_LANGUAGE];
print('${state.storageUsedBytes} used, ${state.storageFreeBytes} free');

await RunAnywhere.models.delete('qwen3-0.6b-q4_k_m');      // files off disk
await RunAnywhere.models.unregister('qwen3-0.6b-q4_k_m');  // registry row
```

`ModelFilter({category, framework, downloadedOnly, searchQuery})`. `unregister` throws while the model is still loaded or still has local artifacts, so `unload` then `delete` first. `models.state()` is also the only memory and storage source: there is no `getModelSize` or `getAvailableMemory`.

## Text generation

```dart
final result = await RunAnywhere.llm.generate(
  'Explain on-device inference in two sentences.',
  options: LlmOptions(maxOutputTokens: 200, temperature: 0.7),
);
print(result.text);
print('${result.tokensPerSecond} tok/s, TTFT ${result.timeToFirstTokenMs} ms');
```

`GenerationResult` carries `text`, `thinkingText`, `toolCalls`, `toolResults`, `finishReason`, `inputTokens`, `outputTokens`, `timeToFirstTokenMs`, `tokensPerSecond`, `requestId`, `model`. There is no `latencyMs`.

Conversations use `generateChat`, where the last message is the live turn and a leading system message becomes the system prompt:

```dart
final reply = await RunAnywhere.llm.generateChat([
  const ChatMessage.system('You are terse.'),
  const ChatMessage.user('What is a GGUF file?'),
]);
```

### Streaming

`llm.generateStream(prompt, {options})` and `llm.generateChatStream(messages, {options})` return `Stream<GenerationEvent>`, a sealed hierarchy. Metrics arrive on the terminal `GenerationCompleted.result`.

```dart
final answer = StringBuffer(), thoughts = StringBuffer();
GenerationResult? metrics;

await for (final event in RunAnywhere.llm.generateStream('Tell me a story')) {
  switch (event) {
    case GenerationTextDelta(:final text):      setState(() => answer.write(text));
    case GenerationReasoningDelta(:final text): thoughts.write(text);
    case GenerationCompleted(:final result):    metrics = result;
    case GenerationFailed(:final error):        throw error;
    case GenerationStarted():
    case GenerationToolCallAdded():
    case GenerationUsage():
    case GenerationCancelled():
      break;
    // ignore: deprecated_member_use
    case GenerationToken():
    // ignore: deprecated_member_use
    case GenerationToolCall():
      break; // deprecated v3 shapes, never emitted, needed for exhaustiveness
  }
}
print('${metrics?.tokensPerSecond} tok/s');
```

| Event | Payload |
|-------|---------|
| `GenerationStarted` | `requestId` |
| `GenerationTextDelta` | `text`, `requestId` |
| `GenerationReasoningDelta` | `text`, `requestId` (only when reasoning output is enabled) |
| `GenerationToolCallAdded` | `call` (`ToolCall`), `requestId` |
| `GenerationUsage` | `inputTokens`, `outputTokens`, `requestId` |
| `GenerationCompleted` | `result` (`GenerationResult`), terminal |
| `GenerationFailed` | `error` (`SDKException`), `partial`, terminal |
| `GenerationCancelled` | `partial`, terminal |

`GenerationToken` and `GenerationToolCall` are `@Deprecated` v3 shapes that `generateStream` no longer emits; the switch still needs them to stay exhaustive. Cancel with `RunAnywhere.llm.cancel()`, or break out of the `await for`, which cancels the underlying generation on stream teardown.

### LlmOptions

```dart
LlmOptions({
  String? model, int? maxOutputTokens, double? temperature, double? topP,
  int? topK, double? minP, double? frequencyPenalty, double? presencePenalty,
  double? repetitionPenalty, int? seed,
  List<String> stopSequences = const <String>[], String? systemPrompt,
  ReasoningOptions? reasoning, StructuredOutput? structuredOutput,
  List<ToolDefinition> tools = const <ToolDefinition>[],
  ToolChoice toolChoice = ToolChoice.auto, int? maxToolCalls,
  bool autoExecute = true,
})
```

Names that changed and now fail to compile: `maxTokens` is `maxOutputTokens`, `repeatPenalty` is `repetitionPenalty`. `LLMGenerationOptions` is the generated proto and is not accepted by `llm.generate`. Unset numeric knobs resolve from the generated proto defaults rather than hardcoded literals; `maxToolCalls` defaults to 5. `model` names a slug to auto-load, downloading it if absent.

`ReasoningOptions({mode = ReasoningMode.REASONING_MODE_ON, includeInOutput = false, pattern})` controls the thinking phase. Set `includeInOutput: true` to receive `GenerationReasoningDelta` events.

## Structured output

```dart
const schema = '{"type":"object","properties":{"city":{"type":"string"}},'
    '"required":["city"]}';

final out = await RunAnywhere.llm.generateStructured(
  'Which city hosted the 2016 Summer Olympics?',
  schema,
  mode: StructuredOutputMode.repair,
);
print(utf8.decode(out.value));   // canonical JSON bytes
print('${out.valid} ${out.raw} ${out.metrics.tokensPerSecond}');
```

`generateStructured(String prompt, String schema, {StructuredOutputMode mode = StructuredOutputMode.validationOnly, LlmOptions? options})`. The schema is raw JSON Schema text. `StructuredOutputMode.validationOnly` generates then validates; `.repair` retries once with a repair instruction; `.constrained` throws `SDKException.featureNotAvailable` because engine-level constrained decoding is not wired in yet.

## Tool calling

```dart
final weather = ToolDefinition(
  name: 'get_weather',
  description: 'Gets the current weather for a location',
  parameters: jsonEncode({
    'type': 'object',
    'properties': {'location': {'type': 'string', 'description': 'City name'}},
    'required': ['location'],
  }),
);

RunAnywhere.llm.tools.register(weather, (args) async {
  return {'temp_c': await lookup(args['location'] as String)};
});

final result = await RunAnywhere.llm.generate('Weather in Tokyo?');
debugPrint('${result.toolCalls} -> ${result.toolResults}');
```

`ToolDefinition.parameters` is a single JSON Schema string, not a structured field. `ToolsApi` has `register(ToolDefinition tool, ToolRunner executor)`, `unregister(String name)`, and `list()`. `ToolRunner` is `Future<Map<String, dynamic>> Function(Map<String, dynamic> args)`.

Registered tools apply to every generation unless `LlmOptions.tools` overrides them. `toolChoice` is `ToolChoice.auto` / `.none` / `.required` / `.forced(name)`. With `autoExecute: false` the parsed call comes back on `GenerationResult.toolCalls` instead of being run. When tools are in play the streaming path delivers the turn as one `GenerationTextDelta` because the tool loop has no incremental native stream.

## VLM

```dart
final events = RunAnywhere.vlm.generateStream(
  ImageInput.file(path),
  'Describe this image in detail.',
  options: LlmOptions(maxOutputTokens: 300),
);

await for (final event in events) {
  if (event case GenerationFailed(:final error)) throw error;
  if (event is GenerationTextDelta) buffer.write(event.text);
}
```

`vlm.generate(ImageInput image, String prompt, {LlmOptions? options})` returns `GenerationResult`; `vlm.generateStream(...)` returns the same `Stream<GenerationEvent>` as `llm`. `vlm.cancel()` aborts an in-flight generation.

`ImageInput.file(path)`, `ImageInput.bytes(data, {mediaType = 'image/png'})`, `ImageInput.rawRgb(data, width, height)`. Pass the true MIME type for JPEG or WebP bytes. VLM resolves against a `MODEL_CATEGORY_MULTIMODAL` model, falling back to `MODEL_CATEGORY_VISION`, so register VLM weights plus their mmproj file as a multi-file multimodal model.

## STT

```dart
final t = await RunAnywhere.stt.transcribe(
  AudioInput.pcm16(pcmBytes),                 // or AudioInput.wav(bytes)
  options: SttOptions(language: 'en', wordTimestamps: true),
);
print('${t.text} (${t.confidence}, ${t.durationMs} ms, lang ${t.language})');
for (final w in t.words) print('${w.text} ${w.startMs}-${w.endMs} ${w.speakerId}');
```

`AudioInput.pcm16(Uint8List bytes, {int sampleRate = 16000, int channels = 1})`, `AudioInput.float32(Float32List samples, {...})`, `AudioInput.wav(Uint8List bytes)`, and `await AudioInput.file(path)` for any container the backend decodes.

`SttOptions({language, punctuation, wordTimestamps, diarization = false, maxSpeakers, translateToEnglish = false})`. `translateToEnglish` has no wire field today and is inert. `stt.state()` returns `SttState(isReady, modelId, supportsStreaming, languages)`.

### Live transcription

```dart
final capture = AudioCaptureManager();               // exported by the SDK
final chunks = await capture.startRecording(sampleRate: 16000, numChannels: 1);
if (chunks == null) return;                          // permission denied

final stream = await RunAnywhere.stt.openStream(
  const AudioFormatSpec(encoding: AudioEncoding.pcm16, sampleRate: 16000),
);

final chunkSub = chunks.listen(
  (bytes) => stream.pushFrame(
      AudioFrame(samples: bytes, sampleCount: bytes.length)),
  onDone: stream.finish,
);

final eventSub = stream.events.listen((event) {
  switch (event) {
    case TranscriptionPartial(:final text):        setState(() => partial = text);
    case TranscriptionFinal(:final transcription): commit(transcription.text);
    case TranscriptionFailed(:final error):        report(error);
    case TranscriptionStarted():
    case TranscriptionCompleted():
    case TranscriptionCancelled():
      break;
  }
});

// Teardown: await chunkSub.cancel(), eventSub.cancel(), then stream.close().
```

`stt.openStream(AudioFormatSpec format, {SttOptions? options})` is a `Future<SttStream>`. The format is fixed at open time and every pushed frame must match it; a container encoding throws `SDKException.invalidInput` because live streams take raw PCM only. `SttStream` exposes `events`, `pushFrame(AudioFrame)`, `flush()`, `finish()`, and `close()`. `finish()` settles the final transcript; `close()` is idempotent.

`AudioCaptureManager` is SDK-owned mic capture (exported from `package:runanywhere/runanywhere.dart`): `requestPermission()`, `startRecording({sampleRate, numChannels})` for a `Stream<Uint8List>` of PCM16 chunks, `startRecordingToBuffer()` / `stopRecording()` for one-shot WAV, and `audioLevelStream` for UI meters.

`stt.transcribeStream(Stream<AudioInput>)` is `@Deprecated` and forwards into `openStream`.

## TTS

```dart
final audio = await RunAnywhere.tts.synthesize(
  'Hello from RunAnywhere.',
  options: TtsOptions(speed: 1.0, pitch: 1.0),
);
print('${audio.sampleRate} Hz, ${audio.durationMs} ms, ${audio.data.length} bytes');
```

`TtsOptions({voice, language, speed, pitch, format, sampleRate})`. The knob is `speed`, not `rate`. `Audio` carries `data`, `sampleRate`, `format` (`AudioFormat`), `durationMs`.

### Playback

The SDK owns playback, so no external audio player is needed:

```dart
final handle = RunAnywhere.tts.speak('Hello there');
await handle.waitForPlayout();
if (handle.error != null) throw handle.error!;

// Barge in.
await handle.interrupt();
```

`tts.speak(String text, {TtsOptions? options})` returns a `SpeechHandle` synchronously and never throws: synthesis and playback failures land on `handle.error`. `SpeechHandle` exposes `id`, `interrupted`, `error`, `interrupt()`, and `waitForPlayout()`. `tts.stop()` still exists and is what `interrupt()` calls internally, but the handle is the documented path.

Other members: `tts.synthesizeStream(text, {options})` yields `AudioChunk(data, index, isFinal)`, `tts.voices()` returns `List<Voice>(id, name, language)` from the loaded model, and `tts.playbackState` / `tts.playbackProgress` are `Stream<bool>` / `Stream<double>` for UI.

## VAD

```dart
final r = await RunAnywhere.vad.detect(AudioInput.pcm16(frame));
if (r.isSpeech) startTurn();

final stream = RunAnywhere.vad.openStream(
  const AudioFormatSpec(encoding: AudioEncoding.pcm16, sampleRate: 16000),
);
stream.events.listen((event) {
  switch (event) {
    case VadSpeechStarted(:final timestampMs):
      onSpeechStart(timestampMs);
    case VadSpeechEnded(:final timestampMs):
      onSpeechEnd(timestampMs);
    case VadActivity(:final probability):
      meter(probability);
    case VadFailed(:final error):
      report(error);
    case VadCompleted():
      break;
  }
});
chunks.listen((bytes) => stream.pushFrame(
  AudioFrame(samples: bytes, sampleCount: bytes.length),
));
```

`vad.openStream(AudioFormatSpec format, {VadOptions? options})` returns a `VadStream` synchronously, unlike `stt.openStream`. `VadOptions({activationThreshold, minSpeechMs, minSilenceMs, prefixPaddingMs})`. `vad.detectStream(Stream<AudioInput>)` is `@Deprecated` and forwards into `openStream`. `VadResult` carries `isSpeech`, `probability`, `segments`.

## Voice session

```dart
final session = await RunAnywhere.voice.createSession(
  stt: ModelRef('sherpa-onnx-whisper-tiny.en'),
  llm: ModelRef('qwen3-0.6b-q4_k_m'),
  tts: ModelRef('vits-piper-en_US-lessac-medium'),
);

final sub = session.events.listen((event) {
  switch (event) {
    case VoiceUserTranscribed(:final text, :final isFinal): show(text, isFinal);
    case VoiceAgentResponse(:final text):                   showReply(text);
    // AgentState.listening | thinking | speaking
    case VoiceAgentStateChanged(:final state):              setAgentState(state);
    case VoiceError(:final message, :final recoverable):    report(message, recoverable);
    case VoiceSpeechStarted():
    case VoiceSpeechEnded():
      break;
  }
});

await session.start();          // opens the microphone, begins the turn loop
final handle = session.say('Hi, how can I help?');  // SpeechHandle
await session.interrupt();      // stop the agent mid-utterance
await sub.cancel();
await session.close();          // mic, pipeline, and event stream
```

Full signature: `createSession({required ModelRef stt, required ModelRef llm, required ModelRef tts, VadOptions? vad, TurnHandlingOptions? turnHandling, LlmOptions? generation, bool downloadIfNeeded = true})`.

`createSession` loads all three models (downloading if needed) and auto-loads the default VAD (`silero-vad`); if that VAD is unavailable, commons falls back to energy-based endpointing and the session still runs. Subscribing to `events` does not open the mic; only `start()` does.

`TurnHandlingOptions({endpointing = const Endpointing(), interruption = const Interruption()})`, with `Endpointing({minDelayMs = 500, maxDelayMs = 3000})` and `Interruption({enabled = true, minDurationMs = 500})`. Only `endpointing.minDelayMs` reaches the wire today, as `TurnDetection.silenceDurationMs`.

`ModelRef(String id, {String? voice})`: `voice` picks a voice inside a multi-voice TTS model and is never a model id.

## Other capabilities

### Embeddings and rerank

```dart
final vectors = await RunAnywhere.embeddings.embed(['hello', 'world']);
print(vectors.first.vector.length);

final ranked = await RunAnywhere.rerank.rerank('cats', docs, topN: 3);
```

`embed(List<String> texts, {String? model, EmbedOptions? options})` returns `List<Embedding>(index, vector)` in input order. `EmbedOptions({normalize, pooling})`. Rerank returns `List<RankedResult>(index, relevanceScore)`, best first.

### RAG

```dart
final session = await RunAnywhere.rag.open(
  embeddingModel: ModelRef('all-minilm-l6-v2'),
  llmModel: ModelRef('qwen3-0.6b-q4_k_m'),
);
await session.ingest(RagDocument(text));

final answer = await session.query('What does the contract say about renewal?');
for (final s in answer.sources) print('${s.score} ${s.text}');
await session.close();
```

`RagSession`: `ingest`, `ingestAll`, `search(query, {topK})`, `query(question, {RagQueryOptions? options})`, `queryStream(...)` yielding `RagRetrieved` / `RagToken` / `RagCompleted`, `stats()`, `clear()`, `close()`. The native pipeline is process-wide, so `rag.open` throws if a session is already open. Close before opening another. `RagConfig.persistPath` is inert: RAG is in-memory only.

### LoRA

```dart
await RunAnywhere.lora.apply('chat-style', scale: 0.8);
final state = await RunAnywhere.lora.list();
for (final a in state.applied) print('${a.id} @ ${a.scale}');
await RunAnywhere.lora.remove('chat-style');
await RunAnywhere.lora.removeAll();
```

Plus `lora.catalog({String? modelId})`, `lora.register(LoraAdapterCatalogEntry, ModelInfo)`, and `lora.download(entry, artifact, {onProgress})`. Adapters stack on the currently applied set.

### Image generation, diarization, segmentation

`images.generate(prompt, {ImageOptions? options})` and `images.generateStream(...)` (diffusion), `diarization.diarize(AudioInput, {DiarizationOptions? options})`, `segmentation.segment(ImageInput, {SegmentationOptions? options})` where the image must be `ImageInput.rawRgb`. Each depends on an optional commons symbol; check `capabilities()` before calling.

### Capabilities probe

```dart
final caps = RunAnywhere.capabilities();
if (caps.modalities.contains('diarization')) { /* ... */ }
for (final gap in caps.unavailable) debugPrint('${gap.name}: ${gap.reason}');
```

`SDKCapabilities(modalities, backends, audioFormats, streaming, tools, rag, unavailable)`. `agents`, `wakeword`, and `realtime` are always reported unavailable: they are not part of the public API on any SDK. `diarization`, `segmentation`, `images`, and `rerank` are dropped from `modalities` when this build's commons binary lacks their ABI symbol.

### Hugging Face token

```dart
RunAnywhere.setHfToken(token);   // '' clears it; null falls back to HF_TOKEN
```

The token lives in the native layer and is attached only to `huggingface.co` / `hf.co` HTTPS requests. Re-apply it after every app launch, before registering or downloading gated repos.

### SDK events

```dart
RunAnywhere.events.listen((event) {
  switch (event) {
    case SdkReady():                                   debugPrint('ready');
    case SdkModelLoaded(:final id, :final category):   debugPrint('$id $category');
    case SdkModelUnloaded(:final id):                  debugPrint('$id unloaded');
    case SdkError(:final message, :final recoverable): report(message, recoverable);
  }
});
```

## Isolates and threading

Call `RunAnywhere.initialize()` and every namespace method from the root isolate, after `WidgetsFlutterBinding.ensureInitialized()`. The initialization flag is a Dart static in the calling isolate and the native symbol table is looked up per isolate, so an `Isolate.spawn`ed worker does not inherit an initialized SDK.

Do not wrap generation in your own isolate. The SDK already places the blocking work correctly:

- `llm.generate` runs `rac_llm_generate_proto` inside a short-lived `Isolate.run` worker, so the UI isolate stays responsive.
- `llm.generateStream` runs the blocking stream call in a worker isolate and posts owned `Uint8List` proto messages back to the main isolate through a native port. Cancellation works mid-generation because of that placement.
- `models.load` deliberately runs on the main isolate: an earlier `Isolate.run` wrap broke model loading universally.

For UI responsiveness, prefer `generateStream` over a long `generate` call and render deltas as they arrive.

## Error handling

Every throw is `SDKException`, a wrapper around the generated `SDKError` proto. The exception classes older docs referenced (`ModelNotFoundException`, `InsufficientMemoryException`, `InvalidModelException`) do not exist and will not compile.

```dart
try {
  await RunAnywhere.models.load(modelId);
} on SDKException catch (e) {
  debugPrint('${e.code.name} [${e.category.name}]: ${e.message}');
  if (e.fieldPath != null) debugPrint('field: ${e.fieldPath}');
} catch (e) {
  debugPrint('unexpected: $e');
}
```

`SDKException` members: `error` (the proto), `code` (`ErrorCode`), `category` (`ErrorCategory`), `message`, `fieldPath`, `underlyingError`. To compare against enum constants such as `ErrorCode.ERROR_CODE_MODEL_NOT_FOUND`, add `import 'package:runanywhere/runanywhere_protos.dart';`: the main barrel re-exports only a subset of the generated types, and the error enums are not in it. `code.name` works without that import.

Common factories, useful both for matching and for throwing from app code: `SDKException.notInitialized()`, `.modelNotFound(id)`, `.modelNotDownloaded(msg)`, `.modelLoadFailed(id, error)`, `.downloadFailed(url, error)`, `.generationFailed(reason)`, `.componentNotReady(component)`, `.insufficientStorage(...)`, `.networkUnavailable()`, `.invalidInput(reason)`, `.invalidState(reason)`, `.featureNotAvailable(feature)`, `.cancelled(msg)`.

In-flight failures on a stream do not throw: `llm`/`vlm` emit `GenerationFailed(error)`, STT emits `TranscriptionFailed(error)`, VAD emits `VadFailed(error)`, and `models.download` emits `DownloadFailed(error)`. Preflight failures (no loadable model, for example) are thrown into the consumer instead, so wrap `await for` in a try block as well as switching on the terminal event.

## Deprecated surface (works on published 0.20.10)

Signatures transcribed from the last pre-#605 commit in the repository (the 0.20.12 line, commit `a9b542f^`). pub.dev's 0.20.10 is two patch releases earlier, so verify against the resolved package source if a call does not compile. Everything here is superseded on 0.20.13+.

Setup is nearly identical: `WidgetsFlutterBinding.ensureInitialized()`, then `await RunAnywhere.initialize(...)`, then backends. `LlamaCpp.register()` is already synchronous void and the ONNX class is already `Onnx` on this line, so `await LlamaCpp.register()` is a compile error on both versions. The pre-#605 `initialize` takes `baseURL` (capital URL) and defaults `environment` to `SDK_ENVIRONMENT_DEVELOPMENT`.

| Pre-#605 (published) | Signature | Replacement (0.20.13+) |
|----------------------|-----------|------------------------|
| `RunAnywhere.initialize(apiKey:, baseURL:, environment:)` | `Future<void>`, env defaults to DEVELOPMENT | `initialize(apiKey:, baseUrl:, environment:)`, defaults to PRODUCTION |
| `RunAnywhere.isInitialized` / `isActive` / `areServicesReady` | `bool` | `RunAnywhere.isReady` |
| `RunAnywhere.completeServicesInitialization()` | `Future<void>` | not needed, `initialize` owns both phases |
| `RunAnywhereStorage.registerModel(id:, name:, url:, framework:, modality:, artifactType:, memoryRequirement:, supportsThinking:, supportsLora:)` | `Future<ModelInfo>` | `models.register(ModelRegistration.url(...))` |
| `RunAnywhereStorage.registerArchiveModel(...)` / `registerMultiFileModel(...)` | `Future<ModelInfo>` | `ModelRegistration.archive(...)` / `.multiFile(...)` |
| `RunAnywhere.models.available()` | `Future<List<ModelInfo>>` | `models.list([filter])` |
| `RunAnywhere.downloads.start(modelId)` | `Stream<DownloadProgress>` with `bytesDownloaded`, `totalBytes`, `stageProgress`, `state` | `models.download(id)` yielding typed `DownloadEvent` |
| `RunAnywhere.llm.load(id)` | `Future<void>` | `models.load(id)` |
| `RunAnywhere.stt.load(id)` | `Future<void>` | `models.load(id)` |
| `RunAnywhere.tts.loadVoice(id)` | `Future<void>` | `models.load(id)` |
| `RunAnywhere.vad.loadModel(id)` | `Future<void>` | `models.load(id)` |
| `RunAnywhere.llm.currentModel()` / `stt.currentModelId` / `tts.currentVoiceId` / `vad.currentModelId` | `Future<ModelInfo?>` / `String?` | `models.state().loaded[category]` |
| `RunAnywhere.loadModel(ModelLoadRequest)` / `unloadModel(ModelUnloadRequest)` | proto-typed `Future<ModelLoadResult>` / `Future<ModelUnloadResult>` | `models.load(id)` / `models.unload(id)` |
| `RunAnywhere.llm.chat(prompt)` | `Future<String>` | `llm.generate(prompt).text` |
| `RunAnywhere.generate(prompt, [LLMGenerationOptions])` | `Future<LLMGenerationResult>` (proto) | `llm.generate(prompt, options: LlmOptions(...))` |
| `RunAnywhere.generateStream(prompt, [LLMGenerationOptions])` | `Stream<LLMStreamEvent>` (proto, `eventKind` discriminator) | `llm.generateStream(...)` yielding `GenerationEvent` |
| `RunAnywhere.cancelGeneration()` | `void` | `llm.cancel()` |
| `RunAnywhere.transcribe(Uint8List audio, [STTOptions])` | `Future<STTOutput>` (proto) | `stt.transcribe(AudioInput, options: SttOptions(...))` |
| `RunAnywhere.transcribeStream(Stream<Uint8List>, {STTOptions? options})` | `Stream<STTPartialResult>` | `stt.openStream(AudioFormatSpec)` plus `pushFrame` |
| `RunAnywhere.synthesize(text, [TTSOptions])` | `Future<TTSOutput>` (proto) | `tts.synthesize(text, options: TtsOptions(...))` |
| `RunAnywhere.speak(text, [TTSOptions])` | `Future<TTSSpeakResult>` | `tts.speak(text)` returning `SpeechHandle` |
| `RunAnywhere.stopSynthesis()` / `tts.stopSpeaking()` | `Future<void>` | `handle.interrupt()` |
| `RunAnywhere.vad.detectVoiceActivity(...)` / `streamVAD(Stream<Uint8List>)` | `Future<VADResult>` / `Stream<VADResult>` | `vad.detect(AudioInput)` / `vad.openStream(format)` |
| `RunAnywhere.voice.initializeVoiceAgent(...)` / `processVoiceTurn(...)` / `eventStream()` / `cleanup()` | proto-typed voice-agent calls | `voice.createSession(...)` and the `VoiceSession` lifecycle |
| `RunAnywhere.downloadModel(modelId, {onProgress})` | `Future<DownloadProgress>`, drains the progress stream and returns the terminal event | `models.download(id)` yielding typed `DownloadEvent` |
| `RunAnywhere.deleteModel(id)` | `Future<StorageDeleteResult>` | `models.delete(id)` |

Also note on the published line: `LLMGenerationOptions` is the option type and its fields are `maxTokens` / `disableThinking`, not `maxOutputTokens` / `reasoning`. The typed public option classes (`LlmOptions`, `SttOptions`, `TtsOptions`, `VadOptions`), the typed event hierarchies (`GenerationEvent`, `TranscriptionEvent`, `VadEvent`, `VoiceEvent`, `DownloadEvent`), `ModelRegistration`, `LoadedModel`, `SpeechHandle`, `SttStream` / `VadStream`, `AudioInput` / `ImageInput`, and `RunAnywhere.capabilities()` do not exist there.

Names that exist on no released version and simply do not compile: `RunAnywhere.chat`, `RunAnywhere.loadModel(String)`, `isModelLoaded`, `loadSTTModel`, `loadTTSVoice`, `transcribeWithOptions`, `generateStreamWithMetrics`, `configureVoiceAgent`, `startVoiceSession`, `stopVoiceSession`, `getModelSize`, `getAvailableMemory`, `SDKEnvironment.development`, `ModelNotFoundException`, `InsufficientMemoryException`, `InvalidModelException`.

## Resources

- Docs: [docs.runanywhere.ai/flutter/introduction](https://docs.runanywhere.ai/flutter/introduction)
- Source: [sdk/runanywhere-flutter/](https://github.com/RunanywhereAI/runanywhere-sdks/tree/main/sdk/runanywhere-flutter) (Dart pub workspace; the publishable core is `packages/runanywhere`)
- Example app: [examples/flutter/RunAnywhereAI/](https://github.com/RunanywhereAI/runanywhere-sdks/tree/main/examples/flutter/RunAnywhereAI)
- Releases: [github.com/RunanywhereAI/runanywhere-sdks/releases](https://github.com/RunanywhereAI/runanywhere-sdks/releases)
- Issues: [github.com/RunanywhereAI/runanywhere-sdks/issues](https://github.com/RunanywhereAI/runanywhere-sdks/issues)
- Discord: [discord.gg/N359FBbDVd](https://discord.gg/N359FBbDVd)
