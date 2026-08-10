# RunAnywhere Web SDK Reference

On-device AI in the browser through WebAssembly. Three npm packages: a backend-neutral core plus two independently installable WASM backends.

Everything below is transcribed from `sdk/runanywhere-web/` at monorepo v0.20.14 and from the in-repo example app `examples/web/RunAnywhereAI`. The monorepo README's quick start still shows the pre-#605 flat facade and contradicts the current `initialize()` signature; treat `packages/core/src/Public/API/*` and the example app as ground truth.

## Install

Pinned to `0.20.10`, the newest version actually on npm. A `0.20.13`/`0.20.14` pin does not resolve yet, so read the published-version note below before writing code against the body of this file.

```bash
# Full SDK
npm install @runanywhere/web@0.20.10 @runanywhere/web-llamacpp@0.20.10 @runanywhere/web-onnx@0.20.10

# LLM, GGUF embeddings, VLM, LoRA, tools, structured output only
npm install @runanywhere/web@0.20.10 @runanywhere/web-llamacpp@0.20.10

# Speech (STT/TTS/VAD) and ONNX embeddings only
npm install @runanywhere/web@0.20.10 @runanywhere/web-onnx@0.20.10
```

Pin all installed packages to the same version. The backends declare a peer dependency on the core package (`"@runanywhere/web": ">=0.20.14 <1"` in the repo tree), so mismatched versions fail peer checks.

| Package | Responsibility | WASM artifacts |
|---------|----------------|----------------|
| `@runanywhere/web` | Initialization, lifecycle, model registry, downloads, storage, routing, events, browser helpers | `racommons.{js,wasm}` |
| `@runanywhere/web-llamacpp` | LLM, VLM, GGUF embeddings, LoRA, tool calling, structured output | `racommons-llamacpp.{js,wasm}` plus `racommons-llamacpp-webgpu.{js,wasm}` |
| `@runanywhere/web-onnx` | STT, TTS, VAD via Sherpa-ONNX, plus ONNX embeddings | `racommons-onnx-sherpa.{js,wasm}` plus `racommons-onnx-sherpa-webgpu.{js,wasm}` |

Subpath entrypoints of the core package (not separate packages):

- `@runanywhere/web`: `RunAnywhere` plus the public option, result, and event types.
- `@runanywhere/web/browser`: browser media and capability helpers. `VideoCapture`, `AudioCapture`, `AudioPlayback`, `AudioFileLoader`, `VoiceAgentMicDriver`, `detectCapabilities`, `getDeviceInfo`, `requestPersistentStorage`, `ensureDownloadStorageReady`, `readBrowserStorageEstimate`, `LARGE_DOWNLOAD_BYTES`.
- `@runanywhere/web/backend`: backend package integration only, not for apps.
- `@runanywhere/web/internal`: core diagnostics only (`SDKLogger`, `LogLevel`), not for apps.

Do not deep-import package source files. The `exports` maps are the supported boundary.

> **Published version note.** The namespace API documented in the body of this file (`RunAnywhere.models`, `.llm`, `.vlm`, `.stt`, `.tts`, `.vad`, `.voice`, and friends) requires **0.20.13 or newer**. The latest versions on npm today are **`@runanywhere/web`, `@runanywhere/web-llamacpp`, and `@runanywhere/web-onnx` at 0.20.10**, which predate PR #605 and ship the older flat facade (`RunAnywhere.generate({ prompt })`, `RunAnywhere.transcribe`, `RunAnywhere.synthesize`, and so on). Installing today gets the flat facade. Use the [Deprecated surface appendix](#deprecated-surface-works-on-published-02010) for the path that works on the published version, and check `node_modules/@runanywhere/web/dist/types/index.d.ts` before assuming either surface is present.
>
> Neither surface contains the old `TextGeneration`, `ModelManager`, `STT`, `TTS`, `VAD`, `Embeddings`, `VoicePipeline`, `OPFSStorage`, `VLMWorkerBridge`, `startVLMWorkerRuntime`, `CompactModelDef`, `LLMFramework`, or `SDKError` symbols. Those were removed and are not importable at any current version. As of 2026-08-10, Swift via SPM (`from: "0.20.14"`) is the only platform whose published artifact already carries the namespace API.

## Browser requirements

