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

### Classification Heuristics

The router applies rules in priority order:

| Priority | Rule | Result |
|----------|------|--------|
| 1 | `@`-mention match | Direct tier assignment |
| 2 | Length ≥ 601 chars | `STRATEGY` |
| 3 | Strategy keywords (architect, refactor, ansible…) | `STRATEGY` |
| 4 | ≤ 4 words, no known targets | `CHAT` |
| 5 | Tool keywords (status, deploy, git…) | `CODE` |
| 6 | 3B model fallback call | Model decides |
| 7 | Default fallback | `CODE` |

## 2. Configuration & Components

### Service Configuration

Each tier runs `llama-server` as a systemd service with tuned parameters:

| Parameter | Tier-1 (`z170n`) | Tier-2 (`agx-orin`) |
|-----------|-------------------|----------------------|
| Context size | 24,576 | 24,576 |
| KV cache | `q8_0` | `q8_0` |
| GPU layers | 99 (all) | 99 (all) |
| Parallel slots | 1 | 1 |
| Flash Attention | `on` | `on` |
| Chat template | Jinja file | Jinja file |
| Alias | `qwen2.5-coder-14b` | — |

### Environment Variables (`config.py`)

The application resolves backend URLs from environment variables with sensible defaults:

- **`ROUTER_URL`** → `http://orin-nano.home:8085/v1`
- **`Z170N_LLM_URL`** → `http://z170n.home` (Tier-1)
- **`ORIN_LLM_URL`** → `http://agx-orin.home:8080/v1` (Tier-2)
- **`VISION_URL`** → `http://agx-orin.home:8082/v1/chat/completions`
- **`STT_URL`** → `http://orin-nano.home:8001/v1/audio/transcriptions`
- **`TTS_URL`** → `http://orin-nano.home:8880/v1/audio/speech`
- **`RAG_URL`** → `http://agx-orin.home:8002`

Model paths are also configurable:

- **`ORIN_NANO_MODEL`** → `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf`
- **`Z170N_MODEL`** → `qwen2.5-coder-7b`
- **`ORIN_MODEL`** → `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`

An `EXTRA_LLM_NODES` env var accepts a JSON array of additional `{id, url}` nodes for dynamic scaling.

### Infrastructure Profile (`profile_infra.yaml`)

The profile tracks defined vs. detected state for drift monitoring:

| Node | Role | Drift |
|------|------|-------|
| `agx-orin` | tier-2-deep-strategist | present (unreachable) |
| `maynard-Z170N-Gaming-5` | tier-1-fast-tactician | none |
| `orin-nano` | tier-0-router | tracked |

## 3. Deployment & Wiring

### Ports & Endpoints

| Service | Host | Port |
|---------|------|------|
| Tier-0 Router (3B) | `orin-nano` | `8085` |
| Tier-1 Coder | `z170n` | `8080` |
| Tier-2 Strategist | `agx-orin` | `8080` |
| Vision (on-demand) | `agx-orin` | `8082` |
| RAG (Qdrant) | `agx-orin` | `8002` |
| STT | `orin-nano` | `8001` |
| TTS | `orin-nano` | `8880` |

### Systemd Service (Tier-1 Example)

The `llama-server` unit is managed via Ansible playbook (`tune-z170n-coder.yml`):

```ini
[Unit]
After=network.target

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

[Install]
WantedBy=multi-user.target
```

### Ansible Playbooks

- **`z170n.yml`** — Deploys and tunes the Tier-1 coder server on `maynard-Z170N-Gaming-5`.
- **`tune

---
*Curated by Raphael from Git + RAG on 2026-12-18 01:18 AM EST.*
