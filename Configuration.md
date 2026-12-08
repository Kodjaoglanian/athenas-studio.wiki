# Configuration

Config file: `~/.athenas/config.toml`

Models directory: `~/.athenas/models/`
Cache directory: `~/.athenas/cache/`
Data directory: `~/.athenas/data/`

## Full Config Reference

```toml
version = "0.11.0"

[paths]
models_dir = "~/.athenas/models"
cache_dir = "~/.athenas/cache"
data_dir = "~/.athenas/data"

[inference]
default_backend = "auto"           # auto, llama.cpp, vllm
default_gpu_layers = -1            # -1 = all layers on GPU
gpu_runtime = "auto"               # auto, cuda, rocm, vulkan, metal, cpu
# gpu_device = 0                   # GPU index (0, 1, 2, ...). None = auto
default_context_size = 4096        # context window size
default_batch_size = 512           # logical prompt processing batch size
default_ubatch_size = 512          # physical GPU microbatch (decoupled from batch_size)
default_threads = 0                # 0 = auto-detect (leaves 1 core free)
flash_attention = true             # flash attention for faster inference
kv_cache_type = "q8_0"             # f16, q8_0 (~50% less KV RAM), q4_0 (requires flash_attention)
default_temperature = 0.7
default_top_p = 0.9
# default_min_p = 0.05             # optional min-p sampler
# default_top_k = 40               # optional top-k sampler
# default_repeat_penalty = 1.08    # optional repeat penalty
default_max_tokens = 2048
streaming_enabled = true
# Reasoning/Thinking mode (Qwen3.5, DeepSeek R1, etc.)
reasoning_enabled = true
reasoning_budget = -1              # -1 = unlimited, 0 = off, N = token limit
# Hardware protection
ram_reserve_mb = 2048              # MB reserved for OS
cpu_reserve_cores = 1              # cores to leave free
auto_resource_limits = true        # auto-cap threads/ctx/batch based on hardware
# Advanced inference
lora_paths = []                    # LoRA adapter paths (e.g. ["/path/to/adapter.gguf"])
parallel_slots = 1                 # parallel decoding slots (1=safe, 4=fast but more RAM)
# draft_model = "auto"             # none/empty=off, "auto"=sibling dspark/dflash, or GGUF path
draft_max_tokens = 4               # max tokens proposed per draft step
draft_min_ctx = 512
spec_mode = "none"                 # none, draft-mtp, ngram-cache, ngram-simple, ngram-mod
prompt_cache_enabled = true        # persist KV prompt prefixes on disk (--slot-save-path + --cache-reuse)
load_mode = "auto"                 # auto, mmap, mlock, mmap+mlock, dio (DirectIO NVMe), none
lazy_mode = "auto"                 # auto, on, off (stream large tensors on demand from NVMe; requires mmap)
moe_offload = "off"                # off, all-cpu (--cpu-moe), first-n-layers (--n-cpu-moe)
moe_cpu_layers = 0                 # first N MoE layers kept in CPU RAM when moe_offload = "first-n-layers"
moe_cache_mib = 0                  # GPU cache (MiB) for hot MoE experts kept on CPU (0 = disabled)
moe_cache_cpu_share = 0.0          # fraction (0.0-1.0) of MoE cache misses computed on CPU (--moe-cache-cpu-share)

[server]
default_host = "127.0.0.1"
default_port = 8080
cors_enabled = true
# api_key = "your-secret-key"      # optional global auth
max_concurrent_requests = 10       # max simultaneous inferences (semaphore)
rate_limit_per_second = 20         # token bucket per IP
request_timeout_secs = 120         # kill stuck requests
max_body_size_mb = 10              # DoS protection
enable_metrics = true              # Prometheus /metrics endpoint
enable_compression = true          # gzip response compression
# IP filtering (empty allowlist = allow all)
ip_allowlist = []                  # e.g. ["10.0.0.0/8", "192.168.1.100"]
ip_denylist = []                   # e.g. ["10.0.0.5"]

[server.vector_store]
enabled = false                    # enable integrated vector store for RAG
max_documents = 0                  # 0 = unlimited
default_top_k = 5                  # default search results count

[server.otel]
enabled = false                    # enable OpenTelemetry (traces + logs + metrics)
# endpoint = "http://localhost:4317"  # OTLP gRPC endpoint
service_name = "athenas-studio"    # service name for traces, logs, metrics
sample_ratio = 1.0                 # sampling ratio 0.0-1.0
export_logs = true                 # export tracing events as OTEL logs via OTLP
export_metrics = true              # export metrics via OTLP
# service_namespace = "production" # service namespace
# environment = "production"       # deployment environment name
# service_instance_id = "host-123" # auto-generated from hostname+PID if not set

[huggingface]
# token = "hf_xxxxx"               # for gated models
default_revision = "main"

[logging]
level = "info"                     # trace, debug, info, warn, error
file_logging = false
```

## Managing Configuration

```bash
# Show full config
athenas config show

# Get a specific value
athenas config get inference.default_backend

# Set a value
athenas config set inference.default_backend llama.cpp
athenas config set huggingface.token hf_xxxxx

# Reset to defaults
athenas config init
```

## Advanced Inference

### LoRA Adapters

LoRA (Low-Rank Adaptation) adapters allow fine-tuning models without modifying the base weights. Configure multiple adapters:

```toml
[inference]
lora_paths = ["/path/to/adapter1.gguf", "/path/to/adapter2.gguf"]
```

Or via TUI Server Panel (F5) → **LoRA Adapters** field (comma-separated paths).

### Per-Model Profiles (`~/.athenas/profiles/`)

