# RunAnywhere CLI (rcli) Reference

`rcli` is the RunAnywhere terminal CLI: one binary that runs LLM, VLM, STT, TTS, VAD, embeddings, rerank, RAG, image generation and a full voice turn locally, on the same C++ core (`rac_*` C ABI) that every SDK binds to.

Two ways to use it:

1. As a product. Ollama-style model management plus multi-modal inference from a shell script.
2. As the debugging companion for every other platform. Because rcli shares the core and the model home with the desktop SDKs, `rcli run <model>` answers "is the model broken or is my integration broken?" before you touch Swift, Kotlin, Web, React Native, Flutter, Python or Electron code. See "Debugging an SDK integration with rcli" below.

## Install

Homebrew (macOS Apple Silicon or Linux x86_64):

```bash
brew install runanywhereai/tap/rcli
```

Install script (macOS Apple Silicon or Linux x86_64):

```bash
curl -fsSL https://raw.githubusercontent.com/RunanywhereAI/runanywhere-sdks/main/sdk/runanywhere-cli/scripts/install.sh | sh
```

PowerShell (Windows x86_64):

```powershell
irm https://raw.githubusercontent.com/RunanywhereAI/runanywhere-sdks/main/sdk/runanywhere-cli/scripts/install.ps1 | iex
```

`install.sh` resolves the latest GitHub release unless you pin `RCLI_VERSION=x.y.z`, verifies the sha256 sidecar, installs under `~/.local/share/rcli/<version>` (`RCLI_INSTALL_DIR`) and symlinks `~/.local/bin/rcli` (`RCLI_BIN_DIR`). `install.ps1` verifies the checksum, installs `rcli.exe` plus pinned ONNX Runtime and Sherpa DLLs under `%LOCALAPPDATA%\Programs\rcli\bin`, and adds that directory to the user `PATH`. Release assets are `rcli-macos-arm64-vX.Y.Z.tar.gz`, `rcli-linux-x86_64-vX.Y.Z.tar.gz` and `rcli-windows-x86_64-vX.Y.Z.zip`; macOS x86_64, Linux ARM64 and Windows ARM64 are not published.

| Platform | Engines | Notes |
|---|---|---|
| macOS Apple Silicon | llama.cpp, MLX, Sherpa-ONNX, ONNX Runtime, Core ML | Full build |
| Linux x86_64 | llama.cpp, Sherpa-ONNX, ONNX Runtime | |
| Windows x86_64 | llama.cpp, Sherpa-ONNX, ONNX Runtime | `serve` is macOS/Linux only; `rag` is compiled out on the Windows preset |

MLX is Apple Silicon only. Commands that need an engine this build does not have return an unsupported-backend error rather than failing silently.

Build from source needs CMake 3.24+, a C++20 compiler and libcurl dev headers on Linux (`apt install libcurl4-openssl-dev`).

> **Published version note.** `brew install runanywhereai/tap/rcli` currently serves **0.20.10**, which predates the namespaced command grammar introduced by PR #605 and first tagged in **v0.20.13**. Everything documented below (`rcli llm generate`, `rcli vlm generate`, `rcli models …`, `rcli rerank`, `rcli llm tool-call`) requires 0.20.13 or newer. On 0.20.10 only the flat top-level verbs exist. The install script and the PowerShell installer resolve the latest GitHub release, so they give you the current surface. Confirm with `rcli version`, and see the "Deprecated surface" appendix at the end of this file for what works on the Homebrew build today.

## Global flags, output, exit codes

| Flag | Env var | Effect |
|---|---|---|
| `--json` | | Exactly one machine-readable JSON document on stdout |
| `--home <dir>` | `RUNANYWHERE_HOME` | RunAnywhere home; default `~/.local/share/runanywhere` |
| `-v, --verbose` | | Debug logging on stderr |
| `-q, --quiet` | | Errors only on stderr |
| `--no-progress` | | Disable progress rendering |
| `--environment <development\|production>` | `RUNANYWHERE_ENVIRONMENT` | Also accepts `dev` and `prod` |
| `--base-url <url>` | `RUNANYWHERE_BASE_URL` | Backend base URL |
| `--api-key <key>` | `RUNANYWHERE_API_KEY` | Control-plane API key |
| `-V, --version` | | Prints `rcli <version>` |

