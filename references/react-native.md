# RunAnywhere React Native SDK Reference

On-device LLM, VLM, STT, TTS, VAD, and voice-agent inference for React Native, over the native `runanywhere-commons` core. TypeScript marshals options and results; lifecycle, model registry, downloads, storage, and inference orchestration all run in native code.

## Install

```bash
npm install @runanywhere/core@0.20.10 @runanywhere/llamacpp@0.20.10
# add the backends you need
npm install @runanywhere/onnx@0.20.10 @runanywhere/mlx@0.20.10
```

| Package | Purpose | Latest on npm |
|---------|---------|---------------|
| `@runanywhere/core` | Core SDK, required | 0.20.10 |
| `@runanywhere/llamacpp` | LLM and VLM (GGUF via llama.cpp) | 0.20.10 |
| `@runanywhere/onnx` | STT, TTS, VAD, embeddings (Whisper, Piper, Silero) | 0.20.10 |
| `@runanywhere/mlx` | Apple MLX on physical iOS devices | 0.20.10 |
| `@runanywhere/qhexrt` | Optional Qualcomm Hexagon NPU (Snapdragon Android) | 0.20.9 |

Minimal install is `core` + `llamacpp`. Always pin: unpinned installs will jump API generations mid-project.

**iOS:** run `cd ios && pod install && cd ..` after installing.
**Android:** no extra setup. Native libraries are bundled and fetched during the Gradle build.

> **Published version note.** Everything below the Install section documents the namespace API (`RunAnywhere.llm`, `RunAnywhere.models`, `RunAnywhere.stt`, and so on) introduced by PR #605. That API first ships in the **0.20.13** release line. The latest packages actually on npm are **0.20.10** (`@runanywhere/qhexrt` is 0.20.9), which are **pre-#605**: they expose the flat verbs (`RunAnywhere.generate`, `RunAnywhere.downloadModel`, `RunAnywhere.transcribe`, ...) and have **no namespace objects at all**. There are no compatibility shims in either direction, so a snippet written against one surface throws `TypeError` on the other. If you install today's npm packages, write against the [Deprecated surface appendix](#deprecated-surface-works-on-published-02010) instead, and migrate when `@runanywhere/core@0.20.13` or newer is published.

## Requirements

| Component | Minimum | Recommended |
|-----------|---------|-------------|
| React Native | 0.83.1+ | 0.85.3 |
| Node.js | 22.12+ | 24 LTS |
| iOS | 17.5+ | 17.5+ |
| Xcode | 26+ | 26+ |
| Android | API 24 (7.0+) | API 28+ |
| RAM | 3 GB | 6 GB+ for larger models |

The SDK is built on Nitro Modules, so the new architecture is required. The example app pins `react-native@0.85.3` with `react-native-nitro-modules@^0.33.9`.

## Initialize

`initialize` is a single call. It returns as soon as local inference is usable; auth, device registration, catalog sync, and telemetry continue in the background and retry on their own.

```typescript
import { RunAnywhere, SDKEnvironment } from '@runanywhere/core';

// Keyless development: fully local, no control plane, verbose logging.
await RunAnywhere.initialize({
  apiKey: '',
  baseUrl: '',
  environment: SDKEnvironment.SDK_ENVIRONMENT_DEVELOPMENT,
});

// Production: authenticated control plane and telemetry.
await RunAnywhere.initialize({
  apiKey: '<YOUR_API_KEY>',
  baseUrl: 'https://api.runanywhere.ai',
  environment: SDKEnvironment.SDK_ENVIRONMENT_PRODUCTION,
});
```

`InitializeOptions` is exactly `{ apiKey?: string; baseUrl?: string; environment?: SDKEnvironment }`. There is no `debug` flag, and the field is `baseUrl` (lowercase `rl`). Production rejects an empty `apiKey` and requires an absolute HTTPS `baseUrl`; development accepts HTTP.

`SDKEnvironment` is proto-generated with only three members: `SDK_ENVIRONMENT_UNSPECIFIED = 0`, `SDK_ENVIRONMENT_DEVELOPMENT = 1`, `SDK_ENVIRONMENT_PRODUCTION = 3`. There is no staging member (wire number 2 is reserved).

| Member | Meaning |
|--------|---------|
| `RunAnywhere.isReady` | `boolean`, local inference usable |
| `RunAnywhere.version` | `string` |
| `RunAnywhere.deviceId` | `Promise<string>`, native persistent device identity |
| `RunAnywhere.events` | `AsyncIterable<SdkEvent>` lifecycle/model/error breadcrumbs |
| `RunAnywhere.capabilities()` | `SDKCapabilities` for this build |
| `RunAnywhere.reset()` | `Promise<void>`, unload models, close sessions, clear state |

## Backend registration

Backend packages only register inference backends. They do not own downloads, registry state, storage, or lifecycle. Register them **before** registering or loading models.

