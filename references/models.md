# RunAnywhere Models Guide

How models get into a RunAnywhere app, what the current example-app catalogs seed, and how to size a model for a device.

Everything below is transcribed from the SDK monorepo at the v0.20.14 line: the example catalogs under `examples/`, the public registration API, and `idl/model_types.proto`.

## The SDK ships no model catalog

There is no built-in model list. The SDK owns the entry *shape* (`ModelRegistration`) and the registration verb (`RunAnywhere.models.register`); the **app** owns which models it offers. Two apps can ship different model lists against one SDK build.

The example apps are the canonical seeds. Read them before inventing your own list:

| Platform | Catalog file |
|----------|--------------|
| iOS / macOS | `examples/ios/RunAnywhereAI/RunAnywhereAI/Core/Services/ModelCatalogBootstrap.swift` |
| Android | `examples/android/RunAnywhereAI/app/src/main/java/com/runanywhere/runanywhereai/data/ModelCatalog.kt` |
| Web | `examples/web/RunAnywhereAI/src/services/model-catalog.ts` |
| React Native | `examples/react-native/RunAnywhereAI/src/services/ModelCatalogBootstrap.ts` |
| Flutter | `examples/flutter/RunAnywhereAI/lib/core/services/model_catalog_bootstrap.dart` |
| Electron | `examples/electron/RunAnywhereAI/model-catalog.js` |

Registration is metadata only, no bytes are fetched. It is safe to re-run on every cold launch: commons merges runtime fields on re-registration. Callers can also pass a Hugging Face repo id, a direct URL, or a local path at load time, so an app that registers nothing still resolves those.

## Registration shapes

Four shapes cover every model in every catalog.

### 1. Single-file URL

A direct `/resolve/` link to one GGUF or ONNX file.

```swift
try await RunAnywhere.models.register(
    .url(
        "https://huggingface.co/LiquidAI/LFM2-350M-GGUF/resolve/main/LFM2-350M-Q4_K_M.gguf",
        name: "LiquidAI LFM2 350M Q4_K_M",
        framework: .llamaCpp,
        category: .language,
        id: "lfm2-350m-q4_k_m",
        memoryRequirementBytes: 250_000_000
    )
)
```

On the Swift URL path there is no download-size parameter: commons registers the entry with a zero download size and the download planner probes the server's Content-Length for the expected size. `RunAnywhere+Storage.swift` deliberately never lets the RAM requirement stand in for the download size, so `memoryRequirementBytes` feeds compatibility gating, not download verification.

### 2. Archive

For `.tar.gz` / `.zip` bundles whose on-disk layout the URL cannot imply. Pass both the archive type and the structure.

```swift
try await RunAnywhere.models.register(
    .archive(
        "https://github.com/RunanywhereAI/sherpa-onnx/releases/download/runanywhere-models-v1/sherpa-onnx-whisper-tiny.en.tar.gz",
        structure: .nestedDirectory,
        name: "Sherpa Whisper Tiny (ONNX)",
        framework: .sherpa,
        category: .speechRecognition,
        archiveType: .tarGz,
        id: "sherpa-onnx-whisper-tiny.en",
        memoryRequirementBytes: 75_000_000
    )
)
```

`ArchiveType`: `.zip`, `.tarBz2`, `.tarGz`, `.tarXz`. `ArchiveStructure`: `.singleFileNested`, `.directoryBased`, `.nestedDirectory`, `.unknown`.

### 3. Multi-file

For anything with sidecars: a VLM (primary GGUF plus `mmproj` projector), a sherpa transducer (encoder / decoder / joiner / tokens), an MLX repo (weights plus config plus tokenizer), an ONNX embedder (model plus vocab).

```typescript
RunAnywhere.models.register({
  id: 'lfm2-vl-450m-q8_0',
  name: 'LFM2-VL 450M',
  framework: InferenceFramework.INFERENCE_FRAMEWORK_LLAMA_CPP,
  category: ModelCategory.MODEL_CATEGORY_MULTIMODAL,
  format: ModelFormat.MODEL_FORMAT_GGUF,
  memoryRequiredBytes: 650_000_000,
  files: [
    {
      url: 'https://huggingface.co/runanywhere/LFM2-VL-450M-GGUF/resolve/main/LFM2-VL-450M-Q8_0.gguf',
      filename: 'LFM2-VL-450M-Q8_0.gguf',
      role: 'primary',
      sizeBytes: 379_215_264,
    },
    {
      url: 'https://huggingface.co/runanywhere/LFM2-VL-450M-GGUF/resolve/main/mmproj-LFM2-VL-450M-Q8_0.gguf',
      filename: 'mmproj-LFM2-VL-450M-Q8_0.gguf',
      role: 'projector',
      sizeBytes: 103_890_016,
    },
  ],
});
```

Web file roles: `'primary'`, `'companion'`, `'projector'`, `'tokenizer'`, `'config'`, `'vocabulary'`, `'merges'`, `'labels'`. Leaving `role` unset lets commons classify by filename. `isRequired` defaults to `true`.

