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

| Trigger Type | Examples | Result |
|---|---|---|
| `@`-mention | `@router`, `@3b` | `CHAT` |
| `@`-mention | `@14b`, `@tactician` | `CODE` |
| `@`-mention | `@32b`, `@35b`, `@strategist`, `@think` | `STRATEGY` |
| Keyword | architect, refactor, ansible, playbook | `STRATEGY` |
| Keyword | hardware, status, deploy, git, gpu | `CODE` |
| Length | ≤4 words, no known targets | `CHAT` |
| Length | ≥601 characters | `STRATEGY` |

If all heuristics are inconclusive, the 3B model is called with a strict system prompt instructing it to reply with exactly one word: `CHAT`, `CODE`, or `STRATEGY`. If the model call times out or fails, the fallback defaults to `CODE` (unless strategy keywords are detected, in which case `STRATEGY`).

---

## 2. Configuration & Components

### Environment Variables (`config.py`)

All endpoints are configurable via environment variables with sensible defaults:

| Variable | Default | Purpose |
|---|---|---|
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 triage endpoint |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 coder endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 strategist endpoint |
| `VISION_URL` | `http://agx-orin.home:8082/v1/chat/completions` | Vision model (on-demand) |
| `STT_URL` | `http://orin-nano.home:8001/v1/audio/transcriptions` | Speech-to-text |
| `TTS_URL` | `http://orin-nano.home:8880/v1/audio/speech` | Text-to-speech |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval service |

Additional model paths are set via `ORIN_NANO_MODEL`, `Z170N_MODEL`, and `ORIN_MODEL`. The `EXTRA_LLM_NODES` variable accepts a JSON array of `{id, url}` objects for dynamic node discovery.

### Tier-1: Z170N Coder Server

The `maynard-Z170N-Gaming-5` runs an Intel i7-6700K with an NVIDIA GTX 1080 Ti (11 GB VRAM, ~484 GB/s bandwidth). It serves `Qwen2.5-Coder-7B` (detected running) with the alias `qwen2.5-coder-14b` in the systemd unit. The Ansible playbook (`tune-z170n-coder.yml`) configures:

- **GPU offload:** `--n-gpu-layers 99` (all layers to GPU)
- **Context:** `--ctx-size {{ ctx_size }}` (configurable, 24,576 tokens per README)
- **KV cache:** `--cache-type-k q8_0 --cache-type-v q8_0` (quantized cache for memory efficiency)
- **Flash Attention:** `-fa on`
- **Parallelism:** `--parallel 1` (single request at a time)
- **Jinja templating:** `--jinja --chat-template-file {{ template_path }}`
- **Restart policy:** `Restart=always`, `RestartSec=5`

### Tier-2: AGX Orin Strategist

The `agx-orin` (NVIDIA Jetson AGX Orin, 32 GB unified RAM) runs `Qwen4-35B-A3B-UD-IQ4_XS` on port `8080` with the same context and KV cache settings. It also hosts:

- **Qdrant** vector DB on port `6333`
- **Raphael RAG** service on port `8002`
- **Vision model** (`Qwen2.5-VL-7B`) on port `8082` via systemd socket activation (on-demand)

### Tier-0: Orin Nano Router

The `orin-nano` hosts the triage router on port `8085`, plus STT (port `8001`), TTS (port `8880`), and a mapper service (port `8003`). It runs `Qwen2.5-3B-Instruct-Q4_K_M.gguf` for lightweight classification and conversational responses.

---

## 3. Deployment & Wiring

### Systemd Service Template

All `llama-server` instances use a uniform systemd unit pattern:

```ini
[Unit]
Description=llama-server inference
After=network.target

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

[Install]
WantedBy=multi

---
*Curated by Raphael from Git + RAG on 2026-12-19 08:23 AM EST.*