```typescript
import { LlamaCPP } from '@runanywhere/llamacpp';
import { ONNX } from '@runanywhere/onnx';
import { MLX } from '@runanywhere/mlx';
import { QHexRT } from '@runanywhere/qhexrt';

const llamaOk = await LlamaCPP.register();  // Promise<boolean>
const onnxOk = await ONNX.register();       // STT + TTS + VAD in one call
const mlxOk = await MLX.register();         // register(priority?: number)
const npuOk = await QHexRT.register();      // false on non-Snapdragon devices
```

Every backend exposes `register()`, `unregister()`, and `isRegistered()`, all `Promise<boolean>`. `MLX` adds `isAvailable(): Promise<boolean>` and a `version` string. None expose an `addModel` verb: models go through `RunAnywhere.models`. Guard each result and skip that backend's model registrations when it returns `false`, the way the example app does.

## Models

### Register

Built-in catalog models are discovered automatically after `initialize`, so catalog entries need no registration. Register your own with one builder that covers a single URL, an archive, or a multi-file set.

```typescript
import { RunAnywhere } from '@runanywhere/core';
import { ModelCategory, InferenceFramework } from '@runanywhere/proto-ts/model_types';

// Single-file GGUF
await RunAnywhere.models.register({
  id: 'smollm2-360m-q8_0',
  name: 'SmolLM2 360M Q8_0',
  url: 'https://huggingface.co/prithivMLmods/SmolLM2-360M-GGUF/resolve/main/SmolLM2-360M.Q8_0.gguf',
  framework: InferenceFramework.INFERENCE_FRAMEWORK_LLAMA_CPP,
  memoryRequirementBytes: 386_404_416,
});

// Sherpa archive (STT). Archive type is inferred from the URL extension.
await RunAnywhere.models.register({
  id: 'sherpa-onnx-whisper-tiny.en',
  name: 'Sherpa Whisper Tiny (ONNX)',
  archiveUrl: 'https://github.com/RunanywhereAI/sherpa-onnx/releases/download/runanywhere-models-v1/sherpa-onnx-whisper-tiny.en.tar.gz',
  framework: InferenceFramework.INFERENCE_FRAMEWORK_SHERPA,
  category: ModelCategory.MODEL_CATEGORY_SPEECH_RECOGNITION,
  memoryRequirementBytes: 75_000_000,
});

// Multi-file bundle (VLM: weights + vision projector). Requires an explicit id.
const base = 'https://huggingface.co/runanywhere/LFM2-VL-450M-GGUF/resolve/main';
await RunAnywhere.models.register({
  id: 'lfm2-vl-450m-q8_0',
  name: 'LFM2-VL 450M',
  files: [
    { url: `${base}/LFM2-VL-450M-Q8_0.gguf`, filename: 'LFM2-VL-450M-Q8_0.gguf', required: true },
    { url: `${base}/mmproj-LFM2-VL-450M-Q8_0.gguf`, filename: 'mmproj-LFM2-VL-450M-Q8_0.gguf', required: true },
  ],
  framework: InferenceFramework.INFERENCE_FRAMEWORK_LLAMA_CPP,
  category: ModelCategory.MODEL_CATEGORY_MULTIMODAL,
  memoryRequirementBytes: 483_105_280,
});
```

MLX bundles register the same way with a plain Hugging Face **folder** URL and no file suffix, for example `url: 'https://huggingface.co/mlx-community/Qwen3-Embedding-0.6B-4bit-DWQ'` with `framework: INFERENCE_FRAMEWORK_MLX`.

`ModelRegistration` fields: `name` (required), `id`, `category`, `framework`, `memoryRequirementBytes`, `supportsThinking`, `supportsLora`, `url`, `archiveUrl`, `archiveLayout` (`'singleFile' | 'directory' | 'nestedDirectory'`), `files`, `cuaProfile`. Re-registering the same id is safe: commons merges runtime fields.

### Download

`models.download(id)` returns an `AsyncIterable<DownloadEvent>`.

```typescript
const iterator = RunAnywhere.models.download('smollm2-360m-q8_0')[Symbol.asyncIterator]();
try {
  let step = await iterator.next();
  while (!step.done) {
    const event = step.value;
    if (event.type === 'progress') setProgress(event.percent);  // also bytesDone, bytesTotal, file?
    if (event.type === 'extracting') setStatus(`Extracting ${event.percent ?? 0}%`);
    if (event.type === 'completed') setModel(event.model);      // ModelInfo
    if (event.type === 'failed') throw event.error;
    step = await iterator.next();
  }
} finally {
  await iterator.return?.();              // cancels an in-flight download
}
```

`DownloadEvent` variants: `started`, `progress`, `verifying`, `extracting`, `completed`, `failed`, `cancelled`. All carry `operationId` and `sequence`.