Swift uses `RAModelFileDescriptor(url:filename:isRequired:)` with settable `role`, `sizeBytes`, and `checksumSha256`, and can derive the role instead of hardcoding it:

```swift
descriptor.role = RunAnywhere.inferModelFileRole(filename: file.filename, modality: modality)
```

### 4. Hugging Face folder ref

`hf.co/<org>/<repo>/<subfolder>` (last segment has **no extension**) registers every file under that folder with nested paths preserved. This is the only correct form for:

- MLX repos that ship one precision per subfolder (`hf.co/LiquidAI/LFM2.5-2.6B-MLX/4bit`)
- Core ML `.mlpackage` bundles, which are directories, not files (`hf.co/runanywhere/LFM2.5-2.6B_ANE/lut8_g32_c6`)

Do not "fix" a folder ref into a `/resolve/` file URL. That degrades to a single-file download and the model fails to load because config and tokenizer are missing. A plain repo URL with no subfolder also works when the author publishes one precision at the repo root (`https://huggingface.co/LiquidAI/LFM2.5-230M-MLX-4bit`).

For a folder ref, commons prefers the resolver's live folder total over any caller-declared download size and stamps it as the expected download size, so the 80% size floor compares against the true total.

### Registration fields

| Field (Swift / Web) | Meaning |
|---------------------|---------|
| `id` | Stable catalog key. Keep it identical across platforms. |
| `name` | Display label. |
| `framework` | `InferenceFramework` value that will execute the model. |
| `category` | `ModelCategory`. Swift calls the parameter `category`; some example helpers name their local argument `modality`. |
| `memoryRequirementBytes` / `memoryRequiredBytes` | Peak resident memory. Drives compatibility gates. |
| `downloadSizeBytes` / `sizeBytes` | Explicit transfer size when it differs from memory. |
| `contextLength` | Max context; required for NPU bundles whose manifest caps it. |
| `supportsThinking` | Model emits reasoning content and honors a thinking toggle. |
| `supportsLora` | Model can host a LoRA adapter. |
| `cuaProfile` | Computer-Use-Agent profile id, e.g. `RunAnywhere.CUA.faraProfile`. |

`register` throws when neither `url` nor `files` is supplied.

## Catalog hygiene the example apps enforce

These rules are stated in the catalog sources and are worth copying.

1. **One quantization per model.** When two rows are the same model at different quants, keep the smallest. Two quants of one 350M model differ only in bytes (229 MB vs 379 MB); the second row costs a picker slot and a decision without adding a capability.
2. **Pin immutable Hugging Face revisions** for anything whose `main` can be re-exported. Example: `.../bartowski/Nemotron-Mini-4B-Instruct-GGUF/resolve/fb49cde090c86092d89905bea2ffc41c23c2615e/...`. SegFormer is pinned because its `main` has been re-exported with different opset and IO names, and commons reads the graph's output names.
3. **Declare exact LFS byte counts.** They feed the post-finalize size guard (`validate_downloaded_sizes`, floor at 80% of expected). Silero VAD is the cautionary case: a declared 5 MB against a real 2,327,524 B artifact tripped the guard on a valid download.
4. **Add `checksumSHA256`** on artifacts you re-host, as the Parakeet CTC bundle does.
5. **Group rows by framework x modality, then by family, smallest first.** Every platform catalog uses the same order so cross-platform drift is visible in review.

## Frameworks and quantizations

`InferenceFramework` values used by the current catalogs:

| Value | Used for |
|-------|----------|
| `INFERENCE_FRAMEWORK_LLAMA_CPP` | GGUF LLMs and VLMs on every platform |
| `INFERENCE_FRAMEWORK_MLX` | Apple Silicon safetensors repos (LLM, VLM, ASR, TTS, embedding) |
| `INFERENCE_FRAMEWORK_COREML` | Apple Neural Engine bundles via the NeuRT engine |
| `INFERENCE_FRAMEWORK_ONNX` | Silero VAD, MiniLM embeddings, Sortformer, SegFormer |
| `INFERENCE_FRAMEWORK_SHERPA` | sherpa-onnx STT and Piper VITS TTS |
| `INFERENCE_FRAMEWORK_QHEXRT` | Qualcomm Hexagon NPU bundles (Android only) |

Swift exposes these through `public typealias InferenceFramework = RAInferenceFramework` with cases `.llamaCpp`, `.onnx`, `.mlx`, `.coreml`, `.sherpa`, `.qhexrt`. TypeScript, Kotlin, and Dart import the generated proto enum.

Quantizations actually shipped:

| Quant | Where | Notes |
|-------|-------|-------|
| `Q4_K_M` | llama.cpp | Catalog standard. Preferred over the fractionally smaller `Q4_0` because K-quant mixed precision on attention and embedding tensors is worth the few MB. |
| `Q6_K` | llama.cpp | Qwen 2.5 0.5B Instruct, the LoRA base model. |
| `Q8_0` | llama.cpp | SmolLM2 360M, SmolVLM/SmolVLM2, LFM2-VL, and every `mmproj` projector. |
| `Q1_0` | llama.cpp | PrismML Bonsai 1.125-bit. Requires the PrismML llama.cpp fork pinned in `sdk/runanywhere-commons/VERSIONS`; stock upstream cannot load it. |
| MLX 4/5/6/8-bit | MLX | Per-repo precision, often in a precision subfolder. |
| MLX 1-bit / 2-bit ternary | MLX | Bonsai and Ternary-Bonsai. 1-bit needs the PrismML mlx-swift fork. |
| Core ML `int8` / `lut8_g32_c6` | NeuRT | Weight-only 8-bit; the chunk-count suffix is load-bearing, not cosmetic. |
| QNN context | QHexRT | Prebuilt Hexagon bundles, arch folder resolved on device. |

No catalog contains a `Q5_0` or `Q5_K_M` row.

## LLM roster (text generation)

Declared byte values below are the ones seeded in the catalogs. Where a row shows only one number it is the value the catalog declares for both transfer and memory on the URL path.

### LFM2 and LFM2.5 (Liquid AI)

| ID | Artifact | Bytes |
|----|----------|-------|
| `lfm2.5-230m-q4_k_m` | `LiquidAI/LFM2.5-230M-GGUF` / `LFM2.5-230M-Q4_K_M.gguf` | 153,406,304 file, 190 MB memory |
| `lfm2-350m-q4_k_m` | `LiquidAI/LFM2-350M-GGUF` / `LFM2-350M-Q4_K_M.gguf` | 229,309,376 file, 250-300 MB memory |
| `lfm2.5-1.2b-instruct-q4_k_m` | `LiquidAI/LFM2.5-1.2B-Instruct-GGUF` / `LFM2.5-1.2B-Instruct-Q4_K_M.gguf` | 900 MB memory |
| `lfm2-1.2b-tool-q4_k_m` | `LiquidAI/LFM2-1.2B-Tool-GGUF` / `LFM2-1.2B-Tool-Q4_K_M.gguf` | 800 MB memory |
| `lfm2-1.2b-tool-q8_0` | same repo, `LFM2-1.2B-Tool-Q8_0.gguf` | 1.4 GB memory |
| `lfm2.5-2.6b-q4-k-m` | `LiquidAI/LFM2.5-2.6B-GGUF` / `LFM2.5-2.6B-Q4_K_M.gguf` | 1,674,575,872, `supportsThinking` |

`lfm2.5-230m-q4_k_m` is the smallest llama.cpp LLM in the web catalog. `lfm2-1.2b-tool-*` remains the tool-calling recommendation. Electron additionally ships `LFM2.5-1.2B-Thinking-GGUF`.

### Qwen (Alibaba)

| ID | Artifact | Notes |
|----|----------|-------|
| `qwen2.5-0.5b-instruct-q6_k` | `Qwen/Qwen2.5-0.5B-Instruct-GGUF` / `qwen2.5-0.5b-instruct-q6_k.gguf` | 650,379,104 B, `supportsLora: true`, base model of the seeded adapter |
| `qwen2.5-1.5b-instruct-q4_k_m` | `Qwen/Qwen2.5-1.5B-Instruct-GGUF` / `qwen2.5-1.5b-instruct-q4_k_m.gguf` | 2.5 GB memory, native only |
| `qwen3-0.6b-q4_k_m` | `unsloth/Qwen3-0.6B-GGUF` / `Qwen3-0.6B-Q4_K_M.gguf` | 396,705,472 B, `supportsThinking` |
| `qwen3.5-0.8b-q4_k_m` | `unsloth/Qwen3.5-0.8B-GGUF` / `Qwen3.5-0.8B-Q4_K_M.gguf` | 620 MB memory, `supportsThinking` |
| `qwen3-1.7b-q4_k_m` | `unsloth/Qwen3-1.7B-GGUF` / `Qwen3-1.7B-Q4_K_M.gguf` | 1.2 GB memory, native only |
| `qwen3-4b-q4_k_m` | `unsloth/Qwen3-4B-GGUF` / `Qwen3-4B-Q4_K_M.gguf` | 2,497,281,312 B, `supportsThinking` |

Use `unsloth`, not `bartowski`, for the Qwen3 family: the bartowski repos prefix artifacts with the org (`Qwen_Qwen3.5-0.8B-Q4_K_M.gguf`), so the plain filename 404s.

### SmolLM2 (HuggingFaceTB)

| ID | Artifact |
|----|----------|
| `smollm2-360m-q8_0` (web) | `HuggingFaceTB/SmolLM2-360M-Instruct-GGUF` / `smollm2-360m-instruct-q8_0.gguf`, 386,404,992 B |
| `smollm2-360m-q8_0` (iOS, Android, RN, Flutter) | `prithivMLmods/SmolLM2-360M-GGUF` / `SmolLM2-360M.Q8_0.gguf`, 386,404,416 B |

Prefer the Instruct artifact. The web catalog switched to it because the historical base-model URL cannot reliably follow chat instructions.

### Llama, Mistral, Ministral, Phi