Results go to stdout. Logs, progress, banners and prompts go to stderr, so `rcli llm generate ... > out.txt` captures only the answer. Progress bars render only when stderr is a TTY and neither `--json` nor `--no-progress` is set.

Exit codes: `0` success, `1` runtime or SDK error, `2` usage error, `130` cancelled.

## Initialize (keyless development and production)

There is no init command. Every command bootstraps the core itself; the control-plane trio decides how.

```bash
# Keyless development (the default). Fully offline inference, baked staging backend.
rcli llm generate -m qwen3 "hello"

# Production control plane: API key plus an https base URL, per invocation or via env.
export RUNANYWHERE_ENVIRONMENT=production
export RUNANYWHERE_BASE_URL=https://your-console.example.com
export RUNANYWHERE_API_KEY=ra_...
rcli auth login
```

`rcli auth login` exchanges the API key for a JWT, registers this device and fetches its model assignments. It requires `--environment production` with `--base-url` and `--api-key`. Keyless development has no login path.

## Backend registration

Backends register automatically at bootstrap from whatever this build links. Inspect them:

```bash
rcli backends           # table: NAME, PRIORITY, PRIMITIVES
rcli backends --json    # backends[]: name, display_name, version, priority, primitives[]
rcli info               # alias: rcli doctor
```

`rcli info` reports the rcli version, the commons version, platform, home, models directory, registered backend count and available/total memory. `rcli version` prints just the two versions.

Any command that resolves a model takes `--engine` as a hint: `neurt` (also spelled `coreml` or `ane`), `mlx`, `llamacpp`, `onnx`, `sherpa`. An explicit `--engine` is honoured for catalog models too, not only for URL and HF refs.

## Models

| Command | What it does |
|---|---|
| `rcli models list` | Downloaded models by default; `--all` / `-a` adds the catalog |
| `rcli models get <model>` | One model's registry entry |
| `rcli models register <model> [--engine <e>]` | Register a `hf.co/org/repo/file`, `hf://` or `http(s)://` ref without downloading |
| `rcli models download <model> [--engine <e>]` | Fetch it, resuming a partial download |
| `rcli models delete <model> [-f]` | Remove files and registration; `-f` / `--force` skips the prompt |
| `rcli models load <model> [--engine <e>] [--category <c>]` | Load now instead of on first use |
| `rcli models unload [category]` | Free loaded models, all of them by default |
| `rcli models state` | Resident models per modality plus disk usage |

`--category` and the `unload` positional accept: `llm`, `vlm`, `stt`, `tts`, `vad`, `embedding`, `diffusion`.

Generation, transcription and synthesis auto-resolve: name a model with `--model` and rcli registers, downloads and loads it before the first token. `models load` exists to pay that cost when you choose to.

```bash
rcli models download qwen3
rcli models download hf.co/Qwen/Qwen3-0.6B-GGUF/Qwen3-0.6B-Q8_0.gguf
rcli models download https://example.com/model.gguf
rcli models list --all      # ID, MODALITY, BACKEND, SIZE, DOWNLOADED
rcli models state
```

`models list --json` emits `id`, `name`, `modality`, `backend`, `size_bytes`, `downloaded`, `local_path` per model. `models get --json` adds `download_url`, `context_length`, `supports_thinking` and the multi-file list.

Catalog aliases (a sample of the built-in entries; `rcli models list --all` is the full list):

