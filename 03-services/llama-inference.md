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

- **`@`-mention overrides** — explicit user intent always wins. `@router`/`@3b` → CHAT, `@14b`/`@tactician` → CODE, `@32b`/`@35b`/`@strategist`/`@think` → STRATEGY.
- **Strategy triggers** — keywords like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd` force STRATEGY.
- **Tool triggers** — keywords like `hardware`, `status`, `health`, `restart`, `deploy`, `git`, `gpu`, `service` route to CODE.
- **Short-prompt fallback** — prompts ≤4 words with no known target names default to CHAT.
- **LLM fallback** — if all heuristics are inconclusive, the 3B model is queried with a strict one-word system prompt. On timeout or error, the router defaults to STRATEGY if strategy triggers are present, otherwise CODE.

### Supporting Services

Beyond the three inference tiers, `config.py` defines additional service endpoints that integrate with the pipeline:

| Service | Host | Port | Purpose |
|---------|------|------|---------|
| Vision | `agx-orin` | `8082` | Qwen2.5-VL-7B (on-demand) |
| STT | `orin-nano` | `8001` | Speech-to-text |
| TTS | `orin-nano` | `8880` | Text-to-speech |
| RAG | `agx-orin` | `8002` | Raphael RAG retrieval |
| Mapper | `orin-nano` | `8003` | Infrastructure mapper |

## 2. Configuration & Components

### Environment Variables (`config.py`)

All endpoints are configurable via environment variables with sensible defaults. Key variables:

| Variable | Default | Notes |
|----------|---------|-------|
| `LLM_HOST` | `127.0.0.1` | Primary LLM host |
| `LLM_PORT` | `8080` | Primary LLM port |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Triage router |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 backend |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 backend |
| `EXTRA_LLM_NODES` | *(empty)* | JSON array of additional nodes |

The `EXTRA_LLM_NODES` variable accepts a JSON array of objects with `id` and `url` keys, parsed by `get_extra_llm_nodes()`, allowing dynamic addition of inference backends without code changes.

### Model Paths

Each tier references a specific model identifier:

- **Tier-0:** `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` (full path on `orin-nano`)
- **Tier-1:** `qwen2.5-coder-7b` (alias reported by `llama-server` on Z170N)
- **Tier-2:** `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` (split GGUF on AGX Orin)

### Infrastructure Profile (`profile_infra.yaml`)

The `profile_infra.yaml` file tracks each node's defined roles, services, and drift status. All three inference nodes are registered with their systemd units and ports. The profile distinguishes between **defined** (operator-authored intent), **detected** (machine-observed reality), and **future** (planned work) states, enabling drift detection across the fleet.

## 3. Deployment & Wiring

### systemd Service (Z170N / Tier-1)

The `tune-z170n-coder.yml` Ansible playbook deploys `llama-server` as a systemd service on the Z170N box. The unit file uses templated variables:

```ini
[Service]
Type=simple
User={{ service_user }}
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
Restart=always
RestartSec=5
```

Key flags:

- **`--n-gpu-layers 99`** — offload all layers to GPU (GTX 1080 Ti, 11 GB VRAM).
- **`--ctx-size`** — context window (24,576 tokens per homelab-iac README).
- **`--cache-type-k q8_0` / `--cache-type-v q8_0`** — quantized KV cache to fit within VRAM.
- **`-fa on`** — Flash Attention enabled for faster inference.
- **

---
*Curated by Raphael from Git + RAG on 2026-12-19 10:43 AM EST.*
