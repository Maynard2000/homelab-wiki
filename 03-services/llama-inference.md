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

**Classification heuristics (in priority order):**

| Priority | Rule | Result |
|----------|------|--------|
| 1 | `@router`, `@3b` mention | `CHAT` |
| 2 | `@14b`, `@tactician` mention | `CODE` |
| 3 | `@32b`, `@35b`, `@strategist`, `@think`, or ≥601 chars | `STRATEGY` |
| 4 | Strategy keywords (architect, refactor, ansible…) | `STRATEGY` |
| 5 | ≤4 words with no known target | `CHAT` |
| 6 | Tool keywords (status, deploy, git…) | `CODE` |
| 7 | Fallback: 3B model single-word classification | varies |

## 2. Configuration & Components

### Model Paths & Aliases

Each backend serves a distinct model identified in `config.py`:

| Host | Model Identifier | Path / Alias |
|------|-----------------|--------------|
| `orin-nano` | `qwen2.5-3b-instruct` | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` |
| `maynard-Z170N-Gaming-5` | `qwen2.5-coder-7b` | alias registered in llama-server |
| `agx-orin` | `Qwen4-35B-A3B-UD-IQ4_XS` | `/opt/models/UD-IQ4_XS/…-00001-of-00002.gguf` |

### Key `llama-server` Flags (Z170N Example)

The Ansible playbook `tune-z170n-coder.yml` deploys the Tier-1 server with these critical flags:

- `--n-gpu-layers 99` — offload all layers to the GTX 1080 Ti
- `--ctx-size {{ ctx_size }}` — context window (24,576 tokens per README)
- `--parallel 1` — single concurrent request
- `--jinja` + `--chat-template-file` — Jinja2 chat template for correct tokenization
- `--cache-type-k q8_0` / `--cache-type-v q8_0` — quantized KV cache to fit within 11 GB VRAM
- `-fa on` — Flash Attention enabled
- `--alias qwen2.5-coder-14b` — model alias for API identification

### Environment Variables (`config.py`)

| Variable | Default | Purpose |
|----------|---------|---------|
| `LLM_HOST` / `LLM_PORT` | `127.0.0.1` / `8080` | Primary LLM endpoint |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Triage router |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 backend |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 backend |
| `VISION_URL` | `http://agx-orin.home:8082/v1/chat/completions` | Vision model |
| `EXTRA_LLM_NODES` | `""` (JSON array) | Additional nodes |

## 3. Deployment & Wiring

### Ports & Services

| Host | Service | Port | Unit |
|------|---------|------|------|
| `orin-nano` | Triage Router | `8085` | (Python process) |
| `orin-nano` | STT | `8001` | — |
| `orin-nano` | TTS | `8880` | — |
| `maynard-Z170N-Gaming-5` | llama-server | `8080` | `llama-server.service` |
| `agx-orin` | llama-server | `8080` | `llama-server.service` |
| `agx-orin` | Vision (on-demand) | `8082` | systemd socket |
| `agx-orin` | Raphael RAG | `8002` | `raphael-rag.service` |
| `agx-orin` | Qdrant | `6333` | `qdrant.service` |

### Systemd Unit Pattern

Each `llama-server` instance runs as a systemd service with `Restart=always` and `RestartSec=5`. The unit template (from `tune-z170n-coder.yml`):

```ini
[Service]
Type=simple
User={{ service_user }}
ExecStart={{ llama_bin }} -m {{ model_path }} \
  --host {{ bind_host }} --port {{ bind_port }} \
  --n-gpu-layers 99 --ctx-size {{ ctx_size }} \
  --parallel 1 --jinja --cache-type-k q8_0 \
  --cache-type-v q8_0 -fa on
Restart=always
RestartSec=5
```

### Ansible Playbooks

- **`tune-z170n-coder.yml`** — Deploys/updates the Tier-1 llama-server on `maynard-Z170N-Gaming-5`. Includes a handler that triggers `daemon_reload` and service restart on config changes.
- **`z170n

---
*Curated by Raphael from Git + RAG on 2026-12-16 04:50 AM EST.*
