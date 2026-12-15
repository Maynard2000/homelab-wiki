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
| 6 | Tool keywords (hardware, status, git, deploy, etc.) | `CODE` |
| 7 | Fallback: 3B model classification call | Model decides |
| 8 | Default fallback | `CODE` |

## 2. Configuration & Components

### Model Paths & Environment Variables

All endpoints are configured via `config.py` with `.env` overrides:

| Variable | Default | Purpose |
|----------|---------|---------|
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 triage endpoint |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 fast inference |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 deep reasoning |
| `VISION_URL` | `http://agx-orin.home:8082/v1/chat/completions` | Vision model (on-demand) |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model identifier |
| `ORIN_MODEL` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` | Tier-2 GGUF path |

Additional services on `orin-nano` include STT (`:8001`), TTS (`:8880`), and a mapper service (`:8003`). The `agx-orin` node also runs Qdrant (`:6333`) and `raphael-rag` (`:8002`).

### Hardware Profiles

| Host | CPU / SoC | GPU / Accelerator | RAM |
|------|-----------|-------------------|-----|
| `orin-nano` | ARM SoC | Integrated | Unified |
| `maynard-Z170N-Gaming-5` | Intel i7-6700K @ 4.00GHz | NVIDIA GTX 1080 Ti (11 GB) | DDR4 |
| `agx-orin` | NVIDIA Jetson AGX Orin (aarch64) | Orin nvgpu | 32 GB Unified |

The `profile_infra.yaml` tracks defined vs. detected state for each node, flagging drift (e.g., `agx-orin` currently shows `drift: present` with status `unreachable`).

## 3. Deployment & Wiring

### systemd Service (Tier-1 Example)

The Z170N coder server is managed via an Ansible playbook (`tune-z170n-coder.yml`) that templates a systemd unit:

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

Key flags: `--n-gpu-layers 99` offloads all layers to GPU, `--cache-type-k/v q8_0` uses 8-bit quantized KV cache to conserve VRAM, `-fa on` enables Flash Attention, and `--parallel 1` limits concurrent sequences.

### Port Map

| Service | Host | Port |
|---------|------|------|
| llama-server (Tier-0) | `orin-nano` | `8085` |
| llama-server (Tier-1) | `maynard-Z170N-Gaming-5` | `8080` |
| llama-server (Tier-2) | `agx-orin` | `8080` |
| Vision (on-demand) | `agx-orin` | `8082` |
| STT | `orin-nano` | `8001` |
| TTS | `orin-nano` | `8880` |
| RAG | `agx-orin` | `8002` |
| Qdrant | `agx-orin` | `6333` |

### Playbooks & Automation

- **`z170n.yml`** — Deploys and tunes the Tier-1 llama-server on the Z170N node.
- **`tune-z170n-coder.yml`

---
*Curated by Raphael from Git + RAG on 2026-12-14 11:07 PM EST.*
