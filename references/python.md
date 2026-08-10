# RunAnywhere Python SDK Reference

On-device LLM, VLM, STT, TTS, VAD, embeddings and RAG for CPython, bound to the C++ `runanywhere-commons` core through one pybind11 extension. Windows, macOS, Linux.

**Status: Alpha, source-install only.** Read the install section before writing any code.

## Install

There is **no `runanywhere` package on PyPI** (verified live 2026-08-10). `pip install runanywhere` fails, and no wheels ship in the GitHub release assets. The SDK README's `pip install runanywhere==0.20.11` line is currently wrong. Install from source:

```bash
git clone https://github.com/RunanywhereAI/runanywhere-sdks
cd runanywhere-sdks
python3 -m venv .venv
CC=gcc CXX=g++ .venv/bin/pip install -e "sdk/runanywhere-python[server,rag]"
```

`scikit-build-core` compiles the native `_core` extension plus the llamacpp/onnx/sherpa backends, so the first install takes minutes. Use gcc on Linux boxes where clang cannot find the C++ stdlib headers. To reuse an existing repo CMake build tree: add `--no-build-isolation --config-settings=build-dir=build/<your-build-dir>`.

| Requirement | Value |
|---|---|
| Python | 3.9+ (CI matrices 3.9 and 3.12) |
| Build | C++20 toolchain, CMake >= 3.24, scikit-build-core >= 0.10, pybind11 >= 2.13 |
| Runtime deps | `numpy>=1.21` only |
| Extras | `[rag]` = `protobuf>=5.29,<7`; `[server]` = `fastapi`, `uvicorn[standard]`, `python-multipart`; `[test]` = `pytest`, `httpx`, `protobuf` |

Accelerator builds are config-settings opt-ins: `-C cmake.define.RAC_GPU_CUDA=ON` (NVIDIA), `-C cmake.define.RAC_BACKEND_QHEXRT=ON -C cmake.define.QHEXRT_ROOT=<tree>` (Hexagon NPU, Android/Snapdragon only). Smoke-test with `examples/python/RunAnywhereAI/scripts/verify.sh` (no download, no network).

> **Published version note.** Unlike every other RunAnywhere SDK, Python has no published artifact at all, so there is no older installable surface to fall back to. The source tree is `0.20.14` (`pyproject.toml`, `runanywhere.__version__`) and is already post-#605: the namespace API below is the only API this package has ever had. Re-check PyPI at integration time in case it has since shipped.

## Initialize

```python
import runanywhere as ra
from runanywhere import Environment

ra.initialize()          # keyless: no network, no auth, no telemetry

ra.initialize(api_key="ra_...", base_url="https://api.runanywhere.ai",
              environment=Environment.PRODUCTION)   # UNSPECIFIED=0, DEVELOPMENT=1, PRODUCTION=3
```

`api_key` / `base_url` only do work on a build compiled with the desktop control plane (`RAC_DESKTOP_ADAPTER=ON`); otherwise `initialize` logs a warning and stays fully offline. `PRODUCTION` needs an `api_key` or auth/telemetry is skipped; `DEVELOPMENT` with no `base_url` uses the baked staging URL.

Lifecycle: `ra.reset()` (unload everything, shut the runtime down), `ra.is_ready()`, `ra.version()`, `ra.device_id()`, `ra.backends()`, `ra.capabilities()`. Models and state live under `RUNANYWHERE_HOME`, default `~/.runanywhere`. Note rcli defaults to `~/.local/share/runanywhere` instead, so the two only share storage when `RUNANYWHERE_HOME` is set explicitly.

## Backend registration

None. Python has no backend packages: engines are statically linked into `_core` at build time (`RAC_BUILD_BACKENDS=ON`, `RAC_STATIC_PLUGINS=ON`). Ask the build what it has with `ra.backends()`, e.g. `['llamacpp', 'onnx', 'sherpa']`.

## Models

