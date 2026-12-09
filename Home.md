# Athenas Studio Wiki

> **A powerful CLI/TUI tool for running LLM models locally with CUDA, ROCm, and vLLM support. Compatible with HuggingFace model hub and OpenAI API.**

Athenas Studio is an enterprise-grade local LLM inference platform that provides a TUI (Terminal User Interface), CLI, and an OpenAI-compatible API server. It supports multiple pluggable backends (llama.cpp, vLLM, ONNX Runtime, Magnitude), multi-model management, session management with KV cache persistence, and production features like rate limiting, metrics, and audit logging.

## Key Differentiators vs LM Studio

| Feature | Athenas Studio | LM Studio |
|---------|---------------|-----------|
| **TUI / Headless** | ✅ Full TUI + CLI + API | ❌ GUI only |
| **Session Management** | ✅ Server-side conversation history | ❌ None |
| **KV Cache Slots & Disk Cache** | ✅ Save/restore/erase + automatic `--slot-save-path` | ❌ None |
| **Per-Model Profiles** | ✅ `~/.athenas/profiles/*.toml` + hot-update API | ✅ Presets |
| **KV Cache Quantization** | ✅ `f16`, `q8_0`, `q4_0` + decoupled `ubatch_size` | ✅ Partial |
| **Native MCP Server** | ✅ `athenas mcp` (stdio) + `POST /mcp` (10 tools, 4 resources, 2 prompts) | ❌ None |
| **OpenAI & Anthropic APIs** | ✅ `/v1/chat/completions`, `/v1/responses`, **`/v1/messages`** (Claude Code) | ✅ OpenAI only |
| **SSD/NVMe & MoE Offload** | ✅ `--load-mode dio/mmap`, `--lazy-mode`, `--cpu-moe`, `--moe-cache-mib` | ❌ Limited |
| **Speculative Decoding** | ✅ Draft models (`auto`/GGUF), **`draft-mtp`**, & `ngram-*` | ❌ None |
| **Prometheus Metrics** | ✅ Native `/metrics` endpoint | ❌ None |
| **Embeddings API** | ✅ `/v1/embeddings` (GGUF + `--ubatch-size`) | ✅ Limited |
| **Clef / Decision API** | ✅ `/v1/systemone` (choice, score, noul) | ❌ None |
| **Function Calling** | ✅ Tool use with structured JSON | ✅ Limited |
| **Multi-tenant API Keys** | ✅ Per-key quotas, rate limits, model access | ❌ Single key |
| **Model Routing/Fallback** | ✅ Automatic failover chains | ❌ None |
| **Audit Logging** | ✅ JSONL audit trail + TUI logs page | ❌ None |
| **Reasoning/Thinking Mode** | ✅ Configurable budget (Qwen3.5, DeepSeek R1) | ✅ Limited |
| **Multimodal** | ✅ Auto mmproj detection | ✅ Yes |
| **LoRA Adapters** | ✅ Multiple adapters, TUI configurable | ❌ None |
| **Parallel Inference Slots** | ✅ Configurable batched decoding | ❌ None |
| **Vector Store (RAG)** | ✅ Integrated, TUI configurable | ❌ None |
| **OpenTelemetry Observability** | ✅ Traces + Logs + Metrics via OTLP, W3C trace context for dependency topology | ❌ None |
| **IP Filtering** | ✅ Allowlist/denylist (CIDR) | ❌ None |
| **RemoteBackend (TUI)** | ✅ Chat connects to detached server via HTTP | ❌ N/A |
| **Self-Update** | ✅ `athenas update` | ❌ Manual |

## Wiki Pages

- **[Installation](Installation)** — How to install Athenas Studio
- **[Quick Start](Quick-Start)** — Get up and running in 5 minutes
- **[Configuration](Configuration)** — Full config reference (`~/.athenas/config.toml`)
- **[CLI Commands](CLI-Commands)** — Complete CLI command reference
- **[TUI Guide](TUI-Guide)** — Terminal UI walkthrough
- **[API Reference](API-Reference)** — Complete REST API documentation
- **[MCP Server](MCP-Server)** — Model Context Protocol (`athenas mcp` stdio & `POST /mcp` HTTP)
- **[Embeddings API](Embeddings-API)** — `/v1/embeddings` endpoint
- **[Decision Models (Clef)](Decision-Models)** — `/v1/systemone` for typed decisions (not chat)
- **[Function Calling](Function-Calling)** — Tool use and function calling
- **[Multi-tenant API Keys](Multi-tenant-API-Keys)** — API key management
- **[Model Routing](Model-Routing)** — Fallback chains and routing
- **[Audit Logging](Audit-Logging)** — Compliance audit trail
- **[Session & Slot Management](Session-and-Slot-Management)** — KV cache persistence
- **[Backends](Backends)** — llama.cpp, vLLM, ONNX Runtime, and Magnitude configuration
- **[Deployment](Deployment)** — Production deployment guide
- **[Architecture](Architecture)** — Internal codebase architecture
- **[OpenTelemetry Observability](OpenTelemetry-Observability)** — OTEL traces, logs, metrics, and W3C trace context for dependency topology