| ID | Artifact | Notes |
|----|----------|-------|
| `llama-3.2-3b-instruct-q4_k_m` | `bartowski/Llama-3.2-3B-Instruct-GGUF` / `Llama-3.2-3B-Instruct-Q4_K_M.gguf` | Labeled "Tool Calling", 2 GB memory |
| `llama-2-7b-chat-q4_k_m` | `TheBloke/Llama-2-7B-Chat-GGUF` / `llama-2-7b-chat.Q4_K_M.gguf` | 4 GB memory, native only |
| `mistral-7b-instruct-q4_k_m` | `TheBloke/Mistral-7B-Instruct-v0.1-GGUF` / `mistral-7b-instruct-v0.1.Q4_K_M.gguf` | 4 GB memory, native only |

There is no Llama 3.2 **1B** GGUF row in any catalog. Llama 3.2 1B survives only as MLX 4-bit (`mlx-llama-3.2-1b-instruct-4bit`) and as an Android HNPU bundle. Electron replaces Mistral 7B with `mistralai/Ministral-3-3B-Instruct-2512-GGUF` and adds `unsloth/Phi-4-mini-instruct-GGUF`.

### NVIDIA Nemotron

| ID | Artifact |
|----|----------|
| `nemotron-mini-4b-instruct-q4_k_m` | `bartowski/Nemotron-Mini-4B-Instruct-GGUF` at revision `fb49cde090c86092d89905bea2ffc41c23c2615e`, 2,697,387,072 B |

Needs the pinned llama.cpp fork, which carries native `nemotron` architecture support. Listed but gated in the web catalog: its download plus runtime footprint exceeds the WASM32 address space. Electron adds `nvidia/NVIDIA-Nemotron-3-Nano-4B-GGUF` under the NVIDIA Open Model License.

### PrismML Bonsai (1-bit)

| ID | Artifact | Bytes |
|----|----------|-------|
| `bonsai-1.7b-q1_0` | `prism-ml/Bonsai-1.7B-gguf` / `Bonsai-1.7B-Q1_0.gguf` | 248,302,272 |
| `bonsai-4b-q1_0` | `prism-ml/Bonsai-4B-gguf` / `Bonsai-4B-Q1_0.gguf` | 572,270,624 |
| `bonsai-8b-q1_0` | `prism-ml/Bonsai-8B-gguf` / `Bonsai-8B-Q1_0.gguf` | 1,158,654,496 |
| `bonsai-27b-q1_0` | `prism-ml/Bonsai-27B-gguf` / `Bonsai-27B-Q1_0.gguf` | 3,803,452,480 |

All four set `supportsThinking`. All four need the PrismML llama.cpp fork. The 27B row is gated on web (see the memory section). Ternary-Bonsai GGUF is deliberately **not** registered: the pinned fork rejects it with "invalid ggml type 142". Ternary-Bonsai MLX works.

### MLX (Apple Silicon, registered only when the MLX runtime is linked)

`mlx-qwen3-0.6b-4bit`, `mlx-qwen3.5-0.8b-mlx-4bit`, `mlx-qwen3-4b-4bit`, `mlx-llama-3.2-1b-instruct-4bit`, `mlx-lfm2-350m`, `mlx-lfm2.5-230m-4bit`, `mlx-lfm2.5-1.2b-instruct-4bit`, `lfm2.5-2.6b-mlx-4bit`, `mlx-nemotron-mini-4b-instruct-4bit`, `mlx-llama-3.1-nemotron-nano-8b-v1-4bit`, `mlx-bonsai-{1.7b,4b,8b,27b}-1bit`, `mlx-ternary-bonsai-{1.7b,4b,8b,27b}-2bit`.

Most are plain repo or folder refs. The two Nemotron conversions are explicit multi-file registrations pinned to a reviewed revision with exact per-file byte counts, because the loader reads `config.json`, `tokenizer.json`, and every root-level shard.

MLX Gemma 4 (E2B/E4B) is deliberately absent: mlx-swift-lm unconditionally loads `self_attn.k_norm.weight`, which those checkpoints omit on some layers, so they download fully and then fail. The GGUF Gemma 4 variants load fine.

### Apple Neural Engine (NeuRT, `framework: .coreml`)

| ID | Folder ref | Memory |
|----|-----------|--------|
| `lfm2.5-230m-ane` | `hf.co/runanywhere/LFM2.5-230M_ANE/int8` | 520,000,000 |
| `lfm2.5-350m-ane` | `hf.co/runanywhere/LFM2.5-350M_ANE/int8` | 660,000,000 |
| `lfm2.5-2.6b-ane` | `hf.co/runanywhere/LFM2.5-2.6B_ANE/lut8_g32_c6` | 3,450,000,000, `supportsThinking` |

Repo casing is exact on purpose: the HF tree API answers 200 for `LFM2.5-2.6B_ANE` and 307 for the lowercase spelling. `int8` and `lut8_g32_c6` are precision sibling directories chosen by the catalog, not probed at runtime; point at `fp16/` to A/B the reference bundle.

LFM2.5-2.6B is registered three times on purpose (`lfm2.5-2.6b-q4-k-m` on CPU, `lfm2.5-2.6b-mlx-4bit` on GPU, `lfm2.5-2.6b-ane` on the Neural Engine) so one model can be compared across all three accelerators on identical hardware.