The catalog is a local table in `runanywhere/catalog.py`, not a control-plane fetch, so ids resolve offline.

| Category | Ids |
|---|---|
| LLM (GGUF / llama.cpp) | `smollm2-135m`, `smollm2-360m`, `smollm2-1.7b`, `qwen2.5-0.5b`, `qwen2.5-1.5b`, `qwen2.5-3b`, `llama-3.2-1b`, `llama-3.2-3b`, `gemma-2-2b`, `phi-3.5-mini` |
| VLM (GGUF + mmproj) | `smolvlm-256m`, `smolvlm-500m`, `smolvlm-2.2b`, `smolvlm2-500m`, `qwen2-vl-2b` |
| Embeddings (ONNX) | `minilm` |
| STT (Whisper via sherpa-onnx) | `whisper-tiny`, `whisper-base`, `whisper-small` |
| TTS (Piper via sherpa-onnx) | `piper-lessac`, `piper-amy`, `piper-ryan` |

Anywhere a model id is accepted (`options.model`, `models.download`, `models.load`, `ModelRef`) you can also pass a direct `https://` URL to a weights file, a HuggingFace repo (`owner/repo` or `owner/repo:file.gguf`, GGUF plus any mmproj auto-resolved, split shards downloaded whole), or a local path.

```python
from runanywhere import DownloadEventKind, ModelCategory, ModelFilter, ModelRegistration

ra.models.register(ModelRegistration(       # url=, files=[...], archive=True, or path= for local
    id="my-llm", category=ModelCategory.LANGUAGE,
    url="https://example.com/model.gguf", label="My LLM"))

for event in ra.models.download("smollm2-135m"):
    if event.kind == DownloadEventKind.PROGRESS:
        print(f"\r{event.file}: {event.percent}% ({event.bytes_done}/{event.bytes_total})", end="")
    elif event.kind == DownloadEventKind.COMPLETED:
        print("\n", event.model.local_path)

ra.models.load("smollm2-135m")                  # pay the load cost up front
ra.models.list(ModelFilter(downloaded=True))    # -> list[ModelInfo]
ra.models.state()                               # loaded, storage_used_bytes, storage_free_bytes
ra.models.unload("smollm2-135m")                # or unload_all(category=None)
ra.models.delete("smollm2-135m")                # files; unregister() drops catalog metadata
```

`DownloadEventKind` is `PROGRESS`, `EXTRACTING`, `COMPLETED`. Registration categories are limited to `LANGUAGE`, `VISION`, `EMBEDDING`, `SPEECH_RECOGNITION`, `SPEECH_SYNTHESIS`. `models.load` accepts a `LoadOptions`, but every placement field (`backend_preferences`, `accelerator`, `context_length`, `threads`) raises `unsupported_capability` because the bridge's `load_model(path, id, name)` has no placement parameters. One model per category is resident; a different id in the same category swaps it.

## Text generation

```python
from runanywhere import ChatMessage, LlmOptions, Role

result = ra.llm.generate("What is on-device AI?", LlmOptions(model="smollm2-135m", max_output_tokens=64))
print(result.text, result.output_tokens, result.tokens_per_second, result.finish_reason.name)

for event in ra.llm.generate_stream("Three advantages of local inference."):
    if event.is_token:
        print(event.text, end="", flush=True)
    elif event.is_completed and event.result is not None:
        r = event.result
        print(f"\n{r.output_tokens} tokens, {r.time_to_first_token_ms:.0f} ms TTFT, {r.tokens_per_second:.1f} tok/s")

ra.llm.generate([                               # multi-turn is a list, not a session object
    ChatMessage(Role.SYSTEM, "You answer in five words."),
    ChatMessage(Role.USER, "Name a European capital."),
])
```

