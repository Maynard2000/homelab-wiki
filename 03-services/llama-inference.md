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

| Signal | Result |
|--------|--------|
| `@router`, `@3b` | CHAT |
| `@14b`, `@tactician` | CODE |
| `@32b`, `@35b`, `@strategist`, `@think`, ≥601 chars | STRATEGY |
| Strategy keywords (architect, refactor, ansible…) | STRATEGY |
| Tool keywords (status, deploy, git, gpu…) | CODE |
| ≤4 words, no known targets | CHAT |
| Fallback (3B model call) | Model decides |

If the 3B model call times out or fails, the router falls back to keyword matching and defaults to `CODE`.

## 2. Configuration & Components

### Model Paths & Environment Variables

Configuration lives in `config.py`, which reads from a `.env` file. Key variables:

| Variable | Default | Purpose |
|----------|---------|---------|
| `ORIN_NANO_MODEL` | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 model path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model alias |
| `ORIN_MODEL` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` | Tier-2 model path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Triage endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 endpoint |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 endpoint |

Additional service URLs include `VISION_URL` (`agx-orin:8082`), `STT_URL` (`orin-nano:8001`), `TTS_URL` (`orin-nano:8880`), and `RAG_URL` (`agx-orin:8002`).

### Hardware Profiles

From `profile_infra.yaml`:

- **`orin-nano`** — ARM SoC (Jetson Nano class), hosts the triage router and lightweight 3B model. Also runs STT, TTS, and mapper services.
- **`maynard-Z170N-Gaming-5`** — Intel i7-6700K + NVIDIA GTX 1080 Ti (11 GB VRAM). Runs `qwen2.5-coder-7b` on port `8080`. Detected state: active, no drift.
- **`agx-orin`** — NVIDIA Jetson AGX Orin (32 GB unified RAM). Runs `Qwen4-35B-A3B-UD-IQ4_XS` on port `8080`. Also hosts Qdrant (`:6333`) and Raphael-RAG (`:8002`).

### llama-server Flags (Tier-1 Example)

The Ansible playbook (`tune-z170n-coder.yml`) configures the systemd unit with:

- `--n-gpu-layers 99` (offload all layers to GPU)
- `--ctx-size {{ ctx_size }}` (configurable context window)
- `--parallel 1` (single concurrent request)
- `--jinja` + `--chat-template-file` (Jinja2 chat template)
- `--cache-type-k q8_0 --cache-type-v q8_0` (quantized KV cache)
- `-fa on` (Flash Attention enabled)
- `--alias qwen2.5-coder-14b`

## 3. Deployment & Wiring

### Ports & Endpoints

| Service | Host | Port |
|---------|------|------|
| Triage Router | `orin-nano` | `8085` |
| Tier-1 llama-server | `maynard-Z170N-Gaming-5` | `8080` |
| Tier-2 llama-server | `agx-orin` | `8080` |
| Vision (on-demand) | `agx-orin` | `8082` |
| Raphael-RAG | `agx-orin` | `8002` |
| Qdrant | `agx-orin` | `6333` |
| STT | `orin-nano` | `8001` |
| TTS | `orin-nano` | `8880` |

### Systemd & Ansible

Each `llama-server` instance runs as a systemd service (`llama-server.service`) managed by Ansible playbooks:

- **`z170n.yml`** — Deploys Tier-1 on `maynard-Z170N-Gaming-5`.
- **`tune-z170n-coder.yml`** — Updates the systemd unit with optimized flags (GPU layers, KV cache quantization, Flash Attention).

The unit file uses `Restart=always` with `RestartSec=5`, runs under a configurable `service_user`, and triggers a handler (`Restart llama-server`) on config changes with `daemon_reload: true`.

### Service Dependencies

All services declare `After=network.target` and install via `WantedBy=multi-user.target`, ensuring

---
*Curated by Raphael from Git + RAG on 2026-12-20 08:11 AM EST.*