| Alias | Model id | Modality |
|---|---|---|
| `qwen3` | `qwen3-0.6b` | LLM (thinking) |
| `llama3.2` | `llama-3.2-3b` | LLM |
| `lfm2` | `lfm2-350m-q8_0` | LLM |
| `smollm2` | `smollm2-360m-q8_0` | LLM |
| `smolvlm2` | `smolvlm2-256m-video-instruct-q8_0` | VLM |
| `lfm2-vl` | `lfm2-vl-450m-q8_0` | VLM |
| `whisper-tiny` | `sherpa-onnx-whisper-tiny.en` | STT |
| `piper` | `vits-piper-en_US-lessac-medium` | TTS |
| `silero` | `silero-vad` | VAD |
| `minilm` | `all-minilm-l6-v2` | Embeddings |
| `bge-reranker` | `bge-reranker-v2-m3-q4_k_m` | Rerank |
| `sd15` | `stable-diffusion-v1-5-coreml` | Diffusion (Apple) |

MLX variants carry an `mlx-` prefix (`mlx-qwen3` for `mlx-qwen3-0.6b-4bit`, and so on) and only resolve on Apple Silicon.

### Storage layout

One knob: the RunAnywhere home (`--home`, `$RUNANYWHERE_HOME`, default `~/.local/share/runanywhere`).

```text
~/.local/share/runanywhere/Models/{LlamaCpp,Sherpa,ONNX,...}/<model-id>/…
~/.local/share/runanywhere/Registry/        # persisted URL registrations
~/.config/runanywhere/secure/               # secure store (0600 files)
~/.local/state/runanywhere/history          # REPL history
```

Models pulled by rcli are shared with other RunAnywhere desktop apps that use the same home.

## Text generation

```bash
rcli llm generate -m qwen3 "Reply with exactly: RCLI WORKS" --reasoning off
rcli llm stream   -m qwen3 "Write a haiku about code."
echo "summarize this" | rcli llm generate -m qwen3        # piped stdin is the prompt
rcli run qwen3 "hello"                                    # alias of llm stream
```

Shared generation flags (identical on `llm generate`, `llm stream`, `run`, `chat` and `vlm generate`):

| Flag | Notes |
|---|---|
| `--model, -m` | Model id, alias, `hf.co/...` ref or URL. On `run`/`chat` the model is the first positional and is required |
| `--system-prompt, --system` | System instruction |
| `--temperature, --temp` | 0 means the engine default |
| `--top-p`, `--top-k`, `--min-p` | Sampling |
| `--repetition-penalty`, `--frequency-penalty`, `--presence-penalty` | |
| `--seed` | Repeatable answer |
| `--stop` | Repeat for several stop sequences |
| `--max-output-tokens, --max-tokens` | Default 1024 |
| `--reasoning on\|off` | Default `on` |
| `--show-thinking` / `--hide-thinking` | Thought streaming, default on |
| `--engine` | Engine hint |
| `--lora`, `--lora-scale` | Attach an adapter before generating; scale default 1.0 |

Thinking models (the qwen3 family) stream thought tokens dimmed to **stderr** and the answer to **stdout**. `--hide-thinking` keeps thoughts off the terminal while the model still thinks; `--reasoning off` stops it thinking at all. `--no-think` is the older spelling of `--reasoning off`.

`--json` on `llm generate` returns `model`, `response`, `thinking`, `finish_reason`, `input_tokens`, `output_tokens`, `tokens_per_second` and `total_ms`. `llm stream --json` returns `model`, `response`, `finish_reason` and `total_ms` once the stream terminates. Both print tokens/sec on the human path, which makes rcli a quick throughput reference before you chase a slow SDK integration.

### Interactive REPL

```bash
rcli chat qwen3
```

Launches when stdin is a TTY and no prompt is given. Line editing and history live at `~/.local/state/runanywhere/history`; set `RUNANYWHERE_NOHISTORY=1` to disable persistence. Slash commands: `/set system <text>`, `/set temperature <float>`, `/set max-output-tokens <n>`, `/show`, `/?` for help, `/bye` (also `/exit`, `/quit`, or Ctrl-D). One Ctrl-C cancels the current generation. REPL turns are independent: there is no conversation memory yet.

## Tool calling

```bash
rcli llm tool-call "What is the weather in Paris?" -m qwen3 --tool-choice auto
```