`GenerationEventKind`: `STARTED`, `TOKEN`, `TOOL_CALL`, `COMPLETED`. `GenerationResult` carries `text`, `thinking_text`, `tool_calls`, `finish_reason` (`STOP`/`LENGTH`/`TOOL_CALLS`/`CANCELLED`/`CONTENT_FILTER`/`UNKNOWN`), `input_tokens`, `output_tokens`, `time_to_first_token_ms`, `tokens_per_second`, `request_id`, `model`.

`LlmOptions` defaults: `max_output_tokens=512`, `temperature=0.7`, `top_p=1.0`, `max_tool_calls=5`, `tool_choice=ToolChoice(AUTO)`. Optional: `top_k`, `min_p`, `seed`, `frequency_penalty`, `presence_penalty`, `repetition_penalty`, `system_prompt`, `stop_sequences`, `reasoning`, `structured_output`, `tools`.

Thinking models: thoughts are stripped by default. Pass `ReasoningOptions(mode=ReasoningMode.ON, include_in_output=True)` and switch on `event.is_thought` (`TokenKind.THOUGHT`) to show them. Every blocking verb has an `a`-prefixed async twin: `agenerate`, `agenerate_stream`, `agenerate_structured`, `atranscribe`, `asynthesize`, `adetect`, `aembed`, `aquery`, `adownload`, `aload`, `aunload`.

## Structured output and tool calling

```python
from runanywhere import ToolDefinition

schema = {"type": "object", "properties": {"city": {"type": "string"}}, "required": ["city"]}

out = ra.llm.generate_structured("Weather in Paris as JSON.", schema)
print(out.value, out.valid, out.raw)

ra.llm.tools.register(
    ToolDefinition(name="get_weather", parameters=schema, description="Current weather"),
    lambda args: {"city": args.get("city"), "celsius": 18})
result = ra.llm.generate("What is the weather in Paris?")
for call in result.tool_calls:
    print(call.name, call.arguments, call.result)
ra.llm.tools.unregister("get_weather")
```

The registry is process-wide (`register` / `unregister` / `list`). The loop runs up to `max_tool_calls` rounds, feeds each result back into the prompt, then streams the final answer. A tool registered with no executor stops the generation at `FinishReason.TOOL_CALLS` so the caller can run it. `ToolChoiceMode`: `AUTO`, `NONE`, `REQUIRED`, `FORCED` (`ToolChoice.forced("name")`).

## VLM

```python
from runanywhere import ImageInput, LlmOptions

img = ImageInput.file("photo.jpg")      # or .bytes(data) / .raw_rgb(data, width, height)
print(ra.vlm.generate(img, "Describe this image.", LlmOptions(model="smolvlm-256m")).text)
```

`vlm.generate_stream(image, prompt, options)` uses the same options, events and result type as `llm`.

## STT

```python
from runanywhere import AudioInput, SttOptions

audio = AudioInput.file("speech.wav")   # or .pcm16(bytes) / .float32(samples, rate) / .wav(bytes)
t = ra.stt.transcribe(audio, SttOptions(model="whisper-base"))
print(t.text, t.duration_ms)
```

Batch only: `stt.transcribe_stream` and `stt.open_stream` always raise `unsupported_capability` (no streaming STT entry point is bound). `Transcription.words` is empty and `confidence` is `0.0`; the bridge returns text only. Setting `language`, `punctuation=False`, `diarization`, `max_speakers` or `translate_to_english` raises rather than being silently dropped, so only `model` is honored. `ra.stt.state()` reports `is_ready`, `model_id`, `supports_streaming` (always `False`).

## TTS

```python
from runanywhere import AudioFormat, TtsOptions

audio = ra.tts.synthesize("Hello from RunAnywhere.",
                          TtsOptions(voice="piper-amy", format=AudioFormat.WAV))
open("out.wav", "wb").write(audio.data)   # audio.sample_rate, .duration_ms, .samples()
ra.tts.voices()
```

No playback: `tts.speak` and `tts.stop` always raise, because numpy is the only runtime dependency and there is no audio output device. Play `audio.data` with your own stack. `speed` or `pitch` other than `1.0` raises. `synthesize_stream` yields exactly one final `AudioChunk` (the bridge synthesizes whole utterances).

