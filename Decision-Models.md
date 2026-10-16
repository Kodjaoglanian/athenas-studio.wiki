# Decision Models (Clef)

**Clef** GGUF models are **decision models**: they evaluate a **state** and answer **typed questions** in a single forward pass. They do **not** generate chat tokens.

In the local model registry they appear with category `decision`.

## Which endpoint to use

| Endpoint | Clef |
|----------|------|
| `POST /v1/chat/completions` | Rejected by Athenas (clear error message) |
| `POST /v1/completions` | Rejected |
| **`POST /v1/systemone`** | **Correct** — proxied to llama-server |

Load the model like any other GGUF (TUI F4, `athenas serve`, or `POST /v1/models/load`). After load, the backend runs in **decision mode** and only serves decisions via System One.

## Request format

JSON body (llama.cpp / System One compatible):

- **`state`** — situation to decide on (string or JSON-serializable value).
- **`questions`** — map of question id → question object:
  - **`type`**: `choice`, `score`, or `noul`
  - **`instructions`**: question text
  - **`criteria`**: depends on type (see table)

| Type | `criteria` | Answer (summary) |
|------|------------|------------------|
| **`choice`** | object `{ "option_id": "description", ... }` | winning option + probabilities + `confidence` |
| **`score`** | array of **2–10** level labels, lowest first | weighted `score`, `legend`, probabilities |
| **`noul`** | optional `{ "true": "...", "false": "..." }` | `noul` = P(true) |

Optional **`model`**: loaded model id (useful with multiple models or per-key model allowlists).

## Minimal example

Server on `http://127.0.0.1:8080` with the Clef model already loaded. Add `Authorization: Bearer sk-ath-...` when API keys are enabled.

```bash
curl -s http://127.0.0.1:8080/v1/systemone \
  -H "Content-Type: application/json" \
  -d '{
    "state": "Customer: I was charged twice on order #4471.",
    "questions": {
      "team": {
        "type": "choice",
        "instructions": "Which team should handle this?",
        "criteria": {
          "billing": "payments and refunds",
          "shipping": "delivery",
          "technical": "bugs and login"
        }
      },
      "urgent": {
        "type": "noul",
        "instructions": "Does this need a human within the hour?"
      }
    }
  }'
```

Response includes `answers` keyed by question id and `usage` (typically `output_tokens: 0`).

## Batch size and large prompts

Decision prompts can exceed **512 tokens**. Athenas passes the configured batch as both **`--batch-size`** and **`--ubatch-size`** on llama-server for Clef. If you see errors like “input (N tokens) is too large… current batch size: 512”, raise `[inference] default_batch_size` (TUI F4/F5 or `athenas serve --batch-size`) and **reload the model** so llama-server restarts with the new flags.

See [Configuration — Batch size](Configuration#batch-size) and [Backends — llama.cpp](Backends#llama-server-batch-size-and-architecture-refresh).

## External reference

- [Decision models in llama.cpp](https://huggingface.co/blog/ggml-org/decision-models-in-llamacpp) — full question/answer semantics.