### Load, inspect, unload

Loads are by model **id**, never by file path.

```typescript
const model = await RunAnywhere.models.get('smollm2-360m-q8_0');   // ModelInfo | null
const handle = await RunAnywhere.models.load('smollm2-360m-q8_0'); // LoadedModel

const chat = await RunAnywhere.models.list({ category: ModelCategory.MODEL_CATEGORY_LANGUAGE, downloadedOnly: true });
const loadedLlm = await RunAnywhere.models.loaded(ModelCategory.MODEL_CATEGORY_LANGUAGE);
const state = await RunAnywhere.models.state();   // loaded per category + storage headroom

await handle.close();                                     // same residency as models.unload(id)
await RunAnywhere.models.unload('smollm2-360m-q8_0');
await RunAnywhere.models.unloadAll(ModelCategory.MODEL_CATEGORY_LANGUAGE);
await RunAnywhere.models.delete('smollm2-360m-q8_0');     // remove artifacts
await RunAnywhere.models.unregister('smollm2-360m-q8_0'); // registry row only
```

`unregister` throws if the model is still loaded or still has local artifacts: unload and delete first. `LoadOptions` accepts `backendPreferences`, `accelerator` (`'auto' | 'cpu' | 'gpu' | 'npu'`), `contextLength`, `threads`, `forceReload`. Only the first backend preference reaches commons today; passing a knob the native load ABI cannot carry throws `SDKException.invalidInput`. `framework` and `useGpu` still exist but are deprecated in favor of `backendPreferences` and `accelerator`.

**Generation verbs auto-load.** Passing `options.model` to any generation verb downloads and loads that model when it is not resident, so explicit `models.load` is only for controlling when that cost is paid.

## Streaming on Hermes

This applies to **every** `*Stream` verb on React Native. Hermes cannot iterate the Nitro-backed streams with `for await...of`. Drive the iterator by hand, and call `return()` to cancel.

```typescript
const iterator = RunAnywhere.llm.generateStream(prompt)[Symbol.asyncIterator]();
try {
  let step = await iterator.next();
  while (!step.done) {
    if (step.value.type === 'token') append(step.value.text);
    step = await iterator.next();
  }
} finally {
  await iterator.return?.();
}
```

Keep the iterator in a ref so a Stop button can call `iterator.return?.()`. Cancelling one stream cancels that one native request; there are no global cancel verbs.

## Text generation

```typescript
const result = await RunAnywhere.llm.generate('Summarize on-device AI in one line.', {
  model: 'smollm2-360m-q8_0',
  maxOutputTokens: 200,
  temperature: 0.7,
  systemPrompt: 'You are a helpful assistant.',
});

console.log(result.text, result.tokensPerSecond, result.timeToFirstTokenMs);
```

`llm.generate(input, options?)` takes `string | ChatMessage[]`. A `ChatMessage` is `{ role: 'system' | 'user' | 'assistant' | 'tool'; content: string; toolCallId?: string }`.

`LlmOptions`: `model`, `maxOutputTokens`, `temperature`, `topP`, `topK`, `minP`, `frequencyPenalty`, `presencePenalty`, `repetitionPenalty`, `seed`, `stopSequences`, `systemPrompt`, `reasoning`, `structuredOutput`, `tools`, `toolChoice`, `maxToolCalls`. Defaults are resolved from the generated proto defaults, never written in TypeScript, so omit anything you do not need.

`GenerationResult`: `text`, `thinkingText?`, `toolCalls`, `finishReason` (`'stop' | 'length' | 'toolCalls' | 'cancelled' | 'contentFilter' | 'unknown'`), `rawFinishReason?`, `inputTokens`, `outputTokens`, `timeToFirstTokenMs`, `tokensPerSecond`, `requestId`, `model`, `actualBackend?`, `actualDevice?`.

### Streaming with metrics

Metrics arrive in the terminal `completed` event, not from a separate call.

```typescript
let text = '';
let result: GenerationResult | undefined;

const iterator = RunAnywhere.llm
  .generateStream(prompt, { model: 'smollm2-360m-q8_0', maxOutputTokens: 512 })
  [Symbol.asyncIterator]();
try {
  let step = await iterator.next();
  while (!step.done) {
    const event = step.value;
    if (event.type === 'token') {
      if (event.kind === 'thought') thoughts += event.text;
      else setText((text += event.text));
    } else if (event.type === 'completed') result = event.result;
    else if (event.type === 'failed') throw event.error;
    step = await iterator.next();
  }
} finally {
  await iterator.return?.();
}
console.log(result?.tokensPerSecond, result?.outputTokens);
```

