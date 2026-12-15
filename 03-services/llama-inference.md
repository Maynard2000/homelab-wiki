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
| 4 | Strategy keywords (architect, refactor, playbook…) | `STRATEGY` |
| 5 | ≤4 words with no known targets | `CHAT` |
| 6 | Tool keywords (status, deploy, git, gpu…) | `CODE` |
| 7 | Fallback: 3B model classification call | Model decides |
| 8 | Default fallback | `CODE` |

## 2. Configuration & Components

### Model Paths & Environment Variables

All model identifiers and host addresses are managed through `config.py` with `.env` overrides:

| Variable | Default Value |
|----------|---------------|
| `ORIN_NANO_MODEL` | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` |
| `Z170N_MODEL` | `qwen2.5-coder-7b` |
| `ORIN_MODEL` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` |
| `Z170N_LLM_URL` | `http://z170n.home` |

Additional service endpoints on `orin-nano` include STT (`:8001`), TTS (`:8880`), and a mapper service (`:8003`). On `agx-orin`, the RAG service runs on `:8002` and a vision model (Qwen2.5-VL-7B) is available on-demand at `:8082`.

### Hardware Profiles

| Host | CPU / SoC | GPU / Accelerator |
|------|-----------|-------------------|
| `orin-nano` | ARM (Jetson Nano class) | Integrated |
| `maynard-Z170N-Gaming-5` | Intel i7-6700K @ 4.00 GHz | NVIDIA GTX 1080 Ti (11 GB) |
| `agx-orin` | NVIDIA Jetson AGX Orin | Orin nvgpu (32 GB unified) |

The `profile_infra.yaml` file tracks defined vs. detected state for each node, including loaded models and drift status. Currently `agx-orin` shows drift (defined: active, detected: unreachable).

### llama-server Flags (Tier-1 Example)

From the Ansible playbook (`tune-z170n-coder.yml`), the systemd service for the 1080 Ti node uses:

```
--n-gpu-layers 99 --ctx-size {{ ctx_size }}
--parallel 1 --jinja
--cache-type-k q8_0 --cache-type-v q8_0
-fa on --alias qwen2.5-coder-14b
```

Key flags: `--n-gpu-layers 99` offloads all layers to GPU, `q8_0` KV cache quantization reduces VRAM usage, `-fa on` enables Flash Attention, and `--jinja` applies the chat template.

## 3. Deployment & Wiring

### Ports & Endpoints

| Service | Host | Port |
|---------|------|------|
| Tier-0 (Router/Triage) | `orin-nano` | `8085` |
| Tier-1 (Fast Tactician) | `maynard-Z170N-Gaming-5` | `8080` |
| Tier-2 (Deep Strategist) | `agx-orin` | `8080` |
| Vision (on-demand) | `agx-orin` | `8082` |
| RAG | `agx-orin` | `8002` |
| STT | `orin-nano` | `8001` |
| TTS | `orin-nano` | `8880` |

### Systemd & Ansible

Each `llama-server` instance runs as a systemd service (`llama-server.service`) with `Restart=always` and `RestartSec=5`. Deployment is managed via Ansible playbooks:

- **`z170n.yml`** — configures the Tier-1 server on `maynard-Z170N-Gaming-5`.
- **`tune-z170n-coder.yml`** — manages the 1080 Ti Coder Server with full systemd unit templating, including model path, context size, and KV cache settings. A handler (`Restart llama-server`) triggers `daemon_reload` and service restart on config changes.

The `profile_infra.yaml` confirms both `orin-nano` and `maynard-Z170N-Gaming-5` are registered with active drift status. The `agx-orin` node is currently unregistered in the inventory but

---
*Curated by Raphael from Git + RAG on 2026-12-15 12:04 AM EST.*