| Requirement | Detail |
|-------------|--------|
| Build target | Chrome 86 is the documented production floor (`build.target: 'chrome86'` in the example's Vite config) |
| Primary targets | Chrome and Chromium Edge. Firefox runs the CPU path with pthreads when cross-origin isolated. Safari needs `require-corp` or the COI service worker |
| Required | Cross-origin isolation (for `SharedArrayBuffer` and threaded WASM), OPFS, Web Audio and MediaDevices for mic/playback/camera |
| Optional | WebGPU acceleration, with a CPU fallback |
| Address space | WASM32 caps the heap at 4 GiB, and a single-file download must fit in memory |

### WASM32 4 GiB ceiling

Multi-gigabyte GGUFs are not practical in the browser: the WASM32 heap is capped at 4 GiB and a single-file download must fit in memory. The example catalog omits the iOS entries that cannot fit, including 7B chat models (roughly 4.0 GB resident), `qwen2.5-1.5b-instruct-q4_k_m` (roughly 2.5 GB), `llama-3.2-3b-instruct-q4_k_m` (roughly 2.0 GB), and `llama-3.1-nemotron-nano-8b-q4_k_m`, whose 4.92 GB file exceeds the address space before any runtime or KV-cache allocation. Budget model file plus runtime plus KV cache inside 4 GiB: prefer sub-1B models for chat and sub-500M for VLM.

### Cross-origin isolation headers

```text
Cross-Origin-Opener-Policy: same-origin
Cross-Origin-Embedder-Policy: credentialless
```

Also serve `.wasm` with `Content-Type: application/wasm`, make sure model hosts allow browser CORS, and use `localhost` as the dev URL rather than `127.0.0.1` (different origin, different storage).

**Safari caveat.** WebKit does not support `Cross-Origin-Embedder-Policy: credentialless`. Deploy `require-corp` instead and ensure every cross-origin resource sends an appropriate CORS or CORP response. The example app ships a `coi-serviceworker.js` development fallback: when `crossOriginIsolated` is false it registers `/coi-serviceworker.js`, waits for the worker to activate, and reloads once so the fetch handler can inject the headers. Production should send the headers from the origin.

**ONNX gate.** The ONNX/Sherpa artifact uses pthreads. Check `crossOriginIsolated` before calling `ONNX.register()` and surface an actionable message when it is false, rather than leaving initialization pending or presenting speech as ready.

### Vite configuration

Each Emscripten glue module boots its pthread workers by original filename, so the canonical `.js` files must be emitted unhashed alongside the `.wasm` binaries in the output directory, and the host must never let those requests fall through to the SPA HTML fallback. Five `.js`/`.wasm` pairs ship across the three packages.

```typescript
// vite.config.ts
import { defineConfig, type Plugin } from 'vite';
import path from 'path';
import fs from 'fs';

const pairs = [
  ['@runanywhere/web', 'racommons'],
  ['@runanywhere/web-llamacpp', 'racommons-llamacpp'],
  ['@runanywhere/web-llamacpp', 'racommons-llamacpp-webgpu'],
  ['@runanywhere/web-onnx', 'racommons-onnx-sherpa'],
  ['@runanywhere/web-onnx', 'racommons-onnx-sherpa-webgpu'],
] as const;

// Emit unhashed canonical filenames: pthread workers boot by original name.
const copyWasm = (): Plugin => ({
  name: 'copy-wasm',
  writeBundle({ dir }) {
    const out = path.join(dir ?? 'dist', 'assets');
    fs.mkdirSync(out, { recursive: true });
    for (const [pkg, base] of pairs) for (const ext of ['js', 'wasm'] as const) {
      fs.copyFileSync(
        path.resolve(`node_modules/${pkg}/wasm/${base}.${ext}`),
        path.join(out, `${base}.${ext}`),
      );
    }
  },
});

const headers = {
  'Cross-Origin-Opener-Policy': 'same-origin',
  'Cross-Origin-Embedder-Policy': 'credentialless',
} as const;
const server = { host: 'localhost', port: 3000, strictPort: true, headers };

export default defineConfig({
  plugins: [copyWasm()],
  build: { target: 'chrome86' },
  assetsInclude: ['**/*.wasm'],
  optimizeDeps: {
    exclude: ['@runanywhere/web', '@runanywhere/web-llamacpp', '@runanywhere/web-onnx'],
  },
  server,
  preview: server,
});
```

Fail the production build when any of the ten runtime files is missing or zero-length; a partial bundle otherwise only breaks after deployment.

## Initialize

One call, one phase. Network work continues in the background and retries; the call returns as soon as local inference is usable.

```typescript
import { RunAnywhere } from '@runanywhere/web';

// Keyless local mode: no control plane, no account.
await RunAnywhere.initialize({ environment: 'development' });

// Production against the hosted control plane.
await RunAnywhere.initialize({
  apiKey: 'ra_...',
  baseUrl: 'https://api.example.com',
  environment: 'production',
  appIdentifier: 'ai.example.webdemo',
  appName: 'Web Demo',
  appVersion: '1.0.0',
});
```

`InitializeOptions`: `apiKey?`, `baseUrl?`, `environment?: 'production' | 'development'` (defaults to `'production'`), `appIdentifier?`, `appName?`, `appVersion?`. Leaving `apiKey` unset runs keyless local mode. There is no `debug` flag, and `environment` is a string union, not the exported `SDKEnvironment` enum (that enum is still exported for `ModelInfo`-adjacent code, but `initialize` does not take it).

`initialize()` is fail-closed: a missing browser capability or a commons WASM load failure throws `SDKException`. Wire a retry path rather than continuing into a half-initialized runtime.

Lifecycle members on the root object: `RunAnywhere.isReady` (boolean), `RunAnywhere.version`, `RunAnywhere.deviceId` (stable per-browser id), and `await RunAnywhere.reset()` (unload models, close sessions, clear state).

## Backend registration

Call `initialize()` first, then register the backends you installed. Registration is idempotent and concurrent callers share the in-flight promise.

```typescript
import { RunAnywhere } from '@runanywhere/web';
import { LlamaCPP } from '@runanywhere/web-llamacpp';
import { ONNX } from '@runanywhere/web-onnx';

await RunAnywhere.initialize({ environment: 'development' });

await LlamaCPP.register({
  acceleration: 'auto',       // 'auto' | 'webgpu' | 'cpu', default 'auto'
  preferBackendWorker: true,  // default true when Worker + URL exist
  requireBackendWorker: true, // default true in browsers
});

await ONNX.register({
  acceleration: 'auto',       // 'auto' | 'cpu' | 'webgpu', default 'auto'
  threads: 2,                 // Sherpa/ORT intra-op threads, clamped 1 to 8
  preferBackendWorker: true,
  requireBackendWorker: true,
});
```

Register each backend inside its own `try`/`catch` and degrade the affected UI: if llama.cpp fails, chat and vision are unavailable; if ONNX fails, STT, TTS, and VAD are unavailable. The example app does exactly this and disables the model rows that cannot load. `LlamaCPPRegisterOptions` also accepts `wasmUrl`, `webgpuWasmUrl`, `backendWorkerFactory` (needed for non-Vite bundlers, since the default factory loads `./backendWorker.ts` in a Vite-friendly way), and `enableStreamWorker` (opt-in, default `false`, mutually exclusive with the backend worker). `ONNXRegisterOptions` accepts `wasmUrl`, `webgpuWasmUrl`, and `backendWorkerFactory`.

### Acceleration and diagnostics

`RunAnywhere.runtime` is the introspection and switch surface. It is LLM-scoped; speech acceleration is reported separately.

```typescript
RunAnywhere.runtime.preferred;   // 'cpu' | 'webgpu' | 'auto'
RunAnywhere.runtime.active;      // 'cpu' | 'webgpu' | null (null before a backend registers)
RunAnywhere.runtime.execution;   // { context: 'main' | 'worker'; degradedReason: string | null }
RunAnywhere.runtime.speech;      // { acceleration: 'cpu' | 'webgpu' | null; threads; executionContext }
RunAnywhere.runtime.modalities;  // per-modality { label, backend, status, acceleration, note? }
await RunAnywhere.runtime.setAcceleration('webgpu');   // 'cpu' | 'webgpu' | 'auto'

LlamaCPP.isRegistered;        // boolean
LlamaCPP.registrationState;   // BackendRegistrationState
LlamaCPP.accelerationMode;    // 'cpu' | 'webgpu'  (LLM inference)
ONNX.accelerationMode;        // 'cpu' | 'webgpu'  (speech, separate from LLM)
ONNX.threads;                 // effective thread count
ONNX.lastFallbackReason;      // string | null, why 'auto' resolved to CPU
ONNX.lastWorkerDiagnostics;   // readonly string[] of worker WASM output
ONNX.status();                // ONNXBackendStatus: per-modality export availability
```

Switching acceleration reloads the affected WASM artifact, and `'auto'` only records the preference. The requested mode is a preference: the backend reports what it actually resolved to, so read `runtime.active` afterwards rather than assuming. `ONNX.accelerationMode` is `'webgpu'` only when the ORT WebGPU execution-provider probe actually succeeds, never merely because a `-webgpu` artifact was present.

`runtime.modalities` keys: `llm`, `vlm`, `lora`, `tools`, `structured`, `embeddings`, `stt`, `tts`, `vad`, `rag`, `voiceAgent`, `rerank`, `segmentation`, `diarization`, `diffusion`. Each entry's `status` is `'worker' | 'main' | 'composed' | 'unavailable'`. On the current Web build `segmentation`, `diarization`, and `diffusion` report `'unavailable'` (no browser WASM engine ships), so gate their UI on this snapshot.

### Capability detection

```typescript
import { RunAnywhere } from '@runanywhere/web';
import { detectCapabilities } from '@runanywhere/web/browser';

// Browser-level probe: WebCapabilities.
const caps = await detectCapabilities();
caps.hasWebGPU; caps.gpuAdapterInfo;         // boolean; Record<string, string> | undefined
caps.activeAcceleration;                     // 'cpu' | 'webgpu' in use by the WASM module
caps.hasSharedArrayBuffer; caps.isCrossOriginIsolated; caps.hasWASMSIMD; caps.hasOPFS;
caps.deviceMemoryGB; caps.hardwareConcurrency; caps.userAgent;

// SDK-level snapshot, generated from live backend probes: SDKCapabilities.
const sdk = await RunAnywhere.capabilities();
sdk.modalities;    // string[] of reachable modality ids
sdk.backends;      // Backend[], e.g. ['llamaCpp', 'onnx']
sdk.audioFormats;  // ['pcmS16Le', 'pcmF32Le', 'wav']
sdk.streaming;     // { llm, vlm, stt, tts, vad, rag, images }
sdk.tools;         // { registry: true, parallel: false, cancellation: true }
sdk.rag;           // { multiSession: false, persistent: true }
sdk.unavailable;   // [{ name, reason }], includes agents, wakeword, realtime
```

## Models

### Register

`RunAnywhere.models.register(model: ModelRegistration): ModelInfo`, one model per call. Supply either a direct `url` or a `files[]` manifest; the two are mutually exclusive. There is no Hugging Face repo shorthand.

```typescript
import { RunAnywhere } from '@runanywhere/web';
import { InferenceFramework, ModelCategory, ModelFormat } from '@runanywhere/proto-ts/model_types';

// 1. Single-file GGUF from a direct URL.
RunAnywhere.models.register({
  id: 'lfm2-350m-q4_k_m',
  name: 'LiquidAI LFM2 350M Q4_K_M',
  description: 'LiquidAI compact LLM tuned for fast on-device chat.',
  category: ModelCategory.MODEL_CATEGORY_LANGUAGE,
  framework: InferenceFramework.INFERENCE_FRAMEWORK_LLAMA_CPP,
  format: ModelFormat.MODEL_FORMAT_GGUF,
  url: 'https://huggingface.co/LiquidAI/LFM2-350M-GGUF/resolve/main/LFM2-350M-Q4_K_M.gguf',
  sizeBytes: 229_309_376,
  memoryRequiredBytes: 300_000_000,
  contextLength: 2048,
});

// 2. Archive: set `archive` when the URL points at a .tar.gz or .zip.
RunAnywhere.models.register({
  id: 'sherpa-onnx-whisper-tiny.en',
  name: 'Sherpa Whisper Tiny (ONNX)',
  category: ModelCategory.MODEL_CATEGORY_SPEECH_RECOGNITION,
  framework: InferenceFramework.INFERENCE_FRAMEWORK_SHERPA,
  format: ModelFormat.MODEL_FORMAT_ONNX,
  url: 'https://huggingface.co/runanywhere/sherpa-onnx-whisper-tiny.en/resolve/main/sherpa-onnx-whisper-tiny.en.tar.gz',
  archive: 'tarGz',            // 'tarGz' | 'zip'
  sizeBytes: 152_777_070, memoryRequiredBytes: 180_000_000,
});

// 3. Multi-file: a VLM's mmproj sidecar is a file with role 'projector'.
const hf = 'https://huggingface.co/runanywhere/LFM2-VL-450M-GGUF/resolve/main';
RunAnywhere.models.register({
  id: 'lfm2-vl-450m-q8_0',
  name: 'LFM2-VL 450M',
  category: ModelCategory.MODEL_CATEGORY_MULTIMODAL,
  framework: InferenceFramework.INFERENCE_FRAMEWORK_LLAMA_CPP,
  format: ModelFormat.MODEL_FORMAT_GGUF,
  sizeBytes: 483_105_280,
  memoryRequiredBytes: 650_000_000,
  contextLength: 2048,
  files: [
    { url: `${hf}/LFM2-VL-450M-Q8_0.gguf`, filename: 'LFM2-VL-450M-Q8_0.gguf',
      role: 'primary', sizeBytes: 379_215_264 },
    { url: `${hf}/mmproj-LFM2-VL-450M-Q8_0.gguf`, filename: 'mmproj-LFM2-VL-450M-Q8_0.gguf',
      role: 'projector', sizeBytes: 103_890_016 },
  ],
});
```

`ModelRegistration` fields: `id?`, `name` (required), `framework` (required), `category?`, `format?`, `description?`, `url?`, `files?`, `archive?`, `sizeBytes?`, `memoryRequiredBytes?`, `contextLength?`, `supportsThinking?`, `supportsLora?`, `cuaProfile?`. When `id` is omitted the SDK derives one and returns it on the resulting `ModelInfo`.

`ModelFileRegistration` fields: `url`, `filename`, `role?`, `sizeBytes?`, `isRequired?` (defaults to `true`). Roles: `'primary' | 'companion' | 'projector' | 'tokenizer' | 'config' | 'vocabulary' | 'merges' | 'labels'`. An unset role lets commons classify the filename. Calling `register` with neither `url` nor `files` throws `SDKException.invalidConfiguration`.

Adding a model from a Hugging Face folder is the same call with the resolved `resolve/<rev>/<file>` URLs, plus `models.download`. That is the path the example's "Add from Hugging Face" component uses. For gated repos, set the token first with `RunAnywhere.setHuggingFaceToken('hf_...')` (pass `null` to clear). The token is held in memory for the session and is not persisted.

### Download

`RunAnywhere.models.download(id)` returns `AsyncIterable<DownloadEvent>`. Breaking out of the iterator cancels the transfer and keeps its resume token.

```typescript
// Iterated explicitly so a Cancel button has a handle; that break is the cancel signal.
const iterator = RunAnywhere.models.download('lfm2-350m-q4_k_m')[Symbol.asyncIterator]();

for (let step = await iterator.next(); !step.done; step = await iterator.next()) {
  const event = step.value;
  switch (event.type) {
    // bytesTotal is 0 when the host sends no Content-Length.
    case 'progress':   setBar(event.bytesDone, event.bytesTotal, event.file); break;
    case 'extracting': setBar(event.percent); break;             // percent is 0..100 or undefined
    case 'completed':  console.log('on disk:', event.modelId); break;
    case 'failed':     console.error(event.error.message); break;
    case 'started': case 'verifying': case 'cancelled': break;
  }
}
```

Every event carries `operationId` and a monotonic `sequence`. A failed download reports a terminal `failed` event and then ends the iteration normally; it does **not** throw, so a `catch` around the loop will not see it. Treat `failed` and `cancelled` as distinct from `completed`, or a dead transfer will look like a downloaded model.

The Web `progress` event carries only the two byte counts: there is no `bytesPerSecond` or `etaSeconds` field (Swift and Kotlin get those from the C++ orchestrator), so derive a smoothed rate in the UI if you need one.

### Load, unload, delete

```typescript
const loaded = await RunAnywhere.models.load('lfm2-350m-q4_k_m', {
  accelerator: 'auto',                            // 'auto' | 'cpu' | 'gpu'; 'npu' throws on Web
  backendPreferences: [{ backend: 'llamaCpp' }],  // ranked; `required: true` fails instead of falling back
  forceReload: false,
});

// LoadedModel: id, category, requestedBackend?, actualBackend, actualDevice,
// runtimeVersion?, abiVersion?, fallbackReason?
await loaded.close();    // same residency as models.unload(id); idempotent

await RunAnywhere.models.unload('lfm2-350m-q4_k_m');
await RunAnywhere.models.unloadAll(ModelCategory.MODEL_CATEGORY_LANGUAGE); // omit for everything
await RunAnywhere.models.delete('lfm2-350m-q4_k_m');     // removes the files
await RunAnywhere.models.unregister('lfm2-350m-q4_k_m'); // catalog entry only
```

`LoadOptions.contextLength` and `LoadOptions.threads` throw: the IDL's `ModelLoadRequest` has no field for them, so set thread counts on the backend `register()` call instead. `accelerator: 'npu'` throws `unsupportedCapability`. There is no `coexist` option. `unregister` throws if the model is still loaded or still has local artifacts.

Generation verbs resolve their own model. Passing `options.model` downloads and loads that model if it is absent; with no `options.model` and nothing resident for the category, the call throws `notInitialized` rather than picking one for you.

### State and listing

```typescript
const state = await RunAnywhere.models.state();
state.loaded;              // Partial<Record<ModelCategory, ModelInfo>>
state.storageUsedBytes;    // from navigator.storage.estimate()
state.storageFreeBytes;

RunAnywhere.models.list();                              // ModelInfo[], synchronous
RunAnywhere.models.list({ downloadedOnly: true });
RunAnywhere.models.list({ category: ModelCategory.MODEL_CATEGORY_LANGUAGE });
RunAnywhere.models.get('lfm2-350m-q4_k_m');             // ModelInfo | null
```

`ModelFilter`: `category?`, `framework?`, `format?`, `downloadedOnly?`, `availableOnly?`, `maxSizeBytes?`, `search?`.

## Text generation

```typescript
const result = await RunAnywhere.llm.generate('Write a haiku about local AI.', {
  maxOutputTokens: 256, temperature: 0.7, topP: 0.9, topK: 40,
});

result.text;
result.thinkingText;    // string | undefined
result.toolCalls;       // ToolCall[]
result.finishReason;    // 'stop' | 'length' | 'toolCalls' | 'cancelled' | 'contentFilter' | 'unknown'
result.inputTokens; result.outputTokens; result.timeToFirstTokenMs; result.tokensPerSecond;
result.actualBackend; result.actualDevice;

// `generate` also accepts a chat transcript: the last non-system message is the
// turn to answer, and a `system` message becomes the system prompt.
await RunAnywhere.llm.generate([
  { role: 'system', content: 'You are terse.' },
  { role: 'user', content: 'What is on-device inference?' },
  { role: 'assistant', content: 'Running the model locally.' },
  { role: 'user', content: 'Why does it help privacy?' },
], { conversationId: 'thread-42' });
```

`LlmOptions`: `model?`, `maxOutputTokens?`, `temperature?`, `topP?`, `topK?`, `minP?`, `frequencyPenalty?`, `presencePenalty?`, `repetitionPenalty?`, `seed?`, `stopSequences?`, `systemPrompt?`, `reasoning?`, `tools?`, `toolChoice?`, `maxToolCalls?`, `autoExecute?` (defaults to `true`), `conversationId?` (a stable id for backends that keep a prompt cache). `ReasoningOptions` is `{ mode?: 'on' | 'off'; includeInOutput?: boolean; pattern?: string }`. Defaults come from the IDL-generated convenience helpers, not from literals in the TypeScript.

### Streaming

`generateStream` returns `AsyncIterable<GenerationEvent>`. There is no `cancel()` handle and no result promise: abandoning the iterator is the cancellation contract, and the metrics arrive on the terminal `completed` event.

```typescript
const events = RunAnywhere.llm.generateStream(prompt, {
  maxOutputTokens: 512,
  reasoning: { mode: 'on', includeInOutput: true },
});
const iterator = events[Symbol.asyncIterator]();
const cancel = () => void iterator.return?.();

let answer = '';
let thinking = '';
for (let step = await iterator.next(); !step.done; step = await iterator.next()) {
  const event = step.value;
  switch (event.type) {
    case 'started':            break;                       // { requestId }
    case 'textDelta':          answer += event.text;   break;
    case 'reasoningDelta':     thinking += event.text; break;
    case 'toolCallAdded':      /* event.call */        break;
    case 'toolArgumentsDone':  /* event.arguments */    break;
    case 'usage':              /* event.usage */        break;
    case 'completed':
      console.log(event.result.tokensPerSecond, event.result.timeToFirstTokenMs);
      break;
    case 'failed':
      console.error(event.error.message, event.partial?.text);
      break;
  }
}
```

The stream never fabricates a successful `completed`. An in-flight failure arrives as `failed`; a stream that ends with no terminal event simply stops, so treat "no `completed`" as an incomplete result rather than success.

## Structured output and tool calling

### Structured output

```typescript
const structured = await RunAnywhere.llm.generateStructured(
  'Generate a profile for someone who likes coding.',
  // JsonSchema = { json: string; parse?: (text: string) => unknown }
  { json: JSON.stringify({
      type: 'object',
      properties: { name: { type: 'string' }, age: { type: 'number' } },
      required: ['name', 'age'],
    }) },
  'validationOnly',   // 'validationOnly' (default) | 'repair'; 'constrained' throws on Web
  { maxOutputTokens: 256 },
);

structured.value;   // parsed value, typed `unknown`
structured.raw;     // raw model text
structured.valid;   // boolean
structured.mode;
```

`mode: 'constrained'` throws `unsupportedCapability`: the Web SDK has no grammar-constrained decoding hook.

### Tool calling

Register an executor once; `llm.generate` then runs the call loop automatically whenever tools are registered or passed in `options.tools`, and returns `toolCalls[]` with `finishReason: 'toolCalls'`.

```typescript
import type { ToolDefinition } from '@runanywhere/web';

// ToolDefinition.parameters is one JSON-Schema-object string (OpenAI `parameters`
// / Anthropic `input_schema` / MCP `inputSchema` shape), not a structured array.
const getWeather: ToolDefinition = {
  name: 'get_weather',
  description: 'Gets the current weather for a given location',
  parameters: JSON.stringify({
    type: 'object',
    properties: { location: { type: 'string', description: 'City name' } },
    required: ['location'],
  }),
  category: 'Utility',
};

// Executors receive parsed args as Record<string, ToolValue> and return the same shape.
RunAnywhere.llm.tools.register(getWeather, async (args) => ({
  summary: { stringValue: await lookupWeather(args.location?.stringValue ?? 'San Francisco') },
}));

RunAnywhere.llm.tools.list();                     // ToolDefinition[]
RunAnywhere.llm.tools.unregister('get_weather');
```

`ToolValue` is a oneof-style wrapper: `{ stringValue }`, `{ numberValue }`, `{ boolValue }`. Set `toolChoice: { kind: 'none' }` to suppress the loop for one call; other kinds are `{ kind: 'auto' }`, `{ kind: 'required' }`, and `{ kind: 'forced'; name }`. Set `autoExecute: false` to receive the parsed call instead of having the SDK run it. Tool calls run one at a time; `capabilities().tools.parallel` is `false`.

## VLM

Vision runs through `RunAnywhere.vlm`. Workers are internal to `LlamaCPP.register()`: there is no worker bootstrap, no `setVLMLoader`, and no bridge for the app to wire. Load any multimodal model (`ModelCategory.MODEL_CATEGORY_MULTIMODAL`) and call the verb.

```typescript
import { RunAnywhere } from '@runanywhere/web';
import { VideoCapture } from '@runanywhere/web/browser';

// Still image from a picked file.
const image = await RunAnywhere.ImageInput.blob(pickedFile);
const answer = await RunAnywhere.vlm.generate(image, 'What is in this photo?');
console.log(answer.text);

// Live camera frames.
const camera = new VideoCapture({ facingMode: 'environment', idealWidth: 640, idealHeight: 480 });
await camera.start();
camera.isCapturing;                       // boolean

const frame = camera.captureFrame(512);   // maxDimension, default 512; CapturedFrame | null
if (frame) {
  const input = RunAnywhere.ImageInput.rawRgb(frame.rgbPixels, frame.width, frame.height);
  const events = RunAnywhere.vlm.generateStream(input, 'Briefly describe what you see.', {
    maxOutputTokens: 200, temperature: 0.7, topP: 0.9, topK: 40,
  });
  for await (const event of events) {
    if (event.type === 'textDelta') append(event.text);
    else if (event.type === 'completed') console.log(event.result.tokensPerSecond);
    else if (event.type === 'failed') console.error(event.error.message);
  }
}

camera.stop();
```

`CapturedFrame` is `{ rgbPixels: Uint8Array; width: number; height: number }` in packed RGB byte order with no alpha. `VideoCaptureConfig` is `{ facingMode?: 'user' | 'environment'; idealWidth?: number; idealHeight?: number }`, defaulting to the back camera at 640x480. `vlm.generate` and `vlm.generateStream` take `LlmOptions`, the same option bag as text generation, and both the `multimodal` and `vision` catalog categories resolve to the one VLM component.

Image payload constructors:

```typescript
RunAnywhere.ImageInput.bytes(data, 'image/png');     // encoded JPEG/PNG/WebP bytes
RunAnywhere.ImageInput.base64(value, 'image/jpeg');  // with or without a data-URL prefix
RunAnywhere.ImageInput.rawRgb(data, width, height);
RunAnywhere.ImageInput.rawRgba(data, width, height);
RunAnywhere.ImageInput.file(pathInsideWasmFs);
await RunAnywhere.ImageInput.blob(fileOrBlob);
await RunAnywhere.ImageInput.element(imgOrCanvasOrBitmap);
```

## STT

### Batch

```typescript
const audio = RunAnywhere.AudioInput.float32(samples);        // Float32Array in [-1, 1]
const transcription = await RunAnywhere.stt.transcribe(audio, {
  language: 'en',        // BCP-47; unset auto-detects
  punctuation: true,
  wordTimestamps: true,  // also: diarization?, maxSpeakers?
});

transcription.text; transcription.language; transcription.confidence; transcription.durationMs;
transcription.words;   // Word[]: { text, startMs, endMs, confidence, speakerId? }
```

Audio payload constructors (default sample rate 16000 Hz, default 1 channel):

```typescript
RunAnywhere.AudioInput.float32(samples, 16000, 1);
RunAnywhere.AudioInput.pcm16(bytes, 16000, 1);        // signed 16-bit little-endian
RunAnywhere.AudioInput.wav(bytes, 16000, 1);          // RIFF/WAVE container, decoded on demand
await RunAnywhere.AudioInput.file(pickedFile, 16000); // decodes through Web Audio to mono Float32
```

A `container` payload such as `wav` is decoded through the browser's own decoder before it reaches the model, never reinterpreted as raw PCM.

### Live stream

`stt.openStream(format, options?)` is the push API. Container encodings are rejected: live streams take raw PCM only.

```typescript
const stream = await RunAnywhere.stt.openStream({ encoding: 'pcmS16Le', sampleRate: 16000 });

void (async () => {
  // started | speechStarted | partial | transcriptFinal | speechEnded | usage |
  // completed | failed | cancelled
  for await (const event of stream.events) {
    if (event.type === 'partial') render(event.alternatives[0]?.text, { partial: true });
    else if (event.type === 'transcriptFinal') render(event.segment.text, { partial: false });
    else if (event.type === 'failed') console.error(event.error.message);
  }
})();

stream.pushFrame({ samples: pcmBytes, sampleCount, timestampMs });
stream.flush();    // ask for a preview of the audio pushed so far
stream.finish();   // no more audio: the backend produces the final transcript
await stream.close();
```

`AudioFormatSpec` is `{ encoding: 'pcmS16Le' | 'pcmF32Le' | 'container'; sampleRate: number; channels?: number; container?: 'pcm' | 'wav' | 'mp3' | 'opus' | 'flac' | 'm4a' }`. Partials on Web are honest re-decodes: the speech WASM exports no incremental push ABI, so the session re-runs the pass over everything captured so far while the microphone is open. Previews need at least 1.2 s of audio and roughly 0.7 s of new audio between passes, only one runs at a time, and the pass at `finish()` is the only one that produces `transcriptFinal`.

`stt.transcribeStream(chunks, options?)` still exists as a deprecated adapter over `openStream` for callers that already have an `AsyncIterable<AudioInput>`; every chunk must share one format or it throws. `await RunAnywhere.stt.state()` reports `{ isReady, modelId?, supportsStreaming, languages }`.

## TTS

```typescript
const audio = await RunAnywhere.tts.synthesize('Hello from on-device AI.', {
  voice: 'en_US-lessac', speed: 1.0, pitch: 1.0,
  format: 'pcm16',      // 'pcm' | 'pcm16' | 'wav'
  sampleRate: 22050,
});
audio.data; audio.sampleRate; audio.format; audio.durationMs;   // data is a Uint8Array

for await (const chunk of RunAnywhere.tts.synthesizeStream(longText)) {
  chunk.data; chunk.index; chunk.isFinal;
}
```

`speak` synthesizes and plays through the device speakers, returning a handle immediately. Synthesis and playback failures land on `handle.error` instead of throwing.

```typescript
const handle = await RunAnywhere.tts.speak(text, { speed: 1.2 });
await handle.waitForPlayout();
if (handle.error) console.error(handle.error.message);
else console.log(handle.interrupted ? 'stopped' : 'finished');

await handle.interrupt();     // stop playback and in-flight synthesis
RunAnywhere.tts.voices();     // Promise<Voice[]>: { id, name, language }
```

`tts.stop()` exists but is deprecated: it interrupts the most recently created handle. Prefer the handle. Playback goes through the SDK's shared Web Audio path, so `'wav'` output cannot be played by `speak` (there is no container decoder on that path); use `'pcm'` or `'pcm16'` when you want audible output.

## VAD

```typescript
const result = await RunAnywhere.vad.detect(RunAnywhere.AudioInput.float32(samples), {
  activationThreshold: 0.5, minSpeechMs: 250, minSilenceMs: 500, prefixPaddingMs: 300,
});
result.isSpeech; result.probability;
result.segments;    // Segment[]: { startMs, endMs }
```

```typescript
// Live: native VAD streaming requires 16000 Hz raw PCM. Other rates throw preflight.
const stream = await RunAnywhere.vad.openStream({ encoding: 'pcmS16Le', sampleRate: 16000 });

void (async () => {
  for await (const event of stream.events) {
    if (event.type === 'speechStarted') onSpeechStart(event.timestampMs);
    else if (event.type === 'speechEnded') onSpeechEnd(event.timestampMs);
    else if (event.type === 'activity') meter(event.probability, event.isSpeech);
    else if (event.type === 'failed') console.error(event.error.message);
  }
})();

stream.pushFrame({ samples: pcmBytes, sampleCount });
stream.finish();
await stream.close();
```

Every pushed frame is processed as it arrives, so `flush()` is a no-op on Web. `vad.detectStream(chunks, options?)` is the deprecated adapter over `openStream`.

## Voice session

One entry point owns download, load, VAD setup, and pipeline wiring. Nothing opens the microphone until `start()`.

```typescript
const session = await RunAnywhere.voice.createSession({
  stt: { id: 'sherpa-onnx-whisper-tiny.en' },
  llm: { id: 'lfm2-350m-q4_k_m' },
  tts: { id: 'vits-piper-en_US-lessac-medium', voice: 'en_US-lessac' },
  turnHandling: {
    endpointing: { minDelayMs: 700, maxDelayMs: 15_000 },
    interruption: { enabled: true, minDurationMs: 200 },
  },
  vad: { activationThreshold: 0.5 },
  generation: { maxOutputTokens: 256, temperature: 0.7 },
  downloadIfNeeded: true,   // default true; false requires the models to be resident already
});

// Subscribing never opens the microphone. VoiceEvent variants:
//   userTranscribed   { text, isFinal, requestId? }
//   agentStateChanged { state: 'listening' | 'thinking' | 'speaking' }
//   agentResponse     { text, speechId? }
//   speechStarted / speechEnded { speechId? }
//   error             { message, recoverable, source?, code? }
void (async () => {
  for await (const event of session.events) handleVoiceEvent(event);
})();

await session.start();          // opens the microphone, begins the turn loop
await session.say('Ready when you are.');   // returns a SpeechHandle
await session.interrupt();      // resolves once the cut reply and its playout settle
await session.close();          // releases the microphone and the pipeline
```

The session also cuts an audible reply on its own when the user speaks over it, publishing `speechStarted` as it does. Call `interrupt()` when the cut must not depend on clearing an acoustic threshold, such as a UI button or a timeout.

## Other capabilities on Web

### Embeddings and rerank

Embeddings are batch-first: one vector per input, in input order. Both resolve their model from the catalog and throw `notInitialized` when nothing suitable is resident.

```typescript
const vectors = await RunAnywhere.embeddings.embed(
  ['on-device inference', 'browser WASM'],
  { model: 'all-minilm-l6-v2', normalize: 'l2', pooling: 'mean' },  // normalize: 'none' | 'l2'
);
vectors[0].index; vectors[0].vector;   // input index; Float32Array

const ranked = await RunAnywhere.rerank.rerank('best local LLM', documents, 3);
ranked[0].index; ranked[0].relevanceScore;   // index points back into `documents`
```

Rerank needs a rerank model loaded through `models.load`, and on Web it runs on the main llama bridge rather than the backend worker.

### RAG

The Web RAG index is a process-wide singleton, so only one session can be open at a time; opening a second throws `invalidState`.

```typescript
const session = await RunAnywhere.rag.open(
  { id: 'all-minilm-l6-v2' },       // embedding model
  { id: 'lfm2-350m-q4_k_m' },       // answer model; omit for retrieval-only
  { topK: 5, chunkSize: 512, chunkOverlap: 64, similarityThreshold: 0.3 },
);

await session.ingest({ text: 'RunAnywhere runs models on device.', name: 'notes.txt' });
await session.ingest([await RunAnywhere.RagDocument.file(pickedTextFile)]);

const matches = await session.search('where do models run', 3);   // Match[]
const answer = await session.query('Where do the models run?', {
  retrieval: { topK: 3 },
  generation: { maxOutputTokens: 256 },
});
answer.answer; answer.sources;

// queryStream yields: retrieved { matches } | textDelta { text, kind } |
//                     completed { result } | failed { error }
for await (const event of session.queryStream('Summarize the corpus.')) { /* ... */ }

await session.stats();   // { documentCount, chunkCount, indexSizeBytes }
await session.clear();
await session.close();
```

`RagConfig.persistPath` is kept on the option bag for cross-SDK stability but has no effect: the Web index is in-memory only.

### LoRA

Register the adapter GGUF like any other model and download it, then apply. Applying an adapter that is registered but not downloaded throws `invalidConfiguration`.

```typescript
await RunAnywhere.lora.apply('abliterated-lora', 1.0);   // scale optional; omitted applies 1.0
const { applied } = await RunAnywhere.lora.list();       // [{ id, scale }]
await RunAnywhere.lora.remove('abliterated-lora');
await RunAnywhere.lora.removeAll();
```

### Persistent storage

Browser storage is a File System Access directory layered above OPFS; without a granted directory, models live in OPFS scoped to the origin.

```typescript
RunAnywhere.storage.isSupported;      // File System Access can grant a real directory
RunAnywhere.storage.isReady;          // a granted directory is writable now
RunAnywhere.storage.directoryName;    // string | null (null when running on OPFS)
RunAnywhere.storage.backend;          // 'fsAccess' | 'opfs' | 'memory'

await RunAnywhere.storage.chooseDirectory();  // requires a user gesture
await RunAnywhere.storage.restore();          // re-acquire after a reload
await RunAnywhere.storage.requestAccess();    // re-prompt when permission lapsed
await RunAnywhere.storage.refresh();          // reconcile the catalog against bytes on disk
await RunAnywhere.storage.clearCaches();
```

Call `storage.restore()` right after `initialize()` and `storage.refresh()` after registering the catalog, before the model picker renders, so rows do not seed as "Download" for models already on disk.

### SDK event breadcrumbs

`RunAnywhere.events` is an `AsyncIterable<SdkEvent>` yielding `{ type: 'ready' }`, `{ type: 'modelLoaded', id, category, actualBackend? }`, `{ type: 'modelUnloaded', id }`, and `{ type: 'error', message, recoverable, source?, code? }`.

### Not available on Web

- `RunAnywhere.segmentation`, `.diarization`, and `.images` (diffusion): the namespaces exist, but `runtime.modalities` reports `'unavailable'` because no browser WASM engine ships for them.
- `RunAnywhere.agents`, `.wakeword`, `.realtime`: not part of the v4 public API on any platform, and listed in `capabilities().unavailable`.
- `accelerator: 'npu'` and `generateStructured(mode: 'constrained')`: both throw `unsupportedCapability`.
- Node.js and server-side use: not supported. These packages target browser bundlers with WASM and OPFS.

`RunAnywhere.solutions` (prebuilt pipeline catalog) and `RunAnywhere.CUA` (stateless computer-use-agent scaffold, also exported as `CUA` and `CuaActionKind` from the package root) are Web-side extras; read `Public/Extensions/RunAnywhere+Solutions.ts` and `RunAnywhere+CUA.ts` before using them.

## Error handling

The single typed exception is `SDKException`, wrapping the generated proto error envelope. `SDKError` no longer exists.

```typescript
import { RunAnywhere, isSDKException, ProtoErrorCategory } from '@runanywhere/web';

try {
  await RunAnywhere.models.load(modelId);
} catch (error) {
  if (!isSDKException(error)) throw error;
  error.message;
  error.proto.category;   // ProtoErrorCategory
  error.proto.code;       // ProtoErrorCode
  error.proto.severity;   // ProtoErrorSeverity
  error.proto.component;  // 'sdk' | 'model' | 'storage' | 'network' | 'auth' | 'wasm' | ...
  if (error.proto.category === ProtoErrorCategory.ERROR_CATEGORY_IO) {
    // storage or download trouble
  }
}
```

Common throw sites and what they mean:

| Factory | Typical cause |
|---------|---------------|
| `backendNotAvailable` | No WASM backend exporting that modality's proto ABI is registered. Call `LlamaCPP.register()` or `ONNX.register()` first |
| `notInitialized` | No model resident for the capability and no `options.model` passed |
| `invalidConfiguration` | `models.register` with neither `url` nor `files`, an unknown model id, mixed audio formats in a chunk stream, or a container format on a live stream |
| `invalidState` | `unregister` on a loaded model, a second RAG session, or using a closed voice session |
| `unsupportedCapability` | `accelerator: 'npu'`, `generateStructured(mode: 'constrained')` |
| `processingFailed` | The native path returned no result |

Streaming failures are events, not throws: `GenerationEvent`, `TranscriptionEvent`, `VadEvent`, `RagEvent`, `ImageEvent`, and `DownloadEvent` all carry a `failed` variant with a `ProtoSDKError`. Handle both.

`SDKLogger` and `LogLevel` live on `@runanywhere/web/internal` and are documented as diagnostics only. There is no `debug` flag on `initialize()`.

## Example application

The canonical example lives in the monorepo at `examples/web/RunAnywhereAI` and demonstrates LLM (CPU and WebGPU), VLM, STT, TTS, VAD, voice agent, RAG, diarization, segmentation, benchmarks, and model management with the required COOP/COEP headers. Run it with `npm ci && npm run dev` from that directory; it serves on `http://localhost:3000`.

- Web SDK source: [sdk/runanywhere-web/](https://github.com/RunanywhereAI/runanywhere-sdks/tree/main/sdk/runanywhere-web)
- Example app: [examples/web/RunAnywhereAI/](https://github.com/RunanywhereAI/runanywhere-sdks/tree/main/examples/web/RunAnywhereAI)
- Discord: [discord.gg/N359FBbDVd](https://discord.gg/N359FBbDVd)

For desktop apps built on web technology, an Electron SDK now exists on the same commons proto ABI (`examples/electron` in the monorepo). It is not published to npm.

## Deprecated surface (works on published 0.20.10)

The npm packages at 0.20.10 predate PR #605 and expose flat verbs on `RunAnywhere` instead of the namespaces above. Those verbs still exist at HEAD as thin forwarders, marked deprecated and scheduled for deletion "the release after next". Use this table only to keep an existing 0.20.10 app running, and migrate to the namespace API when you upgrade.

| Deprecated verb (signature verified at HEAD) | Replacement |
|---|---|
| `RunAnywhere.isInitialized: boolean` | `RunAnywhere.isReady` |
| `RunAnywhere.generate(options: LlmOptions & { prompt: string }): Promise<GenerationResult>` | `RunAnywhere.llm.generate(prompt, options)` |
| `RunAnywhere.generateStream(options: LlmOptions & { prompt: string }): AsyncIterable<GenerationEvent>` | `RunAnywhere.llm.generateStream(prompt, options)` |
| `RunAnywhere.registerTool(tool: ToolDefinition, executor: ToolExecutor): void` | `RunAnywhere.llm.tools.register(tool, executor)` |
| `RunAnywhere.transcribe(audio: AudioInput, options?: SttOptions): Promise<Transcription>` | `RunAnywhere.stt.transcribe(audio, options)` |
| `RunAnywhere.transcribeStream(audio: AudioInput, options?: SttOptions)` | `RunAnywhere.stt.transcribeStream(chunks, options)`, which takes an async iterable |
| `RunAnywhere.synthesize(text: string, options?: TtsOptions): Promise<Audio>` | `RunAnywhere.tts.synthesize(text, options)` |
| `RunAnywhere.speak(text: string, options?: TtsOptions): Promise<void>` | `RunAnywhere.tts.speak(text, options)`, which returns a `SpeechHandle` |
| `RunAnywhere.stopSpeaking(): void`, `RunAnywhere.stopSynthesis(): void` | `handle.interrupt()` |
| `RunAnywhere.processImage(image: ImageInput, prompt: string, options?: LlmOptions)` | `RunAnywhere.vlm.generate(image, prompt, options)` |
| `RunAnywhere.processImageStream(image: ImageInput, prompt: string, options?: LlmOptions)` | `RunAnywhere.vlm.generateStream(image, prompt, options)` |
| `RunAnywhere.listModels(filter?: ModelFilter): ModelInfo[]` | `RunAnywhere.models.list(filter)` |
| `RunAnywhere.getModel(id: string): ModelInfo \| null` | `RunAnywhere.models.get(id)` |
| `RunAnywhere.loadModel(id: string): Promise<void>` | `RunAnywhere.models.load(id, options)`, which returns a `LoadedModel` |
| `RunAnywhere.unloadModel(category?: ModelCategory): Promise<void>` | `RunAnywhere.models.unloadAll(category)` |
| `RunAnywhere.deleteModel(id: string): Promise<void>` | `RunAnywhere.models.delete(id)` |
| `RunAnywhere.refreshModelRegistry(): Promise<number>` | `RunAnywhere.storage.refresh()` |
| `RunAnywhere.completeServicesInitialization(): Promise<void>` | No-op: `initialize()` now folds both phases |
| `RunAnywhere.shutdown(): Promise<void>` | `RunAnywhere.reset()` |
| `RunAnywhere.diffusion` | `RunAnywhere.images.*`, kept for `diffusion.availability()` probes |

### Known divergences on the 0.20.10 tarball

The signatures above are the HEAD forwarders. The published 0.20.10 build predates #605, so some option names and return shapes differ. Two divergences are documented in the repo's own pre-#605 material:

- `RunAnywhere.generateStream({ prompt, maxTokens, temperature })` resolved to an object with `.stream` (an async iterable of token strings) and `.result` (a promise), per the pre-#605 package docs and the 0.20.11 README, rather than yielding typed `GenerationEvent`s directly.
- The pre-#605 quick start passes `environment: SDKEnvironment.SDK_ENVIRONMENT_DEVELOPMENT` to `initialize()` and follows it with `await RunAnywhere.completeServicesInitialization()`. On the current line `environment` is the string `'development'` and the second call is a no-op.

Before writing against 0.20.10, read `node_modules/@runanywhere/web/dist/types/index.d.ts`. Do not assume either surface from this document alone.