| Flag | Notes |
|---|---|
| `--model, -m` | Default `qwen3-0.6b` |
| `--engine` | Pin an inference engine |
| `--tool-choice` | `auto`, `required`, `none` or `specific` |
| `--force-tool <name>` | Implies `--tool-choice specific` |
| `--max-tool-calls <n>` | Host tool executions per turn |

The loop runs against built-in demo tools (`get_weather`, `calculate`), so this verifies that a model actually emits well-formed tool calls before you wire your own tools in an SDK. Human output lists each call as `tool call N: name(argsJson)`; `--json` returns `text`, `is_complete`, `iterations` and `tool_calls`. There is no structured-output (JSON schema) verb in rcli.

## VLM

```bash
rcli vlm generate --image photo.png "What is in this picture?"
rcli run smolvlm2 --image photo.png          # documented alias
```

`--image, -i` is required on `vlm generate` and must exist. `VLMGenerationOptions` was deleted, so VLM generation shares the exact `LLMGenerationOptions` the text path uses: `--seed`, `--frequency-penalty` and `--presence-penalty` all apply.

## STT

```bash
rcli stt transcribe speech.wav
rcli stt --input speech.wav --word-timestamps --json
```

Input must be a 16-bit PCM WAV file, given positionally or with `--input, -i`. Flags: `--model, -m` (default `sherpa-onnx-whisper-tiny.en`), `--language`, `--punctuation` / `--no-punctuation` (default on), `--word-timestamps` / `--no-word-timestamps` (default on), `--diarization`, `--max-speakers`. `--json` returns `model`, `text`, `language`, `confidence`, `total_ms` and a `words[]` array of `text`, `start_ms`, `end_ms`, `confidence`. There is no `--translate-to-english`: `rac_stt_options_t` has no field for it.

## TTS

```bash
rcli tts synthesize "RunAnywhere runs models on device." --output hello.wav
rcli tts --text "hi" -o hi.wav --speed 1.1
```