## VAD

```python
from runanywhere import AudioEncoding, AudioFormatSpec, AudioFrame, AudioInput, VadOptions

r = ra.vad.detect(AudioInput.file("clip.wav"), VadOptions(min_speech_ms=100, min_silence_ms=300))
print(r.is_speech, [(s.start_ms, s.end_ms) for s in r.segments])

stream = ra.vad.open_stream(AudioFormatSpec(AudioEncoding.PCM16, sample_rate=16000))
stream.push_frame(AudioFrame(samples=pcm16, sample_count=len(pcm16) // 2))
stream.finish()
for event in stream.events():   # SPEECH_STARTED / SPEECH_ENDED / ACTIVITY / FAILED / COMPLETED
    print(event.kind, event.timestamp_ms)
```

`open_stream` needs raw PCM; a WAV `AudioFormatSpec` raises. `probability` is 1.0 or 0.0 (the bridge returns a boolean per frame). `vad.detect_stream(iterable_of_AudioInput)` yields boundary events for a chunked source.

## Voice session

```python
from runanywhere import AudioInput, ModelRef

with ra.voice.create_session(ModelRef("whisper-tiny"), ModelRef("qwen2.5-0.5b"),
                             ModelRef("piper-lessac")) as session:
    turn = session.process_turn(AudioInput.file("utterance.wav"))
    print(turn.transcription, turn.response, turn.total_time_ms)
```

File/numpy PCM turns only: one `STT -> LLM -> TTS` pass over a complete utterance, normalized to 16 kHz mono PCM16. There is **no microphone, speaker, WebRTC or wake-word support**, and the `vad` / `turn_handling` / `generation` arguments are accepted for cross-SDK signature parity and ignored. The turn path is bound in `native/module.cpp` at 0.20.14, but a `_core` built before those bindings raises, so check `ra.capabilities()` first. Repo docs that still mark Python voice as "Stub" predate these bindings.

## Embeddings

```python
from runanywhere import EmbedOptions

vectors = ra.embeddings.embed(["hello world", "on-device"], EmbedOptions(model="minilm"))
print(vectors[0].index, vectors[0].vector.shape)   # numpy float32, L2-normalized, input order
```

`normalize=False` or a `pooling` other than `PoolingMode.MEAN` raises: the bridge always mean-pools and L2-normalizes.

## RAG

Needs the `[rag]` extra (protobuf).

```python
from runanywhere import ModelRef, RagConfig, RagDocument

with ra.rag.open(ModelRef("minilm"), ModelRef("smollm2-135m"),
                 RagConfig(top_k=2, chunk_size=256, chunk_overlap=32)) as session:
    session.ingest([RagDocument("Paris is the capital of France.")])
    session.stats()                                 # document_count, chunk_count, index_size_bytes
    for match in session.search("capital of France?", top_k=2):
        print(match.score, match.text)              # retrieval only
    answer = session.query("What is the capital of France?")
    print(answer.answer, [s.text for s in answer.sources])
    for event in session.query_stream("Where are weights cached?"):
        if event.is_token:
            print(event.text, end="")
```

Sessions are independent, so multiple corpora can be open at once; `close()` or the context manager destroys the native session. Omit `llm_model` for a retrieval-only session. `query_stream` leaves the terminal result's token counts at 0 (use `query` for those), and `session.cancel()` stops an in-flight query from another thread.

## Capability discovery

```python
caps = ra.capabilities()
print(caps.modalities)     # llm, vlm, stt, tts, vad, embeddings, rag, models + build-dependent extras
print(caps.backends, caps.streaming.stt, caps.tools.parallel)
for gap in caps.unavailable:
    print(gap.name, gap.reason)
```