`GenerationEvent` variants: `started`, `outputItemAdded`, `textDelta`, `reasoningDelta`, `toolCallAdded`, `toolArgumentsDelta`, `toolArgumentsDone`, `usage`, `completed`, `failed`, `cancelled`, plus `token` and `toolCall`. `token` and `toolCall` are marked deprecated in favor of `textDelta`/`reasoningDelta`/`toolCallAdded`, but they are what the RN LLM and VLM streams actually emit today, so handle `token` and treat the newer names as forward compatibility.

## Structured output

```typescript
const schema = JSON.stringify({
  type: 'object',
  properties: { city: { type: 'string' }, population: { type: 'number' } },
  required: ['city', 'population'],
});

const structured = await RunAnywhere.llm.generateStructured<{ city: string; population: number }>(
  'Give the capital of France and its population.',
  schema,
  { model: 'qwen2.5-0.5b-instruct-q6_k' },
  'repair'
);

if (structured.valid) console.log(structured.value?.city);
```

`generateStructured(prompt, schema, options?, mode = 'validationOnly')`. `schema` is a raw JSON Schema **string**. Modes: `'validationOnly'` generates then validates, `'repair'` retries once with a repair instruction when invalid, `'constrained'` throws `SDKException.notImplemented` because engine-level constrained decoding is not wired in yet. `StructuredResult<T>` extends `GenerationResult` with `value: T | null`, `raw`, `valid`, `mode`.

## Tool calling

```typescript
import { ToolDefinition } from '@runanywhere/proto-ts/tool_calling';

await RunAnywhere.llm.tools.register(
  ToolDefinition.fromPartial({
    name: 'get_weather',
    description: 'Gets the current weather for a city or location',
    parameters: JSON.stringify({
      type: 'object',
      properties: { location: { type: 'string', description: 'City name' } },
      required: ['location'],
    }),
  }),
  async (args) => ({ location: args.location, temperature_c: await lookupTempC(String(args.location)) })
);

const answer = await RunAnywhere.llm.generate('What is the weather in Tokyo?');
console.log(answer.text, answer.toolCalls);
```

`llm.tools` exposes `register(tool, executor)`, `unregister(name)`, `list()`, and `clear()`. A `ToolExecutor` is `(args: Record<string, unknown>) => Promise<Record<string, unknown>>`. Registered tools apply to every `llm.generate` call; pass `options.tools` to override per request, with `toolChoice` (`'auto' | 'none' | 'required' | { forced: name }`) and `maxToolCalls`.

For full control over the tool-loop budget, import the standalone run loop: `import { generateWithTools } from '@runanywhere/core'`.

## VLM

```typescript
import { ImageInputs } from '@runanywhere/core';

const result = await RunAnywhere.vlm.generate(
  ImageInputs.file(photoPath),
  'What is in this photo?',
  { model: 'lfm2-vl-450m-q8_0', maxOutputTokens: 256 }
);
console.log(result.text);
```

Streaming uses the same manual-iterator pattern and emits `GenerationEvent`:

```typescript
const iterator = RunAnywhere.vlm
  .generateStream(ImageInputs.file(imagePath), prompt, { maxOutputTokens: 200 })
  [Symbol.asyncIterator]();
try {
  let step = await iterator.next();
  while (!step.done) {
    if (step.value.type === 'token') onToken(step.value.text);
    if (step.value.type === 'completed') break;
    step = await iterator.next();
  }
} finally {
  await iterator.return?.();
}
```

`ImageInputs` factories: `file(path)`, `bytes(data)`, `base64(value)` (what RN camera and picker APIs return), `rawRgb(data, width, height)`, `rawRgba(data, width, height)`. VLM models register as `MODEL_CATEGORY_MULTIMODAL`, either as an archive (SmolVLM) or a multi-file weights + mmproj pair (Qwen2-VL, LFM2-VL, Fara).

## STT

### Batch

```typescript
import { AudioInputs } from '@runanywhere/core';

const transcription = await RunAnywhere.stt.transcribe(
  AudioInputs.wav(wavBytes, 16_000),
  { language: 'en' }
);
console.log(transcription.text, transcription.confidence, transcription.durationMs);
```

`AudioInputs` factories: `pcm16(data, sampleRate?, channels?)`, `float32(samples, sampleRate?, channels?)`, `wav(data, sampleRate?)`, `file(path, sampleRate?)`. `SttOptions`: `language`, `punctuation`, `wordTimestamps`, `diarization`, `maxSpeakers`, `translateToEnglish`. `Transcription`: `text`, `language?`, `confidence`, `words`, `durationMs`.

### Live microphone stream

