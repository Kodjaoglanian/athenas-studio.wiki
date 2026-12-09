# Backends

Athenas Studio supports multiple inference backends, each optimized for different use cases.

## Backend Types

| Backend | Type | Best For | GPU Support |
|---------|------|----------|-------------|
| **llama.cpp** | Local subprocess | Single-user, GGUF, CPU/GPU mix, multimodal, MoE tiering | CUDA, ROCm, Vulkan, Metal |
| **vLLM** | Python server | High-throughput, multi-user, PagedAttention | CUDA, ROCm |
| **ONNX** | In-process ORT | `.onnx` / GenAI ONNX model directories | CPU (optional CUDA/ROCm/DirectML/CoreML) |
| **Magnitude** | Singleton local daemon (`127.0.0.1:10100`) | Running Magnitude-supported GGUFs behind Athenas's APIs/MCP/TUI | Managed by Magnitude |
| **auto** | Auto-detect | ONNX for `.onnx`/ONNX dirs, llama.cpp for GGUF | Depends |

## llama.cpp Backend

The llama.cpp backend runs `llama-server` as a subprocess and communicates via HTTP.

### Features

- **GGUF model format** — Quantized models (Q4_K_M, Q5_K_M, Q8_0, etc.)
- **GPU offloading** — Configurable GPU layers (`-1` for all)
- **Flash attention** — Faster inference on supported hardware
- **Multimodal** — Automatic mmproj detection for vision models
- **Reasoning mode** — Configurable thinking budget + separated `reasoning_content` in OpenAI SSE/JSON responses
- **KV cache slots & quantization** — Parallel slots with save/restore/erase, `--cache-type-k`/`-v` (`f16`, `q8_0`, `q4_0`), and automatic `--slot-save-path` + `--cache-reuse 256`
- **Speculative decoding** — Dedicated draft models (`dspark`/`dflash`/`eagle3` via `auto` or explicit path), built-in Multi-Token Prediction (`draft-mtp`), and model-free N-gram modes (`ngram-cache`, `ngram-simple`, `ngram-mod`)
- **SSD/NVMe & MoE tiering** — Configurable `--load-mode` (`mmap`, `dio` DirectIO, `mlock`), `--lazy-mode` on-demand tensor streaming, and manual MoE expert offloading (`--cpu-moe`, `--n-cpu-moe`, `--moe-cache-mib`, `--moe-cache-cpu-share`) guarded by runtime `--help` capability probing
- **Auto-recovery** — Automatically detects GPU `ErrorDeviceLost` resets and restarts the worker with halved `ubatch_size`
- **Jinja templates** — Proper chat template rendering with `--jinja` flag
- **Clef decision models** — `POST /v1/systemone` via Athenas API (see [Decision Models](Decision-Models))
- **Unknown architecture refresh** — Managed `~/.athenas/bin/llama-server` is re-downloaded **once** when a new GGUF architecture (e.g. `clef`) is not recognized; external binaries in PATH are never replaced

### llama-server batch size and architecture refresh

| Flag | Meaning |
|------|---------|
| `--batch-size` | Logical prompt batch |
| `--ubatch-size` | Physical microbatch |

For **dedicated GGUF embeddings** and **Clef**, Athenas sets **both** `--batch-size` and `--ubatch-size` to the configured batch. For normal chat LLMs, `ubatch_size` is decoupled (`default_ubatch_size`, default `512`) so large logical batches (`1024`/`2048`) do not trigger Vulkan `ErrorDeviceLost` on iGPUs.

Configure batch via `default_batch_size` in `~/.athenas/config.toml`, TUI server panel (F4) or settings (F5), or `athenas serve --batch-size N`. After changing batch for a loaded model, reload or restart so llama-server picks up new flags.

If `/v1/systemone` fails with “current batch size: 512” while config shows a higher value, the running process likely started without `--ubatch-size` — upgrade Athenas (v0.9.30+) and reload the Clef model.

### Server Startup Flags

Athenas Studio automatically configures the llama-server with optimal flags:

```
llama-server \
  --model <path> \
  --ctx-size 4096 \
  --batch-size 512 \
  [--ubatch-size 512] \   # embeddings + Clef: same as batch-size
  --threads <auto> \
  --port <random> \
  --host 127.0.0.1 \
  --parallel 4 \
  --cont-batching \
  --cache-prompt \
  --warmup \
  --jinja \
  --metrics \
  [--n-gpu-layers -1] \
  [--flash-attn] \
  [--mmap] \
  [--mlock] \
  [--mmproj <path>] \
  [--reasoning budget] \
  [--no-reasoning]  # fallback if --reasoning unsupported
```

