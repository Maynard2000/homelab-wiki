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
| 1 | `@`-mention match | Direct tier assignment |
| 2 | Length ≥ 601 chars | `STRATEGY` |
| 3 | Strategy keywords (architect, refactor, ansible…) | `STRATEGY` |
| 4 | ≤ 4 words, no known targets | `CHAT` |
| 5 | Tool keywords (status, deploy, git…) | `CODE` |
| 6 | 3B model fallback call | Model decides |
| 7 | Default fallback | `CODE` |

## 2. Configuration & Components

### Service Configuration (`config.py`)

All endpoint URLs and model paths are centralized in `config.py` with `.env` overrides:

| Variable | Default | Purpose |
|----------|---------|---------|
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Triage router |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 deep |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 fast |
| `VISION_URL` | `http://agx-orin.home:8082/v1/chat/completions` | Vision model |
| `STT_URL` | `http://orin-nano.home:8001/v1/audio/transcriptions` | Speech-to-text |
| `TTS_URL` | `http://orin-nano.home:8880/v1/audio/speech` | Text-to-speech |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval |

Model identifiers are also configurable:

- **Tier-0:** `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf`
- **Tier-1:** `qwen2.5-coder-7b` (alias)
- **Tier-2:** `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`

An `EXTRA_LLM_NODES` env var accepts a JSON array of additional `{id, url}` nodes for dynamic scaling.

### Infrastructure Profile (`profile_infra.yaml`)

The profile tracks each node's defined roles, services, and drift status:

| Node | Role | Key Services |
|------|------|--------------|
| `agx-orin` | tier-2-deep-strategist | llama-server `:8080`, raphael-rag `:8002`, qdrant `:6333` |
| `maynard-Z170N-Gaming-5` | tier-1-fast-tactician | llama-server `:8080` |
| `orin-nano` | tier-0 router/gateway | Router `:8085`, STT `:8001`, TTS `:8880` |

Drift detection compares `defined` (operator intent) against `detected` (machine reality). Currently `agx-orin` shows drift (`unreachable` vs. `active`); `maynard-Z170N-Gaming-5` shows no drift.

## 3. Deployment & Wiring

### systemd Service (Tier-1 Example)

The Z170N node runs `llama-server` via a systemd unit deployed by the `tune-z170n-coder.yml` Ansible playbook:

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

Key flags explained:

- `--n-gpu-layers 99`: Offload all layers to GPU (VRAM permitting).
- `--ctx-size`: Context window (24,576 tokens per homelab-iac README).
- `--cache-type-k/v q8_0`: 8-bit quantized KV cache to reduce VRAM pressure.
- `-fa on`: Flash Attention enabled for faster inference.
- `--parallel 1`: Single concurrent request (avoids VRAM contention).
- `--jinja`: Use Jinja2 chat template for proper message formatting.

### Ansible Playbooks

| Playbook | Target | Purpose |
|----------|--------|---------|
| `tune-z170n-coder.yml` | Z170N | Deploy/update llama-server unit |
| `z170n.yml` | Z170N | General provisioning |

Playbooks use a `notify: Restart llama-server` handler with `daemon_reload: true` to ensure systemd picks up unit file changes before restarting.

### Port Map

| Host | Port | Service |
|------|------|---------|
| `orin-nano` | `8085` | T

---
*Curated by Raphael from Git + RAG on 2026-12-18 09:28 AM EST.*