```typescript
import { AudioCaptureManager, createPushableAudioStream } from '@runanywhere/core';

const capture = new AudioCaptureManager();
await capture.requestPermission();

const audioStream = createPushableAudioStream();
// pcmAudioInputs wraps each Uint8Array chunk with AudioInputs.pcm16(chunk, 16_000)
const events = RunAnywhere.stt.transcribeStream(pcmAudioInputs(audioStream.iterable), { language: 'en' });

const consume = (async () => {
  const iterator = events[Symbol.asyncIterator]();
  try {
    let step = await iterator.next();
    while (!step.done) {
      const event = step.value;
      if (event.type === 'partial') setPartial(event.alternatives[0]?.text ?? '');
      if (event.type === 'transcriptFinal') setFinal(event.segment.text);
      step = await iterator.next();
    }
  } finally {
    await iterator.return?.();
  }
})();

await capture.startRecording((chunk) => audioStream.push(chunk)); // 16 kHz mono Int16 LE
// on stop:
capture.stopRecording();
audioStream.close();
await consume;
```

`transcribeStream(audio: AsyncIterable<AudioInput>, options?)` emits `TranscriptionEvent`: `started`, `speechStarted`, `partial`, `transcriptFinal`, `speechEnded`, `completed`, `failed`, `cancelled`. `RunAnywhere.stt.state()` returns `SttState` (`isReady`, `modelId?`, `supportsStreaming`, `languages`).

## TTS

```typescript
// Synthesize to a buffer (the only path that reports audio metrics).
const audio = await RunAnywhere.tts.synthesize('Hello from RunAnywhere.', { speed: 1.0 });
console.log(audio.durationMs, audio.sampleRate, audio.data.byteLength);

// Synthesize and play, returning a handle immediately.
const handle = RunAnywhere.tts.speak('Hello there.');
await handle.waitForPlayout();
// handle.interrupt() stops playback and any in-flight synthesis
```

`tts.speak(text, options?)` returns a `SpeechHandle` **synchronously** (`id`, `interrupted`, `error?`, `interrupt()`, `waitForPlayout()`). Failures surface on `handle.error`, not as a throw. `tts.synthesizeStream(text, options?)` yields `AudioChunk` (`data`, `index`, `isFinal`). `tts.voices()` lists the loaded model's voices.

`TtsOptions`: `voice`, `language`, `speed`, `pitch`, `format` (`'pcm' | 'wav' | 'mp3' | 'opus' | 'flac' | 'aac'`), `sampleRate`.

`tts.stop()` still works but is deprecated: it interrupts the most recent handle. Prefer the `SpeechHandle`.

Catalog TTS models are sherpa vits-piper archives, for example `vits-piper-en_US-lessac-medium` and `vits-piper-en_GB-alba-medium`.

## VAD

```typescript
const verdict = await RunAnywhere.vad.detect(AudioInputs.pcm16(frame), {
  model: 'silero-vad',
});
if (verdict.isSpeech) startTranscribing();
```

`vad.detect(audio, options?)` returns `VadResult` (`isSpeech`, `probability`, `segments`). `vad.detectStream(audio: AsyncIterable<AudioInput>, options?)` emits `VadEvent`: `speechStarted`, `speechEnded`, `activity`, `failed`, `completed`. `VadOptions`: `model`, `activationThreshold`, `minSpeechMs`, `minSilenceMs`, `prefixPaddingMs`.

## Voice session

A voice session owns its models, microphone, endpointing, and reply playback. Subscribing to `events` does not open the microphone; `start()` does.

```typescript
const session = await RunAnywhere.voice.createSession({
  stt: { id: 'sherpa-onnx-whisper-tiny.en' },
  llm: { id: 'smollm2-360m-q8_0' },
  tts: { id: 'vits-piper-en_US-lessac-medium' },   // `voice` picks a voice in multi-voice models
  vad: { model: 'silero-vad' },
});

const iterator = session.events[Symbol.asyncIterator]();
void (async () => {
  let step = await iterator.next();
  while (!step.done) {
    const event = step.value;
    if (event.type === 'userTranscribed') setUserText(event.text, event.isFinal);
    if (event.type === 'agentResponse') setAgentText(event.text);
    if (event.type === 'agentStateChanged') setState(event.state); // listening | thinking | speaking
    if (event.type === 'error') console.warn(event.message, event.recoverable);
    step = await iterator.next();
  }
})();

await session.start();
// await session.say('Ready when you are.');   -> SpeechHandle
// await session.interrupt();
await session.close();
await iterator.return?.();
```

`VoiceCreateSessionOptions`: `stt`, `llm`, `tts` (all `ModelRef`), plus optional `vad`, `turnHandling`, `generation` (an `LlmOptions`), and `downloadIfNeeded` (defaults to `true`). The session downloads and loads its models and ensures a default Silero VAD, so nothing needs pre-loading. `VoiceEvent` also carries `speechStarted` and `speechEnded`. Playback is session-owned: there is no audio event to play yourself. `turnHandling.interruption` is accepted but not applied yet, because the commons voice agent is strictly turn-taking.

## Other capabilities

### RAG

