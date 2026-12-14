# 3-Tier llama-server Inference Backends

## 1. Purpose & Architecture

The homelab runs a **three-tier inference pipeline** built on `llama-server` (llama.cpp's OpenAI-compatible HTTP server). Each tier targets a specific hardware class and reasoning depth, ensuring efficient resource utilization—low-latency responses for simple queries while reserving powerful hardware for complex tasks.

| Tier | Role | Host | Model |
|------|------|------|-------|
| Tier-0 | Router / Triage | `orin-nano` (`192.168.1.116`) | Qwen2.5-3B-Instruct |
| Tier-1 | Fast Tactician | `maynard-Z170N-Gaming-5` (`192.168.1.103`) | Qwen2.5-Coder-7B |
| Tier-2 | Deep Strategist | `agx-orin` (`192.168.1.128`) | Qwen4-35B-A3B-UD-IQ4_XS |

All three servers expose the standard `/v1/chat/completions` endpoint, making them interchangeable from the caller's perspective. The router (`router_triage.py`) inspects incoming prompts and directs them to the appropriate tier.

### Triage Router (`router_triage.py`)

The triage router classifies incoming prompts into one of three categories: `CHAT`, `CODE`, or `STRATEGY`. Classification uses keyword heuristics, `@`-mention overrides, word-count thresholds, and a fallback call to the 3B model with a strict single-word system prompt.

**Request flow:**

1. User prompt arrives at the router (port `8085` on `orin-nano`).
2. `classify_tier()` inspects the prompt for explicit `@`-mentions (`@router`, `@3b`, `@14b`, `@32b`, `@35b`, `@tactician`, `@strategist`, `@think`), keyword triggers, and character length (≥601 chars → `STRATEGY`).
3. Ambiguous prompts are sent to the 3B model (`max_tokens: 6`, `temperature: 0.0`) with a 2.5-second timeout.
4. The result (`CHAT` → Tier-0, `CODE` → Tier-1, `STRATEGY` → Tier-2) directs the caller to forward the full request to the appropriate backend.

**Classification heuristics in detail:**

- **`@`-mention overrides** — explicit routing: `@router`/`@3b` → CHAT, `@14b`/`@tactician` → CODE, `@32b`/`@35b`/`@strategist`/`@think` → STRATEGY.
- **Strategy triggers** — keywords like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd` force STRATEGY.
- **Short-prompt heuristic** — prompts ≤4 words with no known target names default to CHAT.
- **Tool triggers** — keywords like `hardware`, `status`, `health`, `deploy`, `git`, `restart`, `wiki`, `log` route to CODE.
- **Fallback** — if the 3B model call times out or fails, the router re-checks strategy triggers; otherwise defaults to CODE.

## 2. Configuration & Components

### Model Paths & Environment Variables (`config.py`)

All endpoints and model identifiers are driven by environment variables with sensible defaults:

| Variable | Default Value | Purpose |
|----------|---------------|---------|
| `ORIN_NANO_MODEL` | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 triage model |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 coder model |
| `ORIN_MODEL` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` | Tier-2 strategist |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Triage router endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 LLM endpoint |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 LLM endpoint |

Additional services are also configured: `VISION_URL` (`:8082` on `agx-orin`), `STT_URL` (`:8001` on `orin-nano`), `TTS_URL` (`:8880` on `orin-nano`), `RAG_URL` (`:8002` on `agx-orin`), and `MAPPER_URL` (`:8003` on `orin-nano`). An `EXTRA_LLM_NODES` env var accepts a JSON array of additional `{id, url}` nodes for dynamic scaling.

### Infrastructure Profile (`profile_infra.yaml`)

The profile declares each node's roles, services, and drift status:

| Node | Defined Role | Key Services | Drift |
|------|-------------|--------------|-------|
| `orin-nano` | Tier-0 triage | llama-server `:8085` | — |
| `maynard-Z170N-Gaming-5` | Tier-1 fast tactician | llama-server `:8080` | none |
| `agx-orin` | Tier-2 deep strategist | llama-server `:8080`, qdrant `:6333`, raphael-rag `:8002` | present |

`agx-orin` shows drift: its status is `defined: active` but `detected: unreachable`, meaning the node is expected to be running but was not reachable at last discovery. It also has a future role for `vision-inference` and `ml-offload`.

## 3. Deployment & Wiring

### systemd Service Template (Z170N Playbook)

The `tune-z170n-coder.yml` Ansible playbook deploys `llama-server` as a systemd service with these key flags:

```ini
ExecStart={{ llama_bin }} \
  -m {{ model_path }} \
  --host {{ bind_host }} \
  --port {{ bind_port }} \
  --n-gpu-layers 99 \
  --ctx-size {{ ctx_size }} \
  --parallel 1 \
  --jinja \
  --chat-template-file {{ template_path }} \
  --cache-type-k q8_0 \
  --cache-type-v q8_0 \
  -fa on \
  --alias qwen2.5-coder-14b
```

Key flags explained:

- **`--n-gpu-layers 99`** — offload all layers to GPU (the 1080 Ti has 11 GB VRAM).
- **`--ctx-size`** — context window; the homelab-iac README specifies `24,576` tokens for both Tier-1 and Tier-2.
- **`--cache-type-k q8_0` / `--cache-type-v q8_0`** — 8-bit quantized KV cache to reduce VRAM pressure.
- **`-fa on`** — enables Flash Attention for faster inference.
- **`--parallel 1`** — single concurrent request (appropriate for a single-GPU setup).
- **`--jinja`** — uses Jinja2 chat template for proper message formatting.
- **`Restart=always` / `RestartSec=5`** — systemd auto-restarts on crash after 5 seconds.

The playbook uses a handler (`

---
*Curated by Raphael from Git + RAG on 2026-12-14 04:05 PM EST.*