Every model can override global `[inference]` defaults in `~/.athenas/profiles/<model-name>.toml` (managed automatically when you edit settings in TUI Server or via `PUT /v1/models/:id/profile`).

- **Hot-updatable (no reload needed):** `temperature`, `top_p`, `min_p`, `top_k`, `repeat_penalty`, `presence_penalty`, `frequency_penalty`, `max_tokens`, `system_prompt`
- **Reload-time settings:** `context_size`, `batch_size`, `ubatch_size`, `gpu_layers`, `flash_attention`, `kv_cache_type`, `parallel_slots`, `reasoning_enabled`, `reasoning_budget`, `draft_model`, `draft_max_tokens`, `spec_mode`, `prompt_cache_enabled`, `load_mode`, `lazy_mode`, `moe_offload`, `moe_cpu_layers`, `moe_cache_mib`, `moe_cache_cpu_share`

### Batch Size vs UBatch Size

`default_batch_size` controls `--batch-size` (logical prompt batch) while `default_ubatch_size` controls `--ubatch-size` (physical GPU microbatch, clamped to `<= batch_size`).

| Model type | Athenas behavior |
|------------|------------------|
| Chat LLM | `--batch-size` and decoupled `--ubatch-size` (keeping `ubatch` at `256–512` prevents Vulkan `ErrorDeviceLost` on iGPUs even with large `batch_size`) |
| GGUF embeddings | `--batch-size` + `--ubatch-size` (same value) |
| Clef / decision | `--batch-size` + `--ubatch-size` (same value) |

### KV Cache Quantization, Speculative Decoding (MTP & N-Gram), SSD/NVMe & MoE Offload

- **`kv_cache_type` (`f16`, `q8_0`, `q4_0`):** Requires `flash_attention = true`. `q8_0` (default) cuts KV cache memory and memory-bandwidth pressure by ~50% on long contexts with negligible quality impact.
- **`spec_mode` (`none`, `draft-mtp`, `ngram-cache`, `ngram-simple`, `ngram-mod`):**
  - `draft-mtp` enables built-in Multi-Token Prediction (`--spec-type draft-mtp`) for GGUFs that ship MTP weights (when not selected, Athenas passes `--no-mtp` to protect models with phantom MTP headers).
  - `ngram-*` modes provide model-free speculative decoding (0 extra VRAM); `ngram-cache` is especially effective for coding agents (code edits, diffs, JSON).
- **`prompt_cache_enabled`:** Enables `--slot-save-path ~/.athenas/cache/slots/<model>` and `--cache-reuse 256` so large system/tool prompts restore quickly across restarts.
- **`load_mode` (`auto`, `mmap`, `mlock`, `mmap+mlock`, `dio`, `none`) & `lazy_mode` (`auto`, `on`, `off`):** Control how weights are read from SSD/NVMe. `dio` uses DirectIO (bypassing the OS page cache; falls back to `mmap` if unsupported), while `lazy_mode = "on"` streams large cold tensors on demand from disk (requires `mmap`).
- **`moe_offload` (`off`, `all-cpu`, `first-n-layers`), `moe_cpu_layers`, `moe_cache_mib`, `moe_cache_cpu_share`:** Manual MoE expert tiering — keeps attention, KV cache, and shared experts on GPU while placing routed experts in CPU RAM (`--cpu-moe` or `--n-cpu-moe N`), with an optional `--moe-cache-mib` GPU cache for hot experts and `--moe-cache-cpu-share` (`0.0–1.0`) to compute a fraction of cache misses on CPU instead of uploading over PCIe.

### Parallel Inference Slots

Parallel decoding slots enable batched inference for higher throughput in multi-user scenarios:

```toml
[inference]
parallel_slots = 1    # 1 = safe (default), 4 = fast but uses more RAM
```

- **1 slot** — Default, lowest memory usage, best for single-user
- **4 slots** — Higher throughput for concurrent API requests, requires more GPU/CPU memory

## Vector Store

The integrated vector store enables RAG (retrieval-augmented generation) by storing and retrieving document embeddings:

```toml
[server.vector_store]
enabled = false                    # set to true to enable
max_documents = 0                  # 0 = unlimited, N = limit
default_top_k = 5                  # number of results to retrieve
```

## OpenTelemetry Observability

Full OTEL support: distributed traces, logs, and metrics via OTLP gRPC. See the [OpenTelemetry Observability](OpenTelemetry-Observability) wiki page for details on W3C trace context extraction, resource attributes, and compatible collectors.

```toml
[server.otel]
enabled = false
endpoint = "http://localhost:4317"  # OTLP gRPC endpoint
service_name = "athenas-studio"
sample_ratio = 1.0                  # 0.0 = no traces, 1.0 = all traces
export_logs = true                  # bridge tracing events to OTEL logs
export_metrics = true               # export metrics via OTLP
# service_namespace = "production"  # service namespace
# environment = "production"        # deployment environment name
# service_instance_id = "host-123"  # auto-generated from hostname+PID if not set
```

## IP Filtering

Control access to the API server by IP address or CIDR range:

```toml
[server]
# Empty allowlist = allow all IPs
ip_allowlist = ["10.0.0.0/8", "192.168.1.100"]
ip_denylist = ["10.0.0.5"]
```

- **Allowlist** — If non-empty, only listed IPs/CIDRs can access the server
- **Denylist** — Listed IPs/CIDRs are always blocked, even if in allowlist
- Supports both individual IPs (`192.168.1.100`) and CIDR ranges (`10.0.0.0/8`)

## Environment Variables

The config file is the primary configuration method. However, logging can be controlled via:

- `RUST_LOG` — Override log level (e.g., `RUST_LOG=debug`)
- `ATHENAS_CONFIG` — Override config file path (defaults to `~/.athenas/config.toml`)