```typescript
const session = await RunAnywhere.rag.open({
  embeddingModel: { id: 'all-minilm-l6-v2' },
  llmModel: { id: 'qwen2.5-0.5b-instruct-q6_k' },   // omit for retrieval-only
});
await session.ingest({ text: documentText });
const answer = await session.query('What does the contract say about termination?');
console.log(answer.answer, answer.sources);
await session.close();
```

`RagSession`: `ingest`, `ingestAll`, `search(query, topK?)`, `query`, `queryStream`, `stats`, `clear`, `close`. Commons keeps one RAG pipeline per process, so opening a second concurrent session throws; close the first. `RagConfig` accepts `topK`, `chunkSize`, `chunkOverlap`, `similarityThreshold`, `persistPath`.

### LoRA

```typescript
await RunAnywhere.lora.apply('abliterated-lora', 1.0);
const applied = await RunAnywhere.lora.list();   // LoraState.applied
await RunAnywhere.lora.remove('abliterated-lora');
await RunAnywhere.lora.removeAll();
```

`lora.apply(adapterId, scale?)` resolves the on-disk path from the adapter catalog, so the adapter must have a recorded `localPath`. `lora.catalog` exposes `register`, `list`, `query`, `get`, `forModel`, `allRegistered`, `checkCompatibility`. Base models must be registered with `supportsLora: true`.

### Embeddings and rerank

```typescript
const [embedding] = await RunAnywhere.embeddings.embed(['on-device AI'], { normalize: true });
console.log(embedding.vector.length);   // Embedding is { index, vector }
const ranked = await RunAnywhere.rerank.rerank('battery life', documents, 3);
const best = documents[ranked[0].index];
```

Both need a model of the matching category already loaded and throw `ERROR_CODE_MODEL_NOT_LOADED` otherwise. `EmbedOptions`: `normalize`, `pooling` (`'mean' | 'cls' | 'last'`).

### Hybrid STT router

Routes transcription between an offline sherpa model and a cloud provider; commons owns all routing decisions.

```typescript
import { HybridSTTRouter, CloudSTT, offlineSherpa, onlineCloud } from '@runanywhere/core';

await CloudSTT.register();
// onlineCloud(id) refers to a CloudSTT registry id, so register the cloud model first.
await CloudSTT.registerModel({ id: 'sarvam-saarika', model: 'saarika:v2.5', apiKey: sarvamKey });
const router = await HybridSTTRouter.create();
await router.setPair(offlineSherpa('sherpa-onnx-whisper-tiny.en'), onlineCloud('sarvam-saarika'));
const routed = await router.transcribe(audioBytes);   // { text, detectedLanguage, routing }
await router.close();
```

### Capability probe, HF token, storage, logging

```typescript
const caps = RunAnywhere.capabilities();
// modalities: llm, vlm, stt, tts, vad, embeddings, rerank, images,
//             diarization, segmentation, voice, rag, models, lora, cua
// unavailable: agents, wakeword, realtime (not part of the v4 public API)
if (caps.streaming.llm) enableStreamingUI();

await RunAnywhere.auth.setHuggingFaceToken(token);   // '' clears it; for gated repos
const info = await RunAnywhere.storage.info();
await RunAnywhere.storage.clearCache();
RunAnywhere.logging.setLevel(level);
```

`images` (diffusion, Apple platforms), `diarization`, `segmentation`, and `cua` (computer-use agent, pairs with `vlm`) are also on the facade. `RunAnywhere.auth` also has `isAuthenticated()`, `isDeviceRegistered()`, `userId()`, `organizationId()`.

## Permissions

iOS `Info.plist` needs `NSMicrophoneUsageDescription`. Android `AndroidManifest.xml` needs:

```xml
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.RECORD_AUDIO" />
```

`AudioCaptureManager.requestPermission()` handles the runtime prompt on both platforms.

## Error handling

Every failure is an `SDKException` carrying a proto `ErrorCode` and `ErrorCategory`.

```typescript
import { SDKException, ErrorCode, isSDKException } from '@runanywhere/core';

try {
  await RunAnywhere.llm.generate('Hello');
} catch (error) {
  if (isSDKException(error)) {
    switch (error.code) {
      case ErrorCode.ERROR_CODE_MODEL_NOT_LOADED:      // 116
        await RunAnywhere.models.load('smollm2-360m-q8_0');
        break;
      case ErrorCode.ERROR_CODE_MODEL_NOT_FOUND:       // 110
      case ErrorCode.ERROR_CODE_INSUFFICIENT_MEMORY:   // 221
      case ErrorCode.ERROR_CODE_DOWNLOAD_FAILED:       // 153
      case ErrorCode.ERROR_CODE_NOT_INITIALIZED:       // 100
      default:
        console.error(error.code, error.category, error.message);
    }
  }
}
```