`SDKCapabilities` also carries `audio_formats`, `streaming`, `tools` and `rag`. `capabilities()` reflects what `native/module.cpp` binds in the loaded build, and reports the build-conditional namespaces only after `initialize()` has run. `lora`, `diarization`, `segmentation` and `voice` are bound at 0.20.14; `images` needs a CoreML build (`RAC_HAVE_BACKEND_NEURT`); `rerank` is never bound and always raises. Trust `capabilities()` over the repo feature matrix.

## OpenAI-compatible local server

```bash
pip install -e "sdk/runanywhere-python[server]"
runanywhere serve      # http://127.0.0.1:8000; --host --port --api-key --default-llm --log-level
```

Routes: `/health`, `/v1/models`, `/v1/models/{id}`, `/v1/chat/completions`, `/v1/completions`, `/v1/embeddings`, `/v1/audio/transcriptions`, `/v1/audio/speech`. Point any OpenAI client at `http://localhost:8000/v1`. Defaults restrict clients to catalog ids and block server-side image URL fetching; `--allow-arbitrary-models` and `--allow-image-urls` opt out, and `--api-key` (or `RUNANYWHERE_API_KEY`) turns on Bearer auth.

## Bundled CLI

The package installs a `runanywhere` console script (also `python -m runanywhere`) with rcli-parity verbs: `run`, `chat`, `list`/`ls`, `models`, `pull`, `show`, `rm`, `embed`, `stt`, `tts`, `vad`, `voice`, `rag`, `diarize`, `segment`, `backends`, `version`, `info`, `serve`. Global flags: `--json`, `-v/--verbose`, `-q/--quiet`, `--no-progress`, `--home`. For example `runanywhere pull smollm2-135m`, then `runanywhere run qwen2.5-0.5b "Capital of France?"`.

## Error handling

```python
from runanywhere import ErrorCode, SDKException

try:
    ra.models.load("missing.gguf")
except SDKException as e:
    print(e.code, e.category, e.message, e.recovery_suggestion, e.field_path)
    if e.code == ErrorCode.MODEL_NOT_FOUND:
        ...
```

`SDKException` is the only throwable the SDK raises: nothing returns a success flag and nothing hides an error in a text field. Fields: `code` (`ErrorCode`), `category` (`ErrorCategory`: `NETWORK`, `VALIDATION`, `MODEL`, `COMPONENT`, `IO`, `AUTH`, `INTERNAL`, `CONFIGURATION`), `message`, `recovery_suggestion`, `field_path`, `c_abi_code` (negative `rac_result_t`), `nested_message`, `is_expected` (true for `CANCELLED`). Common codes: `NOT_INITIALIZED=100`, `MODEL_NOT_FOUND=110`, `MODEL_LOAD_FAILED=111`, `GENERATION_FAILED=130`, `DOWNLOAD_FAILED=153`, `STORAGE_ERROR=182`.

An option the bridge cannot carry raises instead of being ignored, so preflight failures are normal during bring-up. A second concurrent `generate` on the same resident model also raises immediately.

## Deprecated surface

There is no published Python artifact, so there is no legacy flat-verb surface: the namespace API above is the whole SDK. Two in-source deprecations exist at 0.20.14.

| Deprecated | Use instead |
|---|---|
| `LoadOptions.framework`, `LoadOptions.use_gpu` | `LoadOptions.backend_preferences`, `LoadOptions.accelerator` (both still reject at preflight on this SDK) |
| `RagSession.query(question, LlmOptions(...))` | `RagSession.query(question, RagQueryOptions(generation=LlmOptions(...)))`; the old form emits a `DeprecationWarning` |

## Links

- SDK source: https://github.com/RunanywhereAI/runanywhere-sdks/tree/main/sdk/runanywhere-python
- Terminal examples: https://github.com/RunanywhereAI/runanywhere-sdks/tree/main/examples/python/RunAnywhereAI
- Documentation: https://docs.runanywhere.ai
- Discord: https://discord.gg/N359FBbDVd