Text comes from the positional argument or `--text, -t`; `--output, -o` is required (omitting it is a usage error, exit 2). Flags: `--model, -m` (default `vits-piper-en_US-lessac-medium`), `--voice`, `--language` (BCP-47, default en-US), `--speed` (default 1.0), `--pitch` (default 1.0), `--sample-rate` (0 means the voice's native rate). `--json` returns `voice`, `path`, `sample_rate`, `duration_ms`, `total_ms`.

There is no `tts speak` verb: commons synthesizes to a buffer and has no playback path, so rcli writes a WAV and leaves playback to your shell.

## VAD

```bash
rcli vad detect speech.wav
rcli vad --input speech.wav --activation-threshold 0.6 --json
```

`--model, -m` defaults to `silero-vad`. `--activation-threshold` is the only tuning knob exposed: the spec's `minSpeechMs`, `minSilenceMs` and `prefixPaddingMs` are stream-level settings that the per-frame `rac_vad_component_process` call does not accept. `--json` returns `model` plus `segments[]` of `start_s` and `end_s`.

## Voice

```bash
rcli voice question.wav -o reply.wav
rcli voice question.wav --stt whisper-tiny --llm lfm2 --tts piper
```

One spoken turn: STT then LLM then TTS. Defaults are `sherpa-onnx-whisper-tiny.en`, `qwen3-0.6b` and `vits-piper-en_US-lessac-medium`. Human output prints `you`, `agent` and `audio` lines; `--json` returns `transcription`, `response` and `reply_audio`. The reply is written only when `-o` is given, and commons hands back a complete WAV container, not raw PCM.

Caveat: with a thinking model the agent may speak its reasoning. Use a non-thinking LLM (`--llm lfm2`) until voice-agent thinking control lands. There is no wake-word support anywhere in the product.

## Other capabilities

### Embeddings

```bash
rcli embed "on-device AI"
rcli embed -t "first" -t "second" --pooling mean --normalize true
```

`--model, -m` defaults to `all-minilm-l6-v2`. Also `--engine`, `--text/-t` (repeatable), `--normalize`, `--pooling`. `--json` returns `model`, `dimension`, `count`, `tokens_used`, `total_ms` and the vectors.

### Rerank

`rcli rerank "how do I load a model?" -m bge-reranker -d "doc one" -d "doc two" --top-n 3`. The query is a required positional and `--model, -m` is required. `--doc/-d` and `--file/-f` are repeatable.

### RAG

```bash
rcli rag query "What did the report conclude?" --file report.txt
rcli rag search "budget" --file report.txt --top-k 5
```

Corpus and retrieval flags on both verbs: `--doc/-d`, `--file/-f`, `--embedding-model/--embed` (default `all-minilm-l6-v2`), `--top-k`, `--chunk-size`, `--chunk-overlap`, `--similarity-threshold`. `query` adds `--model/--llm` (default `smollm2-360m-q8_0`), `--system-prompt`, `--max-output-tokens/--max-tokens`, `--temperature`; `search` takes `--model/--llm` only for multi-query or session rerank.

RAG indexes are in-memory per process, so there is no `rag open` or `rag ingest`: each invocation opens, ingests, then asks or retrieves. The `rag` namespace is absent entirely on builds without the RAG pipeline (the Windows CLI preset).

### LoRA

`rcli lora apply adapter.gguf -m qwen3 --scale 0.8`, `rcli lora remove [adapter]` (omit the argument to detach all), `rcli lora list` (attached) and `rcli lora catalog` (registered). `rcli lora import` was removed: the proto request type was deleted and commons permanently stubs the import ABI to `RAC_ERROR_NOT_IMPLEMENTED`.

### Image generation

`rcli image generate -p "a lighthouse at dusk" -o out.png`. Core ML diffusion, Apple only. `--prompt/-p` and `--output/-o/--out` are required. Also `--model/-m`, `--negative-prompt/--negative`, `--steps` (0 means the model default), `--guidance-scale/--guidance`, `--seed`.

### Diarization and segmentation

`rcli diarize meeting.wav -m sortformer` and `rcli segment image.ppm -m segformer`. Both require `--model, -m`. `diarize` adds `--threshold`, `--minimum-duration-ms/--min-duration`, `--merge-gap-ms/--merge-gap`; `segment` takes a binary PPM (P6) input and an optional `--diagnostic-image`.

### Benchmarking

`rcli bench` benchmarks every downloaded model, `rcli bench qwen3 -n 5` just one. `--trials, -n` defaults to 3 and the median is reported. Also `--engine` and `--vlm-image`.

### OpenAI-compatible server

`rcli serve qwen3` listens on `http://127.0.0.1:8080`. Endpoints: `POST /v1/chat/completions` (streaming and non-streaming), `GET /v1/models`, `GET /health`. Flags: `--host/-H` (default `127.0.0.1`), `--port/-p` (default 8080), `--context-length/--context/-c` (default 8192), `--threads/-t` (default 4), `--gpu-layers/--ngl`, `--no-cors`. Default model is `qwen3-0.6b`. The server is LLM-only and single-model, and it is not built into the Windows CLI.

### Telemetry

`rcli telemetry emit --modality <m> [--event-type <t>] [--count <n>] [--session-id <id>]` and `rcli telemetry blast [--count <n>]` drive the control-plane telemetry pipeline with no model loaded, which is the fastest way to prove a Console API key and base URL are wired correctly.

## Debugging an SDK integration with rcli

rcli and the desktop SDKs load the same core and read the same `RUNANYWHERE_HOME`, so a model that works here is a model your app can load.

```bash
rcli info                                  # versions, home, backend count, free memory
rcli backends                              # is the engine your model needs even present?
rcli models download <ref>                 # does the URL/HF ref resolve and download?
rcli models get <ref> --json               # what category/framework did it register as?
rcli llm generate -m <ref> "ping" --json   # does it load and generate, and how fast?
rcli models state                          # what is resident, how much disk is used
```

Rules of thumb:

- rcli fails and the SDK fails: the model, the ref or the engine is the problem, not your code.
- rcli succeeds and the SDK fails: the problem is in the app's initialization, registration or file access.
- Compare `tokens_per_second` from `rcli llm generate --json` against what your app reports to separate a slow model from a slow integration.
- Point rcli at your app's store with `--home <dir>` to inspect exactly the files the app sees.
- `rcli serve` gives any OpenAI client a local endpoint, useful for isolating prompt problems from SDK problems.

## Error handling

Failures print to stderr and set the exit code: `1` for runtime and SDK errors, `2` for usage errors (missing required text, missing `--output`, unknown category, unparsable flags), `130` for a cancelled operation. `--json` still writes a single document on stdout for successful runs, so scripts should branch on the exit code first and parse stdout second.

Common messages you will actually see: unsupported-backend errors when the build lacks the engine a command needs, `unknown category '<x>'` with the valid list, model-resolution errors with closest-match suggestions from the catalog, and `this rcli build does not include the server (RAC_BUILD_SERVER=OFF)` from `serve`.

Known limitations: `serve` is LLM-only and single-model; REPL turns have no conversation memory; `rcli voice` with a thinking model may speak its reasoning; there is no `tts speak`, no `rag open`/`rag ingest`, no `lora import`, no `--translate-to-english` on `stt`, and no structured-output verb; `models load` accepts only `--engine` and `--category` (context length, thread count and GPU layers are `serve` flags).

## Deprecated surface (works on published 0.20.10)

The Homebrew tap currently installs 0.20.10, which predates the namespaced grammar. On that build there is **no** `llm`, `vlm`, `models` or `rerank` subcommand, and no `llm tool-call`. The top-level verbs are: `version`, `info`, `backends`, `list` (alias `ls`), `lora`, `pull`, `rm` (alias `remove`), `show`, `run`, `image`, `embed`, `stt`, `tts`, `vad`, `voice`, `serve`. There is no `segment`, `diarize`, `rag`, `bench`, `auth` or `telemetry` on 0.20.10.

| Deprecated form (0.20.10) | Current form (0.20.13+) |
|---|---|
| `rcli run <model> [prompt]` | `rcli llm stream -m <model> [prompt]`; `run`/`chat` remain as aliases |
| `rcli run <model> --image f.png` | `rcli vlm generate --image f.png` |
| `rcli stt [model] --input a.wav` (model positional) | `rcli stt transcribe a.wav --model <m>` |
| `rcli tts [voice] --text "…" --output o.wav` (both required) | `rcli tts synthesize "…" -o o.wav --model <m>` |
| `rcli vad [model] --input a.wav` (model positional) | `rcli vad detect a.wav --model <m>` |
| `rcli pull` / `list` / `ls` / `show` / `rm` / `remove` | `rcli models download` / `list` / `get` / `delete`; the short spellings are still aliases |
| no equivalent | `rcli models register`, `models load`, `models unload`, `models state`, `rcli rerank`, `rcli llm tool-call`, `rcli rag`, `rcli bench`, `rcli diarize`, `rcli segment`, `rcli auth`, `rcli telemetry` |
| `rcli lora import <file>` | Removed with no replacement verb |

Deprecated flag spellings that still work on current builds, kept for one release: `--max-tokens` for `--max-output-tokens`, `--temp` for `--temperature`, `--system` for `--system-prompt`, `--no-think` for `--reasoning off`, `--negative` for `--negative-prompt`, `--guidance` for `--guidance-scale`, `--min-duration` for `--minimum-duration-ms`, `--merge-gap` for `--merge-gap-ms`, `--context` for `--context-length`, `--framework` for `--engine` on `models load`.

## Resources

- Documentation: [docs.runanywhere.ai](https://docs.runanywhere.ai)
- Releases and binaries: [github.com/RunanywhereAI/runanywhere-sdks/releases](https://github.com/RunanywhereAI/runanywhere-sdks/releases)
- CLI source and README: [sdk/runanywhere-cli](https://github.com/RunanywhereAI/runanywhere-sdks/tree/main/sdk/runanywhere-cli)
- Discord: [discord.gg/N359FBbDVd](https://discord.gg/N359FBbDVd)

Naming trap: `rcli` here is the RunAnywhere CLI. It is unrelated to the separate "RCLI" MetalRT voice-assistant project.
