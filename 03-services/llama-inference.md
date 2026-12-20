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

| Rule | Result |
|------|--------|
| `@router`, `@3b` mention | `CHAT` |
| `@14b`, `@tactician` mention | `CODE` |
| `@32b`, `@35b`, `@strategist`, `@think`, or ≥601 chars | `STRATEGY` |
| Strategy keywords (architect, refactor, playbook…) | `STRATEGY` |
| ≤4 words, no known targets | `CHAT` |
| Tool keywords (status, deploy, git, gpu…) | `CODE` |
| Fallback: 3B model single-word classification | varies |
| Default if all else fails | `CODE` |

## 2. Configuration & Components

### Environment Variables (`config.py`)

All endpoints and model paths are driven by environment variables with sensible defaults:

| Variable | Default | Purpose |
|----------|---------|---------|
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Triage endpoint |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 backend |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 backend |
| `VISION_URL` | `http://agx-orin.home:8082/v1/chat/completions` | Vision model |
| `STT_URL` | `http://orin-nano.home:8001/v1/audio/transcriptions` | Speech-to-text |
| `TTS_URL` | `http://orin-nano.home:8880/v1/audio/speech` | Text-to-speech |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval |

Model identifiers are set via `ORIN_NANO_MODEL`, `Z170N_MODEL`, and `ORIN_MODEL`. The `EXTRA_LLM_NODES` variable accepts a JSON array of additional `{id, url}` nodes for dynamic scaling.

### Tier-1: Z170N Coder Server

The `maynard-Z170N-Gaming-5` runs an Intel i7-6700K with an NVIDIA GTX 1080 Ti (11 GB VRAM, ~484 GB/s bandwidth). It serves `Qwen2.5-Coder-7B` (detected running) with the alias `qwen2.5-coder-14b` in the systemd unit. The Ansible playbook (`tune-z170n-coder.yml`) configures:

- **GPU offload:** `--n-gpu-layers 99` (all layers to GPU)
- **Context:** `--ctx-size {{ ctx_size }}` (templated, typically 24,576)
- **KV cache:** `--cache-type-k q8_0 --cache-type-v q8_0` (quantized cache)
- **Flash Attention:** `-fa on`
- **Jinja templating:** `--jinja --chat-template-file {{ template_path }}`
- **Parallelism:** `--parallel 1` (single request at a time)

### Tier-2: AGX Orin Strategist

The `agx-orin` (NVIDIA Jetson AGX Orin, 32 GB unified RAM) serves `Qwen4-35B-A3B-UD-IQ4_XS` on port `8080` with identical flags: `q8_0` KV cache, Flash Attention, `--parallel 1`. It also hosts:

- **Qdrant** vector DB on port `6333`
- **Raphael-RAG** service on port `8002`
- **Vision model** (on-demand, port `8082`)

## 3. Deployment & Wiring

### Systemd Service Unit

Each tier runs as a systemd service (`llama-server.service`) with `Restart=always` and `RestartSec=5`. The Ansible playbooks deploy the unit file and notify a handler to reload and restart:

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

| Playbook | Target | Role |
|----------|--------|------|
| `z170n.yml` | `maynard-Z170N-Gaming-5` | Deploy Tier-1 llama-server |
| `tune-z170n-coder.yml` | `maynard-Z170N-Gaming-5` | Tune & restart coder service |

Both playbooks use `daemon_reload: true` and `state: restarted` in their handlers to ensure clean model reloads after configuration changes.

### Port Map

| Host | Port | Service |
|------|------|---------|
| `orin-nano` | `8085` | Triage router |
| `orin-nano` | `8001` | STT (speech-to-text) |
| `orin-nano` | `888

---
*Curated by Raphael from Git + RAG on 2026-12-19 07:39 PM EST.*
