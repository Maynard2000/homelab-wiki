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
| 1 | `@router` or `@3b` mention | `CHAT` |
| 2 | `@14b` or `@tactician` mention | `CODE` |
| 3 | `@32b`, `@35b`, `@strategist`, `@think`, or ≥601 chars | `STRATEGY` |
| 4 | Strategy keywords (architect, refactor, ansible, etc.) | `STRATEGY` |
| 5 | ≤4 words with no known targets | `CHAT` |
| 6 | Tool keywords (hardware, status, deploy, etc.) | `CODE` |
| 7 | Fallback: 3B model classification call | Model decides |
| 8 | Default fallback | `CODE` |

## 2. Configuration & Components

### Model Configuration (`config.py`)

All endpoints and model paths are driven by environment variables with sensible defaults:

| Variable | Default | Purpose |
|----------|---------|---------|
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 triage endpoint |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 coder endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 strategist endpoint |
| `VISION_URL` | `http://agx-orin.home:8082/v1/chat/completions` | Vision model (on-demand) |
| `ORIN_NANO_MODEL` | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 GGUF path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model alias |
| `ORIN_MODEL` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` | Tier-2 GGUF path |

The `get_extra_llm_nodes()` function reads `EXTRA_LLM_NODES` (a JSON array of `{id, url}` objects) to dynamically register additional inference backends beyond the core three.

### Tier-1: Z170N Coder Server

The `maynard-Z170N-Gaming-5` runs an Intel i7-6700K with an NVIDIA GTX 1080 Ti (11 GB VRAM, ~484 GB/s bandwidth). It serves `Qwen2.5-Coder-7B` (detected) or `Qwen2.5-Coder-14B-Instruct` (defined intent) on port `8080`.

Key `llama-server` flags from the Ansible playbook (`tune-z170n-coder.yml`):

- `--n-gpu-layers 99` — offload all layers to GPU
- `--ctx-size {{ ctx_size }}` — configurable context window (24,576 tokens per README)
- `--parallel 1` — single concurrent request
- `--jinja` + `--chat-template-file` — Jinja2 chat template for correct tokenization
- `--cache-type-k q8_0` / `--cache-type-v q8_0` — quantized KV cache to fit VRAM
- `-fa on` — Flash Attention enabled
- `--alias qwen2.5-coder-14b` — model alias for API identification

### Tier-2: AGX Orin Strategist

The `agx-orin` (NVIDIA Jetson AGX Orin, 32 GB unified RAM) runs `Qwen4-35B-A3B-UD-IQ4_XS` on port `8080` with the same `q8_0` KV cache and Flash Attention settings. It also hosts:

- **Qdrant** vector DB on port `6333` (`qdrant.service`)
- **Raphael RAG** on port `8002` (`raphael-rag.service`)
- **Vision model** (`Qwen2.5-VL-7B`) on port `8082` — on-demand via systemd socket activation

### Tier-0: Orin Nano Router

The `orin-nano` runs the 3B triage model on port `8085` and also hosts:

- **STT** (speech-to-text) on port `8001`
- **TTS** (text-to-speech) on port `8880`
- **Mapper** service on port `8003`

## 3. Deployment & Wiring

### Systemd Service (Tier-1 Example)

The Ansible playbook `tune-z170n-coder.yml` deploys a systemd unit with:

- `Type=simple`, `Restart=always`, `RestartSec=5`
- `User={{ service_user }}`
- `After=network.target`
- `WantedBy=multi-user.target`

A handler (`Restart llama-server`) triggers `daemon_reload: true` and `state: restarted` whenever the playbook modifies the unit file or model path.

### Playbooks

| Playbook | Target | Purpose |
|----------|--------|---------|
| `z170n.yml` | `maynard-Z

---
*Curated by Raphael from Git + RAG on 2026-12-15 07:54 PM EST.*