`SDKException` members: `code`, `category`, `cAbiCode?`, `message`, plus the raw `proto`. `ErrorCategory` buckets are `NETWORK`, `VALIDATION`, `MODEL`, `COMPONENT`, `IO`, `AUTH`, `INTERNAL`, `CONFIGURATION`. Also exported: `asSDKException`, `isExpectedErrorCode`, `sdkExceptionFromRcResult`, `throwIfRcError`.

Streaming failures arrive as a `failed` event inside the stream, not as a throw from the iterator's first `next()`, so handle both.

## Deprecated surface (works on published 0.20.10)

These are the verbs on `@runanywhere/core@0.20.10`, the version currently on npm. **They are removed entirely in 0.20.13+**: there is no namespace object on 0.20.10 and no flat verb on 0.20.13+. Signatures below are transcribed from the published 0.20.10 sources.

### Initialize (0.20.10)

`SDKInitOptions` uses `baseURL` (uppercase URL) and carries extra phase-2 hints that no longer exist:

```typescript
await RunAnywhere.initialize({
  apiKey: '',
  baseURL: '',
  environment: SDKEnvironment.SDK_ENVIRONMENT_DEVELOPMENT,
});
```

Fields: `apiKey?`, `baseURL?`, `environment?`, `buildToken?`, `forceRefreshAssignments?`, `flushTelemetry?`, `discoverDownloadedModels?`, `rescanLocalModels?`. Lifecycle getters are `isInitialized`, `areServicesReady`, `environment`, `isActive`, `version`, plus `completeServicesInitialization()`. `SDKEnvironment` on 0.20.10 still has four members: `SDK_ENVIRONMENT_STAGING = 2` exists there and is removed in 0.20.13+.

Backend registration is unchanged: `await LlamaCPP.register()` / `await ONNX.register()`, both `Promise<boolean>`. Neither package ever had an `addModel` verb.

### Models (0.20.10)

| Verb | Signature |
|------|-----------|
| `registerModel` | `(input: RegisterModelInput) => Promise<ModelInfo>` |
| `registerModelFromUrl` | `(url, name, framework, options?) => Promise<ModelInfo>` |
| `registerArchiveModel` | `(input: RegisterArchiveModelInput) => Promise<ModelInfo>` |
| `registerMultiFileModel` | `(input: RegisterMultiFileModelInput) => Promise<ModelInfo>` |
| `downloadModel` | `(model: ModelInfo, onProgress?: (p: DownloadProgress) => void) => Promise<DownloadProgress>` |
| `downloadModelStream` | `(model: ModelInfo) => AsyncIterable<DownloadProgress>` |
| `listModels` / `queryModels` / `getModel` | proto request in, proto result out |
| `downloadedModels` | `() => Promise<ModelListResult>` |
| `importModel` | `(request: ModelImportRequest) => Promise<ModelImportResult>` |
| `loadModel` | `(request: ModelLoadRequest) => Promise<ModelLoadResult>` |
| `unloadModel` | `(request: ModelUnloadRequest) => Promise<ModelUnloadResult>` |
| `currentModel` / `modelInfoForCategory` / `componentLifecycleSnapshot` | lifecycle probes |
| `getStorageInfo` / `deleteStorage` / `deleteModel` / `clearCache` / `cleanTempFiles` | storage |

`RegisterModelInput` is `{ id?, name, url, framework, memoryRequirement?, modality?, artifactType?, supportsThinking?, supportsLora? }`. Note `memoryRequirement` (not `memoryRequirementBytes`) and `modality` (not `category`).

`downloadModel` and `loadModel` take a `ModelInfo` and a proto request respectively, never a bare id or a file path:

```typescript
const model = await RunAnywhere.getModel(ModelGetRequest.fromPartial({ modelId: 'smollm2-360m-q8_0' }));
await RunAnywhere.downloadModel(model.model!, (p) => console.log(p.overallProgress));
await RunAnywhere.loadModel(ModelLoadRequest.fromPartial({
  modelId: 'smollm2-360m-q8_0',
  category: ModelCategory.MODEL_CATEGORY_LANGUAGE,
}));
```

### Inference (0.20.10)

