# MCP Server (Model Context Protocol)

Athenas Studio ships a built-in **Model Context Protocol (JSON-RPC 2.0, `2024-11-05`)** server over both **stdio** and **HTTP**, allowing AI clients (Claude Code, Claude Desktop, Cursor, OpenCode, Windsurf, Cline, etc.) to inspect local hardware, estimate memory fit, load/unload models, tune per-model profiles, and delegate local completions.

## Transports

### 1. Stdio (`athenas mcp`)

Add to your MCP client config (e.g. `.mcp.json`, `claude_desktop_config.json`, Cursor MCP settings):

```json
{
  "mcpServers": {
    "athenas": {
      "command": "athenas",
      "args": ["mcp"]
    }
  }
}
```

Optional flags:
- `--url http://127.0.0.1:8086` — override the Athenas API server URL (defaults to `host:port` from `~/.athenas/config.toml`)
- `--api-key <key>` — override API key (otherwise reads `ATHENAS_API_KEY` or `~/.athenas/tui_key.json`)

Diagnostic logs are written strictly to `stderr`; `stdout` carries only newline-delimited JSON-RPC 2.0 messages.

### 2. Streamable HTTP (`POST /mcp` and `POST /v1/mcp`)

When the Athenas API server is running (`athenas serve` or TUI `[4] Server`), send JSON-RPC 2.0 requests directly to:

```text
POST http://127.0.0.1:8080/mcp
POST http://127.0.0.1:8080/v1/mcp
```

Supports `Authorization: Bearer <key>` and `x-api-key: <key>` when API keys are configured. Notifications (e.g. `notifications/initialized`) return `202 Accepted`.

## Tools (`tools/list`, `tools/call`)

| Tool | Description |
|------|-------------|
| `get_hardware_info` | CPU threads, available/total RAM, GPUs (including unified APU VRAM+GTT), and available GPU backends |
| `list_local_models` | List all local GGUF/ONNX models in `~/.athenas/models` with size, architecture, quantization, and path |
| `estimate_model_memory` | Estimate RAM/VRAM footprint for `model_path` + `context_size` + `gpu_layers` and check hardware fit |
| `get_server_status` | Inspect running server health, loaded models, active backends, and default model ID |
| `load_model` | Load a local model at runtime (`model_path`, optional `gpu_layers`, `context_size`, `set_default`, `force`) |
| `unload_model` | Unload a loaded model by `model_id` |
| `set_default_model` | Set which loaded model handles requests omitting `model` |
| `get_model_profile` | Read saved `~/.athenas/profiles/<id>.toml` and resolved effective settings |
| `update_model_profile` | Patch per-model settings (sampling params hot-apply immediately; load/NVMe/MoE/MTP params persist for next reload) |
| `chat_completion` | Run a chat completion against a locally loaded model (`prompt`, optional `system`, `model`, `temperature`, `max_tokens`) |

## Resources (`resources/list`, `resources/read`)

| URI | Description |
|-----|-------------|
| `athenas://hardware` | Live JSON snapshot of CPU, RAM, and GPUs |
| `athenas://config` | Sanitized `~/.athenas/config.toml` (secrets/tokens omitted) |
| `athenas://models/local` | Local model registry JSON |
| `athenas://models/loaded` | Currently loaded models in the API server |

## Prompts (`prompts/list`, `prompts/get`)

| Prompt | Description |
|--------|-------------|
| `optimize_model_for_hardware` | Guides the client to inspect hardware + model memory and recommend optimal `kv_cache_type`, `load_mode`, `lazy_mode`, `moe_offload`, `context_size`, and `spec_mode` |
| `diagnose_performance` | Guides the client to inspect hardware, active models, and profiles to diagnose slow inference or OOM issues |
