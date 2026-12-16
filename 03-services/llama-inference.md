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

| Signal | Result |
|--------|--------|
| `@router`, `@3b` in prompt | `CHAT` |
| `@14b`, `@tactician` in prompt | `CODE` |
| `@32b`, `@35b`, `@strategist`, `@think`, or ≥601 chars | `STRATEGY` |
| Strategy keywords (architect, refactor, playbook…) | `STRATEGY` |
| ≤4 words, no known targets | `CHAT` |
| Tool keywords (status, deploy, git, gpu…) | `CODE` |
| Fallback: 3B model classification call | Whichever word returned |

If the 3B model call times out or fails, the router falls back to a final keyword check and defaults to `CODE`.

## 2. Configuration & Components

### Model Paths & Environment Variables

All model identifiers and host addresses are centralized in `config.py` and can be overridden via a `.env` file:

| Variable | Default | Purpose |
|----------|---------|---------|
| `ORIN_NANO_MODEL` | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 triage model |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 coder model |
| `ORIN_MODEL` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` | Tier-2 strategist model |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Triage endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 endpoint |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 endpoint |

Additional service URLs are also defined: `VISION_URL` (port `8082` on `agx-orin`), `STT_URL` (port `8001` on `orin-nano`), `TTS_URL` (port `8880` on `orin-nano`), `RAG_URL` (port `8002` on `agx-orin`), and `MAPPER_URL` (port `8003` on `orin-nano`).

### Hardware Profiles

| Host | CPU / SoC | GPU / Accelerator | RAM |
|------|-----------|-------------------|-----|
| `orin-nano` | ARM SoC (Jetson) | Integrated | — |
| `maynard-Z170N-Gaming-5` | Intel i7-6700K @ 4.00 GHz | NVIDIA GTX 1080 Ti (11 GB VRAM) | — |
| `agx-orin` | NVIDIA Jetson AGX Orin (aarch64) | Orin nvgpu | 32 GB unified |

The `profile_infra.yaml` file tracks each node's defined roles, services, and drift status. For example, `agx-orin` is defined with roles `tier-2-deep-strategist` and `edge-ai-worker`, running `llama-server` on port `8080`, `qdrant` on `6333`, and `raphael-rag` on `8002`.

### llama-server Flags (Tier-1 Example)

From the Ansible playbook (`tune-z170n-coder.yml`), the systemd unit for the Z170N coder server uses these key flags:

- `--n-gpu-layers 99` — offload all layers to GPU
- `--ctx-size {{ ctx_size }}` — context window (24,576 tokens per homelab-iac README)
- `--parallel 1` — single concurrent request
- `--jinja` + `--chat-template-file` — Jinja2 chat template
- `--cache-type-k q8_0 --cache-type-v q8_0` — quantized KV cache
- `-fa on` — Flash Attention enabled
- `--alias qwen2.5-coder-14b` — model alias for API responses

## 3. Deployment & Wiring

### Ports & Endpoints

| Service | Host | Port |
|---------|------|------|
| Tier-0 Triage (3B) | `orin-nano` | `8085` |
| Tier-1 Coder (7B) | `maynard-Z170N-Gaming-5` | `8080` |
| Tier-2 Strategist (35B) | `agx-orin` | `8080` |
| Vision (VL-7B) | `agx-orin` | `8082` |
| RAG | `agx-orin` | `8002` |
| STT | `orin-nano` | `8001` |
| TTS | `orin-nano` | `8880` |

### Systemd & Ansible

Each `llama-server` instance runs as a systemd service (`llama-server.service`) with `Restart=always` and `RestartSec=5`. Deployment is managed via Ansible playbooks:

- **`z17

---
*Curated by Raphael from Git + RAG on 2026-12-15 08:38 PM EST.*
