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
| 4 | Strategy keywords (architect, refactor, ansible…) | `STRATEGY` |
| 5 | ≤4 words with no known target | `CHAT` |
| 6 | Tool keywords (status, deploy, git…) | `CODE` |
| 7 | Fallback: 3B model classification call | Model decides |

## 2. Configuration & Components

### Model Paths & Environment Variables

All model identifiers and host URLs are managed through `config.py`, which reads from a `.env` file:

| Variable | Default Value |
|----------|---------------|
| `ORIN_NANO_MODEL` | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` |
| `Z170N_MODEL` | `qwen2.5-coder-7b` |
| `ORIN_MODEL` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` |
| `Z170N_LLM_URL` | `http://z170n.home` |

Additional services on `orin-nano` include STT (port `8001`), TTS (port `8880`), and a mapper service (port `8003`). On `agx-orin`, the RAG service runs on port `8002` and Qdrant vector DB on port `6333`.

### llama-server Flags (Tier-1 Example)

The Ansible playbook (`tune-z170n-coder.yml`) defines the systemd service with these key flags:

| Flag | Value | Purpose |
|------|-------|---------|
| `--n-gpu-layers` | `99` | Offload all layers to GPU |
| `--ctx-size` | `24576` | Context window size |
| `--parallel` | `1` | Single concurrent request |
| `--jinja` | — | Enable Jinja chat template |
| `--cache-type-k` | `q8_0` | 8-bit quantized KV cache |
| `--cache-type-v` | `q8_0` | 8-bit quantized KV cache |
| `-fa on` | — | Flash Attention enabled |
| `--alias` | `qwen2.5-coder-14b` | Model alias for API |

The `--cache-type-k q8_0` and `--cache-type-v q8_0` flags quantize the key/value cache tensors to 8-bit, reducing VRAM consumption at minimal quality cost—critical on the 1080 Ti's 11 GB VRAM.

### Hardware Profile

| Host | CPU / SoC | GPU / Accelerator |
|------|-----------|-------------------|
| `orin-nano` | ARM (Jetson) | Integrated (nvgpu) |
| `maynard-Z170N-Gaming-5` | Intel i7-6700K @ 4.00 GHz | GTX 1080 Ti (11 GB) |
| `agx-orin` | NVIDIA Jetson AGX Orin | Orin (nvgpu), 32 GB unified |

## 3. Deployment & Wiring

### Ports & Endpoints

| Service | Host | Port |
|---------|------|------|
| llama-server (Tier-0) | `orin-nano` | `8085` |
| llama-server (Tier-1) | `maynard-Z170N-Gaming-5` | `8080` |
| llama-server (Tier-2) | `agx-orin` | `8080` |
| Vision (on-demand) | `agx-orin` | `8082` |
| RAG | `agx-orin` | `8002` |
| STT | `orin-nano` | `8001` |
| TTS | `orin-nano` | `8880` |

### Systemd Service

Each `llama-server` instance runs as a systemd unit (`llama-server.service`) with `Restart=always` and `RestartSec=5`. The service is configured `Type=simple`, runs under a dedicated `service_user`, and is enabled at `multi-user.target`.

### Ansible Playbooks

- **`tune-z170n-coder.yml`** — Deploys and tunes the Tier-1 coder model on `maynard-Z170N-Gaming-5`. Templates the systemd unit file with Jinja2 variables (`{{ model_path }}`, `{{ ctx_size }}`, `{{ bind_port }}`, etc.) and triggers a handler to restart the service with `daemon_reload: true`.

---
*Curated by Raphael from Git + RAG on 2026-12-15 01:00 AM EST.*