### Qualcomm Hexagon NPU (Android only)

`ModelCatalog.npuCatalog` seeds QHexRT bundles by manifest URL, for example `https://huggingface.co/runanywhere/lfm2_5_2_6b_HNPU/lfm2-5-2.6b.json`. These rows carry a mandatory `contextLength` that must match the bundle manifest's `max_ctx` (512 for LFM2.5-2.6B and Llama 3.2 1B). Without it, generation overruns the KV ring and decode fails with `rc=-130`. The arch segment (`v75`/`v79`/`v81`) is omitted so native code can resolve the device's own folder.

## VLM roster

Every VLM is two GGUF files: the language model plus an `mmproj` vision projector. VLM now ships on **all** platforms (iOS, Android, web, React Native, Flutter, Electron), not just iOS and web.

| ID | Repo | Files | Memory |
|----|------|-------|--------|
| `smolvlm2-256m-video-instruct-q8_0` | `ggml-org/SmolVLM2-256M-Video-Instruct-GGUF` | `SmolVLM2-256M-Video-Instruct-Q8_0.gguf` + `mmproj-...-Q8_0.gguf` | 420-450 MB |
| `smolvlm2-500m-video-instruct-q8_0` | `ggml-org/SmolVLM2-500M-Video-Instruct-GGUF` | same pattern | 800 MB |
| `smolvlm-500m-instruct-q8_0` | archive on iOS/Android/RN/Flutter, `runanywhere/SmolVLM-500M-Instruct-GGUF` on web | `.tar.gz` (`directoryBased`) or primary + f16 mmproj | 600-720 MB |
| `lfm2-vl-450m-q8_0` | `runanywhere/LFM2-VL-450M-GGUF` | `LFM2-VL-450M-Q8_0.gguf` (379,215,264 B) + `mmproj-LFM2-VL-450M-Q8_0.gguf` (103,890,016 B) | 600-650 MB |
| `qwen2-vl-2b-instruct-q4_k_m` | `ggml-org/Qwen2-VL-2B-Instruct-GGUF` | Q4_K_M + Q8_0 mmproj | 1.8 GB |
| `qwen2.5-vl-3b-instruct-q4_k_m` | `ggml-org/Qwen2.5-VL-3B-Instruct-GGUF` | Q4_K_M + Q8_0 mmproj | 2.8 GB |
| `gemma-4-e2b-it-q8_0` | `ggml-org/gemma-4-E2B-it-GGUF` | Q8_0 + Q8_0 mmproj | 3.0 GB, experimental |
| `gemma-4-e4b-it-q4_k_m` | `ggml-org/gemma-4-E4B-it-GGUF` | Q4_K_M + Q8_0 mmproj | 5.5 GB, experimental |
| `fara1.5-4b-q4_k_m` | `runanywhere/Fara1.5-4B-GGUF` | Q4_K_M + f16 mmproj | 3.3 GB, `cuaProfile: RunAnywhere.CUA.faraProfile` |

Notes:

- Use `ggml-org/Qwen2-VL-2B-Instruct-GGUF`, not the `Qwen/` repo, which is not publicly resolvable.
- The web catalog deliberately excludes Qwen2-VL: it needs the CPU-WASM fallback on WebGPU.
- `fara1.5-4b-q4_k_m` is the model that makes `RunAnywhere.cua` drivable. `cuaProfile` lands on `ModelInfo.cuaProfile` so callers can discover which registered models support it.
- Electron adds `LiquidAI/LFM2.5-VL-1.6B-GGUF`, the Qwen3.5 vision variants (0.8B/2B/4B, one repo ships model plus `mmproj-F16.gguf`), and `ggml-org/GLM-4.6V-Flash-GGUF`.
- MLX VLMs on Apple: `mlx-qwen2-vl-2b-instruct-4bit`, `mlx-qwen3-vl-4b-instruct-4bit`.
- LLaVA is not in any catalog. Only the `VLMArchitecture.llava` enum case remains.

## Speech-to-text roster

### sherpa-onnx (cross-platform)

| ID | Source | Bytes |
|----|--------|-------|
| `sherpa-onnx-whisper-tiny.en` | `github.com/RunanywhereAI/sherpa-onnx/releases/download/runanywhere-models-v1/sherpa-onnx-whisper-tiny.en.tar.gz` (`tarGz`, `nestedDirectory`); web uses the HF mirror `runanywhere/sherpa-onnx-whisper-tiny.en` | 152,777,070 (web mirror) |
| `sherpa-nemo-canary-180m-flash-int8` | `csukuangfj/sherpa-onnx-nemo-canary-180m-flash-en-es-de-fr-int8` @ `9077164e...` | 207,170,046 total, en/es/de/fr |
| `sherpa-nemo-parakeet-tdt-0.6b-v2-int8` | `csukuangfj/sherpa-onnx-nemo-parakeet-tdt-0.6b-v2-int8` @ `1ab93235...` | 661,190,513 total |
| `sherpa-nemo-parakeet-tdt-0.6b-v3-int8` | `csukuangfj/sherpa-onnx-nemo-parakeet-tdt-0.6b-v3-int8` @ `2bda32ec...` | 670,478,772 total |
| `sherpa-nemo-parakeet-ctc-1.1b-int8` | `runanywhere/sherpa-onnx-nemo-parakeet-ctc-1.1b-int8` @ `48a549f5...` | 1,110,024,519 download, 2 GB memory, SHA-256 pinned |
| `sherpa-nemotron-3.5-asr-streaming-0.6b-560ms-int8` | `csukuangfj2/sherpa-onnx-nemotron-3.5-asr-streaming-0.6b-560ms-int8-2026-06-11` @ `ab43d895...` | 682,215,356, web only |