### Auto-Download

If `llama-server` is not found in PATH, Athenas Studio automatically downloads the appropriate pre-built binary for your platform and architecture.

### Auto-Install Dependencies

If the llama-server binary fails to start due to missing shared libraries (e.g., `libgomp.so.1`), Athenas Studio attempts to install them automatically using the system's package manager.

### Hardware Detection

Athenas Studio detects:
- **CUDA** — NVIDIA GPUs
- **ROCm** — AMD GPUs
- **Vulkan** — Cross-platform GPU
- **Metal** — Apple Silicon
- **CPU** — Fallback

Based on detected hardware, it automatically:
- Sets optimal thread count (leaving 1 core free)
- Caps context size based on available RAM
- Adjusts batch size for memory safety
- Reserves RAM for OS (`ram_reserve_mb`)

## vLLM Backend

The vLLM backend runs a vLLM server for high-throughput inference.

### Features

- **PagedAttention** — Efficient memory management for large batches
- **Continuous batching** — Dynamic request batching
- **Tensor parallelism** — Multi-GPU support
- **High throughput** — Optimized for multi-user serving

### Setup

```bash
pip install vllm
```

### Usage

```bash
athenas serve model.gguf --backend vllm --port 8080
```

### Limitations

- Requires CUDA or ROCm (no CPU support)
- Larger memory footprint than llama.cpp
- No multimodal support (yet)
- No KV cache slot management

## Magnitude Backend

The Magnitude backend integrates [Magnitude](https://github.com/magnitudedev/magnitude) as a pluggable local inference engine behind Athenas Studio's APIs (`/v1/chat/completions`, `/v1/responses`, `/v1/messages`, `athenas mcp`, API keys, rate limiting, OpenTelemetry, and TUI).

### Setup

```bash
# Linux / macOS
curl -fsSL https://magnitude.dev/install.sh | sh

# Windows (PowerShell)
irm https://magnitude.dev/install.ps1 | iex
```

Verify detection with:

```bash
athenas backend list
```

### Usage

```bash
athenas serve model.gguf --backend magnitude --port 8080
athenas chat model.gguf --backend magnitude
athenas config set inference.default_backend magnitude
```

Or select `magnitude` in the TUI under **Server → Inference → Backend** or **Settings → Backend**.

### How It Works

1. **Singleton daemon attachment:** Probes `GET http://127.0.0.1:10100/health` (override with `ATHENAS_MAGNITUDE_URL`). If Magnitude (or the Magnitude Desktop app) is already running, Athenas attaches without spawning a duplicate process; otherwise it starts `magnitude serve` in the background.
2. **Model discovery & lifecycle:** Registers the model's folder via `magnitude models folders add <dir>`, resolves the Magnitude model ID via `magnitude models list --json` (or `/inference/v1/models`), and loads/stops models with `magnitude models load <id>` and `magnitude models stop <id>`.
3. **Inference:** Proxies chat and SSE streaming (including tool calls and `reasoning_content`) to `POST /inference/v1/chat/completions`. Legacy completion calls are adapted transparently to chat.

### Limitations

- Magnitude runs as a **singleton daemon per user** on port `10100`
- Does not expose native `/v1/embeddings` or Clef `/v1/systemone` endpoints
- Only supports model families recognized by Magnitude's engine (use `llama.cpp` for cutting-edge or custom GGUF architectures)

## Auto Backend

When `backend = "auto"` (default), Athenas Studio selects the best backend based on:

1. If vLLM is installed and CUDA/ROCm is available → vLLM
2. Otherwise → llama.cpp

## Benchmarking

Compare backend performance:

```bash
athenas backend benchmark
athenas backend benchmark --model model.gguf
```

This runs a standardized inference benchmark and reports:
- Tokens per second
- Time to first token
- Total generation time
- Memory usage

## Backend Factory

The `BackendFactory` in `athenas-inference` creates backend instances:

```rust
let backend = BackendFactory::create(BackendType::LlamaCpp, &hardware)?;
backend.load_model(load_config).await?;
```

The factory handles:
- Hardware detection
- Backend selection (auto mode)
- Binary discovery and auto-download
- Initial configuration
