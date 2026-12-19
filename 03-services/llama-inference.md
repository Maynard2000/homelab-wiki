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
| 1 | `@`-mention match | Direct tier |
| 2 | Strategy keywords (architect, refactor, ansible…) | `STRATEGY` |
| 3 | ≤4 words, no known targets | `CHAT` |
| 4 | Tool keywords (status, deploy, git…) | `CODE` |
| 5 | 3B model fallback call | Model decides |
| 6 | Default fallback | `CODE` |

---

## 2. Configuration & Components

### Environment Variables (`config.py`)

All endpoints are configurable via environment variables with sensible defaults:

| Variable | Default | Purpose |
|----------|---------|---------|
| `LLM_HOST` / `LLM_PORT` | `127.0.0.1` / `8080` | Primary LLM endpoint |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Triage router |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 backend |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 backend |
| `VISION_URL` | `http://agx-orin.home:8082/v1/chat/completions` | Vision model |
| `STT_URL` | `http://orin-nano.home:8001/v1/audio/transcriptions` | Speech-to-text |
| `TTS_URL` | `http://orin-nano.home:8880/v1/audio/speech` | Text-to-speech |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval |

Model paths are also configurable: `ORIN_NANO_MODEL` points to the GGUF file on `orin-nano`, `Z170N_MODEL` to the coder model on the Z170N, and `ORIN_MODEL` to the 35B MoE model on `agx-orin`.

### Tier-1: Z170N Coder Server

The `maynard-Z170N-Gaming-5` runs an Intel i7-6700K with an NVIDIA GTX 1080 Ti (11 GB VRAM). It serves `Qwen2.5-Coder-7B` (detected) or `Qwen2.5-Coder-14B-Instruct` (defined intent) on port `8080`. The Ansible playbook (`tune-z170n-coder.yml`) configures:

- **GPU offload:** `--n-gpu-layers 99` (all layers to GPU)
- **Context:** `--ctx-size 24576` tokens
- **KV cache:** `--cache-type-k q8_0 --cache-type-v q8_0` (quantized cache to fit VRAM)
- **Flash Attention:** `-fa on`
- **Parallelism:** `--parallel 1` (single request at a time)
- **Jinja templating:** `--jinja --chat-template-file {{ template_path }}`
- **Alias:** `--alias qwen2.5-coder-14b`

### Tier-2: AGX Orin Strategist

The `agx-orin` (NVIDIA Jetson AGX Orin, 32 GB unified RAM) runs `Qwen4-35B-A3B-UD-IQ4_XS` on port `8080` with the same context and cache settings. It also hosts:

- **Qdrant** vector DB on port `6333`
- **Raphael RAG** service on port `8002`
- **Vision model** (`Qwen2.5-VL-7B`) on port `8082` (on-demand, systemd socket-activated)

### Tier-0: Orin Nano Router

The `orin-nano` runs the 3B triage model on port `8085` and also hosts STT (`:8001`), TTS (`:8880`), and a mapper service (`:8003`).

---

## 3. Deployment & Wiring

### Systemd Service Template

Each `llama-server` instance runs as a systemd service (`Type=simple`, `Restart=always`, `RestartSec=5`). The unit file is templated via Ansible with variables for `llama_bin`, `model_path`, `bind_host`, `bind_port`, `ctx_size`, `template_path`, and `service_name`.

### Ansible Playbooks

| Playbook | Target | Purpose |
|----------|--------|---------|
| `z170n.yml` | `maynard-Z170N-Gaming-5` | Deploy/tune Tier-1 coder |
| `tune-z170n-coder.yml` | `maynard-Z170N-Gaming-5` | Update model params |

Both playbooks use a `Restart llama-server` handler that triggers `daemon_reload` and service restart on config changes.

### Port Map

| Host | Port | Service |
|------|------|---------|
| `orin-nano` | `8085` | Triage router (3B) |
| `orin-nano` | `8001` | STT |
| `orin-nano`

---
*Curated by Raphael from Git + RAG on 2026-12-19 03:14 PM EST.*
