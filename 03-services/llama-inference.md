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
| 3 | `@32b`, `@35b`, `@strategist`, `@think`, or len ≥ 601 | `STRATEGY` |
| 4 | Strategy keywords (architect, refactor, ansible…) | `STRATEGY` |
| 5 | ≤ 4 words with no known targets | `CHAT` |
| 6 | Tool keywords (status, deploy, git, gpu…) | `CODE` |
| 7 | Fallback: 3B model classification call | Model decides |
| 8 | Default fallback | `CODE` |

---

## 2. Configuration & Components

### Model Configuration (`config.py`)

All endpoints and model paths are driven by environment variables with sensible defaults:

| Variable | Default | Purpose |
|----------|---------|---------|
| `LLM_HOST` / `LLM_PORT` | `127.0.0.1` / `8080` | Primary LLM endpoint |
| `ORIN_NANO_MODEL` | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 model path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model alias |
| `ORIN_MODEL` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-…gguf` | Tier-2 model path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Triage router endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 LLM endpoint |
| `VISION_URL` | `http://agx-orin.home:8082/v1/chat/completions` | Vision model endpoint |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 LLM endpoint |

Additional service URLs include `STT_URL` (speech-to-text, port `8001`), `TTS_URL` (text-to-speech, port `8880`), `RAG_URL` (port `8002`), and `MAPPER_URL` (port `8003`), all hosted on `orin-nano` or `agx-orin`.

The `get_extra_llm_nodes()` function parses a JSON-encoded `EXTRA_LLM_NODES` environment variable, allowing dynamic registration of additional inference endpoints at runtime.

### Tier-1 Systemd Service (Z170N)

The `tune-z170n-coder.yml` Ansible playbook manages the `llama-server` systemd unit on the Z170N box. Key flags:

| Flag | Value | Purpose |
|------|-------|---------|
| `--n-gpu-layers` | `99` | Offload all layers to GPU |
| `--ctx-size` | `{{ ctx_size }}` (24,576) | Context window size |
| `--parallel` | `1` | Single concurrent request |
| `--jinja` | enabled | Use Jinja chat template |
| `--cache-type-k` / `--cache-type-v` | `q8_0` | Quantized KV cache |
| `-fa` | `on` | Flash Attention enabled |
| `--alias` | `qwen2.5-coder-14b` | Model alias for API |

The service runs as `{{ service_user }}`, restarts on failure (`RestartSec=5`), and is triggered via a handler that performs `daemon_reload` + `state: restarted`.

### Tier-2 (AGX Orin)

Per `profile_infra.yaml`, `agx-orin` runs `llama-server` on port `8080` with the Qwen4-35B-A3B model (multi-part GGUF). It also hosts `qdrant` (port `6333`) and `raphael-rag` (port `8002`). A vision model (`Qwen2.5-VL-7B`) is available on-demand via systemd socket activation on port `8082`.

---

## 3. Deployment & Wiring

### Port Map

| Host | Port | Service |
|------|------|---------|
| `orin-nano` | `8085` | Triage router |
| `orin-nano` | `8001` | STT (speech-to-text) |
| `orin-nano` | `8880` | TTS (text-to-speech) |
| `orin-nano` | `8003` | Mapper |
| `maynard-Z170N-Gaming-5` | `8080` | Tier-1 llama-server |
| `agx-orin` | `8080` | Tier-2 llama-server |
| `agx-orin` | `8082` | Vision model (on-demand) |
| `agx-orin` | `8002` | Raphael RAG |
| `agx-orin` | `6

---
*Curated by Raphael from Git + RAG on 2026-12-14 12:12 PM EST.*