Transducer bundles are multi-file: `encoder.int8.onnx` (primary), `decoder.int8.onnx` and `joiner.int8.onnx` (companion), `tokens.txt` (tokenizer). Canary has no joiner.

As sherpa bundles, Whisper Base and Small exist only in the Electron example (Android's NPU catalog separately ships `whisper_base` and `whisper_small` HNPU bundles), fetched from upstream k2-fsa releases as `https://github.com/k2-fsa/sherpa-onnx/releases/download/asr-models/sherpa-onnx-whisper-{base.en,small.en}.tar.bz2`. There is no Whisper Medium anywhere, and the old `runanywhere-models-v1/sherpa-onnx-whisper-base.tar.gz` asset does not exist.

### MLX ASR (Apple Silicon)

`mlx-qwen3-asr-0.6b-8bit`, `mlx-glm-asr-nano-2512-4bit`, `mlx-parakeet-ctc-1.1b`, `mlx-parakeet-tdt-0.6b-v2`, `mlx-parakeet-tdt-0.6b-v3`, `mlx-parakeet-rnnt-1.1b`, `mlx-nemotron-3.5-asr-streaming-0.6b-8bit`. The Parakeet and Nemotron bundles are pinned to reviewed revisions with exact byte counts (`config.json` plus `model.safetensors`). Repo-style Whisper MLX bundles are intentionally not surfaced: they fail against the current `MLXAudioSTT` loader.

## Text-to-speech roster

### Piper VITS via sherpa-onnx

| ID | Source |
|----|--------|
| `vits-piper-en_US-lessac-medium` | `github.com/RunanywhereAI/sherpa-onnx/releases/download/runanywhere-models-v1/vits-piper-en_US-lessac-medium.tar.gz`, web mirror `runanywhere/vits-piper-en_US-lessac-medium`, 67,389,394 B |
| `vits-piper-en_GB-alba-medium` | `.../runanywhere-models-v1/vits-piper-en_GB-alba-medium.tar.gz`, web mirror `runanywhere/vits-piper-en_GB-alba-medium`, 67,386,227 B |

Both register as `tarGz` with `nestedDirectory` structure, 65-90 MB memory. The old `piper-en-us.tar.gz` and `piper-en-gb.tar.gz` asset names do not exist. Amy and Ryan voices exist only in the Electron example, from `https://github.com/k2-fsa/sherpa-onnx/releases/download/tts-models/vits-piper-en_US-{amy,ryan}-medium.tar.bz2`.

### MLX TTS (Apple Silicon)

| ID | Repo | Memory |
|----|------|--------|
| `mlx-soprano-1.1-80m-5bit` | `mlx-community/Soprano-1.1-80M-5bit` | 82,220,814 |
| `mlx-kitten-tts-nano-0.8-5bit` | `mlx-community/kitten-tts-nano-0.8-5bit` plus a pinned `voices.safetensors` | 120,000,000 |
| `mlx-kokoro-82m-6bit` | `mlx-community/Kokoro-82M-6bit` (repo ref) | 309,640,166 |
| `mlx-pocket-tts` | `mlx-community/pocket-tts`, ships 8 voice embeddings under `embeddings/` | 420,000,000 |
| `mlx-qwen3-tts-12hz-0.6b-base-4bit` | `mlx-community/Qwen3-TTS-12Hz-0.6B-Base-4bit` (repo ref) | 1,711,328,624 |
| `mlx-qwen3-tts-12hz-0.6b-base-8bit` | same family, explicit multi-file including a `speech_tokenizer/` subtree | 1,991,299,138 |

## Voice activity detection

One model, everywhere.

| ID | Source | Bytes |
|----|--------|-------|
| `silero-vad` | native: `https://github.com/snakers4/silero-vad/raw/master/src/silero_vad/data/silero_vad.onnx`; web: `https://huggingface.co/runanywhere/silero-vad-v5/resolve/main/silero_vad.onnx` | 2,327,524 |

Register with `framework: .onnx`, `category: .voiceActivityDetection`. Declare 2,327,524, not a rounded "5 MB": an overstated 5 MB declaration once tripped the post-download size guard on this valid ~2.3 MB artifact, and the exact Content-Length keeps every platform's declaration honest.

## Embeddings, RAG, and rerank

| ID | Source | Notes |
|----|--------|-------|
| `all-minilm-l6-v2` | `Xenova/all-MiniLM-L6-v2`: `onnx/model.onnx` + `vocab.txt` | Multi-file, both files must land in one folder for the C++ RAG pipeline to find the vocab. Android seeds the quantized `onnx/model_quantized.onnx` (22,972,370 B) under the filename `model.onnx`. |
| `nemotron-3-embed-1b-q4_k_m` | `zenmagnets/Nemotron-3-Embed-1B-Q4_K_M-GGUF` @ `06df1fde...` | 749,352,096 B, 2048-dim, llama.cpp embedding path |
| `llama-nemotron-embed-1b-v2-q4_k_m` | `mykor/llama-nemotron-embed-1b-v2-GGUF` @ `bf7c9832...` | 807,690,624 B, 2048-dim |
| `llama-embed-nemotron-8b-q4_k_m` | `mradermacher/llama-embed-nemotron-8b-GGUF` @ `e7ae3cba...` | 4,625,233,184 B download, 6 GiB RAM preflight, excluded from web |
| `mlx-qwen3-embedding-0.6b-4bit-dwq` | `mlx-community/Qwen3-Embedding-0.6B-4bit-DWQ` | Repo ref, 350 MB |

Rerank has a `MODEL_CATEGORY_RERANK` value and a `RunAnywhere.rerank` namespace, but the only rerank artifact in any example catalog is the Android HNPU bundle `nv_rerankqa_1b`.

## Diarization and segmentation

| ID | Source | Bytes |
|----|--------|-------|
| `diar-streaming-sortformer-4spk-v2.1` | `cgus/diar_streaming_sortformer_4spk-v2.1-onnx` / `diar_streaming_sortformer_4spk-v2.1.onnx` | 492,242,946 |
| `segformer-b0-ade20k` | `Xenova/segformer-b0-finetuned-ade-512-512` @ `d3e5499f...`: `onnx/model.onnx` + `config.json` + `preprocessor_config.json` | 15,342,776 total |

Both register with `framework: .onnx` under `category: .speakerDiarization` and `.semanticSegmentation`. Filenames are load-bearing: the ONNX providers look for the canonical names at the model root.

## LoRA adapters

Adapters are ordinary catalog artifacts. The seeded example:

| Field | Value |
|-------|-------|
| id | `abliterated-lora` |
| artifact | `https://huggingface.co/Void2377/qwen-lora-gguf/resolve/main/qwen2.5-0.5b-abliterated-lora-f16.gguf` |
| size | 17,620,224 B |
| compatible model | `qwen2.5-0.5b-instruct-q6_k` (which is registered with `supportsLora: true`) |
| default scale | 1.0 |

Swift registers the catalog entry and its downloadable artifact record in one call:

```swift
var adapter = RALoraAdapterCatalogEntry()
adapter.id = "abliterated-lora"
adapter.name = "Abliterated LoRA (F16)"
adapter.compatibleModels = ["qwen2.5-0.5b-instruct-q6_k"]
adapter.defaultScale = 1.0

let artifact = RAModelInfo.make(
    id: adapter.loraArtifactModelID,
    name: adapter.name,
    category: .language,
    format: .gguf,
    framework: .llamaCpp,
    downloadURL: downloadURL,
    downloadSizeBytes: 17_620_224
)
_ = try await RunAnywhere.lora.registerArtifact(adapter, artifact: artifact)
```

Apply with `RunAnywhere.lora.apply(adapterId:scale:)` (Swift) or `RunAnywhere.lora.apply(adapterId, scale?)` (web). The web example registers the adapter through `RunAnywhere.models.register` like any other artifact. React Native has no `lora.catalog.registerArtifact` convenience and uses a local `registerLoraArtifact` helper. The Android example currently seeds an empty adapter list.

## Memory and sizing

### Web: the 4 GiB WASM32 gate

This is the binding rule in the browser, and it is additive, not a multiplier:

```text
downloadSizeBytes + memoryRequiredBytes + 512 MiB <= 2^32
```

The 512 MiB is reserved for loader, runtime, and KV cache. Emscripten stages the artifact in MEMFS and llama.cpp runs with `use_mmap=false`, so the staged bytes coexist with the loaded allocation. Treating them as alternatives can admit a model that cannot fit once loading starts.

**WebGPU does not bypass this.** The llama.cpp web path still stages the full GGUF in the WASM32 heap before any GPU upload. Bonsai 27B at 3.803 GB fails the gate on a WebGPU machine with abundant system RAM. `webSizeCompatibility(downloadSizeBytes, memoryRequiredBytes, context)` implements the check over raw sizes so an ad-hoc model added at runtime gets the same answer as a catalog row.

Models excluded from the web catalog for this reason: Llama 2 7B, Mistral 7B, Nemotron Mini 4B (listed but gated), Nemotron Nano 8B, `llama-embed-nemotron-8b-q4_k_m`, and Bonsai 27B (listed but gated).

### Native: what the catalogs actually declare

Seeded `memoryRequirementBytes` values run roughly 1.2x to 1.35x the file size, not the 1.5x to 2.0x rule of thumb people reach for:

| Model | File | Declared memory |
|-------|------|-----------------|
| LFM2.5 230M Q4_K_M | 153,406,304 | 190,000,000 |
| LFM2 350M Q4_K_M | 229,309,376 | 300,000,000 (web) |
| Qwen3 0.6B Q4_K_M | 396,705,472 | 500,000,000 |
| Bonsai 8B Q1_0 | 1,158,654,496 | 1,400,000,000 (web) |

For Core ML bundles the declared number is measured peak RSS plus about 15% headroom, not a download claim.

### Rough device tiers

| Device budget | Reasonable picks |
|---------------|------------------|
| Phone, tight (under ~1 GB for the model) | LFM2.5 230M Q4_K_M, LFM2 350M Q4_K_M, SmolLM2 360M Q8_0, Qwen3 0.6B Q4_K_M, Bonsai 1.7B Q1_0, LFM2.5 230M/350M ANE |
| Phone, comfortable (1-3 GB) | LFM2.5 1.2B Instruct, LFM2 1.2B Tool, Qwen3 1.7B, Bonsai 4B/8B Q1_0, Llama 3.2 3B Instruct |
| Desktop / high-end (3 GB+) | Qwen3 4B, Nemotron Mini 4B, LFM2.5 2.6B on any of the three accelerators, Mistral 7B, Bonsai 27B Q1_0 |
| Browser | Anything that clears the additive 4 GiB gate. LFM2.5 230M is the smallest seeded row. |

Per-file caps matter too: iOS has an approximately 1 GB per-file practical ceiling, which is why the 2.6B ANE bundle ships as six chunks under 411 MB each rather than one 1,240 MB weight file.

## Gated and private models

Downloads attach a Hugging Face bearer token when one is configured.

```swift
RunAnywhere.setHfToken("hf_...")   // nil restores the environment lookup
```

Resolution order when no token is set explicitly: `HF_TOKEN`, then `$HF_TOKEN_PATH`, then `$HF_HOME/token`, then `~/.cache/huggingface/token`. That is the order `huggingface_hub` uses, so `hf auth login` is honored. Passing an empty string clears the override and disables the fallback.

The token is attached only over https and only when the host is exactly `huggingface.co` or `hf.co`. Subdomains are excluded so a CDN or LFS redirect target never receives it. There is no `RAC_HF_TOKEN` variable.

Flutter persists a user-entered token through its own `hf_token_store` and re-applies it during catalog bootstrap. Android's native QHexRT catalog keeps private rows such as `maple_preview` hidden until a token is configured.

## Licensing metadata

The Electron catalog is the one that models this explicitly, carrying `license` and `licenseUrl` per row plus a `chatTemplate` field:

| Key | License |
|-----|---------|
| `apache2` | https://www.apache.org/licenses/LICENSE-2.0 |
| `mit` | https://opensource.org/license/mit |
| `gemma` | https://ai.google.dev/gemma/terms |
| `llama32` | https://github.com/meta-llama/llama-models/blob/main/models/llama3_2/LICENSE |
| `nvidiaOpen` | https://www.nvidia.com/en-us/agreements/enterprise-software/nvidia-open-model-license/ |

Gemma and Llama weights carry use restrictions. Surface them if your app lists those models.

## Troubleshooting

**Download completes then fails verification.** The declared size is wrong. The post-finalize guard rejects anything under 80% of expected. Fix the declared byte count rather than removing the guard.

**Folder-ref model downloads one file and fails to load.** Someone rewrote an `hf.co/org/repo/subfolder` ref into a `/resolve/` URL. Restore the folder form.

**MLX model 404s on download.** Check whether the author publishes one precision at the repo root or one precision per subfolder. Appending `/4bit` to a root-precision repo 404s; omitting it from a multi-precision repo grabs the wrong tree.

**GGUF loads on one platform and not another.** Check the quantization against the engine build. `Q1_0` and ternary encodings require the pinned PrismML forks, and stock upstream llama.cpp reports an invalid ggml type.

**Model is registered but never appears.** Registration is best-effort in the example apps. If the backend WASM or the engine plugin has not registered yet, `register` throws `BackendNotAvailable` and the app logs and continues. Register after backend registration succeeds, and gate MLX rows behind an `mlxRegistered` flag as `ModelCatalogBootstrap.registerAll(mlxRegistered:)` does.

**NPU generation degenerates into garbage.** The QHexRT row is missing `contextLength`, or it does not match the bundle manifest's `max_ctx`.

## Resources

- GGUF models on Hugging Face: https://huggingface.co/models?library=gguf
- RunAnywhere sherpa-onnx release assets: https://github.com/RunanywhereAI/sherpa-onnx/releases
- Upstream sherpa-onnx release assets (Whisper base/small, extra Piper voices): https://github.com/k2-fsa/sherpa-onnx/releases
- PrismML Bonsai direct-WebGPU demo, a separate kernel stack from this SDK: https://huggingface.co/spaces/webml-community/bonsai-webgpu-kernels
- Canonical seeds: the six example catalog files listed at the top of this document.