| Area | Verbs |
|------|-------|
| LLM | `generate(prompt, options?: LLMGenerationOptions)` or `generate(request)`, `generateStream(...)` yielding `LLMStreamEventType`, `aggregateStream(prompt, iterable, onToken?)`, `cancelGeneration()` |
| STT | `transcribe(audio: Uint8Array, options?: Partial<STTOptions>) => Promise<STTOutput>`, `transcribeStream(audio: AsyncIterable<Uint8Array>, options?) => AsyncIterable<STTPartialResult>` |
| TTS | `synthesize(text, options?) => Promise<TTSOutput>`, `synthesizeStream`, `speak(text, options?) => Promise<TTSSpeakResult>`, `stopSynthesis()`, `stopSpeaking()` |
| VAD | `detectVoiceActivity`, `streamVAD`, `resetVAD` |
| VLM | `processImage(image: VLMImage, options: Partial<VLMGenerationOptions>) => Promise<VLMResult>`, `processImageStream(...) => Promise<AsyncIterable<VLMStreamEvent>>`, `cancelVLMGeneration()`. Build images with the exported `VLMImages.fromFilePath / fromEncoded / fromBase64 / fromRawRGB / fromRawRGBA` |
| Voice agent | `initializeVoiceAgent(config)`, `initializeVoiceAgentWithLoadedModels(ttsVoiceID?, ensureVAD = true)`, `ensureDefaultVAD(modelID?)`, `defaultVADModelID` (`'silero-vad'`), `getVoiceAgentComponentStates()`, `processVoiceTurn(audioData)`, `streamVoiceAgent(): AsyncIterable<VoiceEvent>`, `cleanupVoiceAgent()` |
| Structured output | `generateStructured`, `generateStructuredStream`, `generateWithStructuredOutput`, `extractStructuredOutput` |
| Tools | `registerTool`, `unregisterTool`, `getRegisteredTools`, `clearTools`, `executeTool`, `generateWithTools` |
| RAG | `ragCreatePipeline`, `ragDestroyPipeline`, `ragIngest`, `ragAddDocumentsBatch`, `ragQuery`, `ragClearDocuments`, `ragDocumentCount`, `ragGetStatistics`, `ragResolvedConfiguration` |
| Diffusion | `generateImage`, `generateImageStream`, `cancelImageGeneration` (Apple only) |
| Namespaces already present | `lora`, `embeddings`, `solutions`, `pluginLoader` |
| Audio helpers | `pcm16ToFloat32`, `pcm16ToFloat32Samples`, `pcm16ToWav` |
| Auth / device | `getUserId`, `getOrganizationId`, `isAuthenticated`, `isDeviceRegistered`, `getDeviceId`, `deviceId`, `setHfToken(token)` |
| Logging | `configureLogging`, `setLocalLoggingEnabled`, `setLogLevel`, `addLogDestination`, `setDebugMode`, `flushLogs` |
| Events | `subscribeSDKEvents`, `publishSDKEvent`, `pollSDKEvent`, `publishSDKFailure`, plus the exported `EventBus` |

The Hermes manual-iterator rule applies on 0.20.10 too. Errors are already `SDKException` with proto `ErrorCode`, so error-handling code carries over unchanged. `HybridSTTRouter`, `CloudSTT`, `createPushableAudioStream`, `AudioCaptureManager`, and `AudioPlaybackManager` are exported on both versions.

### Migration map

| 0.20.10 (published) | 0.20.13+ (namespace API) |
|---------------------|--------------------------|
| `generate` / `generateStream` | `llm.generate` / `llm.generateStream` |
| `registerTool` / `clearTools` | `llm.tools.register` / `llm.tools.clear` |
| `processImage` / `processImageStream` | `vlm.generate` / `vlm.generateStream` |
| `transcribe(Uint8Array)` | `stt.transcribe(AudioInputs.wav(...))` |
| `synthesize` / `speak` / `stopSpeaking` | `tts.synthesize` / `tts.speak` (`SpeechHandle`) |
| `detectVoiceActivity` / `streamVAD` | `vad.detect` / `vad.detectStream` |
| `initializeVoiceAgent` + `streamVoiceAgent` + `processVoiceTurn` | `voice.createSession(...)` |
| `ragCreatePipeline` + `ragIngest` + `ragQuery` | `rag.open(...)` returning a `RagSession` |
| `registerModel` / `downloadModel(ModelInfo, cb)` / `loadModel(request)` | `models.register` / `models.download(id)` / `models.load(id)` |
| `maxTokens`, `memoryRequirement`, `modality` | `maxOutputTokens`, `memoryRequirementBytes`, `category` |

## Resources

- Docs site: [docs.runanywhere.ai/react-native/introduction](https://docs.runanywhere.ai/react-native/introduction)
- SDK source: [sdk/runanywhere-react-native/](https://github.com/RunanywhereAI/runanywhere-sdks/tree/main/sdk/runanywhere-react-native)
- API contract doc: [sdk/runanywhere-react-native/Docs/Documentation.md](https://github.com/RunanywhereAI/runanywhere-sdks/blob/main/sdk/runanywhere-react-native/Docs/Documentation.md)
- Example app: [examples/react-native/RunAnywhereAI/](https://github.com/RunanywhereAI/runanywhere-sdks/tree/main/examples/react-native/RunAnywhereAI)
- Discord: [discord.gg/N359FBbDVd](https://discord.gg/N359FBbDVd)

The SDK's own top-level README quick start still shows the pre-#605 flat verbs, and the `llamacpp`/`onnx` package doc-comments do too. Trust `Docs/Documentation.md`, `packages/core/src/Public/*`, and the example app over the READMEs.
