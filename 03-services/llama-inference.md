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
| 1 | `@router` / `@3b` mention | `CHAT` |
| 2 | `@14b` / `@tactician` mention | `CODE` |
| 3 | `@32b` / `@35b` / `@strategist` / `@think` / ≥601 chars | `STRATEGY` |
| 4 | Strategy keywords (architect, refactor, playbook…) | `STRATEGY` |
| 5 | ≤4 words, no known targets | `CHAT` |
| 6 | Tool keywords (status, deploy, git…) | `CODE` |
| 7 | Fallback: 3B model classification call | Model decides |
| 8 | Default fallback | `CODE` |

## 2. Configuration & Components

### Environment Variables (`config.py`)

All endpoints are configurable via environment variables with sensible defaults:

| Variable | Default | Purpose |
|----------|---------|---------|
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 triage endpoint |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 coder endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 strategist endpoint |
| `VISION_URL` | `http://agx-orin.home:8082/v1/chat/completions` | Vision model (on-demand) |
| `ORIN_NANO_MODEL` | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 model path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model alias |
| `ORIN_MODEL` | `…/Qwen4-35B-A3B-UD-IQ4_XS-…gguf` | Tier-2 model path |

Additional services on `orin-nano` include STT (`:8001`), TTS (`:8880`), and a mapper service (`:8003`). The `agx-orin` node also runs Qdrant (`:6333`) and Raphael-RAG (`:8002`).

### llama-server Flags (Tier-1 Example)

From the Ansible playbook (`tune-z170n-coder.yml`), the systemd unit for the Z170N coder server uses these key flags:

```
--n-gpu-layers 99        # offload all layers to GPU
--ctx-size {{ ctx_size }}  # context window (24,576 tokens)
--parallel 1             # single concurrent request
--jinja                  # enable Jinja chat template
--chat-template-file     # custom template path
--cache-type-k q8_0      # 8-bit quantized KV cache (K)
--cache-type-v q8_0      # 8-bit quantized KV cache (V)
-fa on                   # Flash Attention enabled
--alias qwen2.5-coder-14b
```

The `q8_0` KV cache quantization reduces VRAM pressure, critical on the GTX 1080 Ti's 11 GB VRAM. Flash Attention (`-fa on`) further accelerates inference by optimizing attention computation.

### Hardware Profiles (`profile_infra.yaml`)

| Node | Hardware | Role |
|------|----------|------|
| `agx-orin` | Jetson AGX Orin, 32 GB unified RAM | Tier-2 Deep Strategist |
| `maynard-Z170N-Gaming-5` | i7-6700K, GTX 1080 Ti (11 GB) | Tier-1 Fast Tactician |
| `orin-nano` | Jetson Nano, aarch64 | Tier-0 Router / Triage |

The `agx-orin` node currently shows drift: status is `defined: active` but `detected: unreachable`, meaning the node may be offline or misconfigured. The Z170N shows no drift—defined and detected states match.

## 3. Deployment & Wiring

### Ports & Endpoints

| Service | Host | Port | Protocol |
|---------|------|------|----------|
| Tier-0 llama-server | `orin-nano` | `8085` | HTTP (OpenAI-compat) |
| Tier-1 llama-server | `maynard-Z170N-Gaming-5` | `8080` | HTTP (OpenAI-compat) |
| Tier-2 llama-server | `agx-orin` | `8080` | HTTP (OpenAI-compat) |
| Vision (on-demand) | `agx-orin` | `8082` | HTTP (OpenAI-compat) |
| STT | `orin-nano` | `8001` | HTTP |
| TTS | `orin-nano` | `8880` | HTTP |
| Raphael-RAG | `agx-orin` | `8002` | HTTP |
| Qdrant | `agx-orin` | `6333` | HTTP |
| Mapper | `orin-nano` | `8003` | HTTP |

### Systemd

---
*Curated by Raphael from Git + RAG on 2026-12-14 08:42 PM EST.*
