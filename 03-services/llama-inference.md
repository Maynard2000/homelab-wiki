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
| 1 | `@router`, `@3b` mention | `CHAT` |
| 2 | `@14b`, `@tactician` mention | `CODE` |
| 3 | `@32b`, `@35b`, `@strategist`, `@think`, or ≥601 chars | `STRATEGY` |
| 4 | Strategy keywords (architect, refactor, ansible, etc.) | `STRATEGY` |
| 5 | ≤4 words with no known targets | `CHAT` |
| 6 | Tool keywords (hardware, deploy, git, etc.) | `CODE` |
| 7 | Fallback: 3B model classification call | Model decides |
| 8 | Default fallback | `CODE` |

## 2. Configuration & Components

### Model Paths & Environment Variables

All model identifiers and host URLs are centralized in `config.py` and can be overridden via `.env`:

| Variable | Default | Purpose |
|----------|---------|---------|
| `ORIN_NANO_MODEL` | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 triage model |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 coding model |
| `ORIN_MODEL` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` | Tier-2 strategy model |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Triage router endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference endpoint |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference endpoint |

Additional service URLs are also defined: `VISION_URL` (`:8082` on `agx-orin`), `STT_URL` (`:8001` on `orin-nano`), `TTS_URL` (`:8880` on `orin-nano`), `RAG_URL` (`:8002` on `agx-orin`), and `MAPPER_URL` (`:8003` on `orin-nano`).

### Hardware Profiles

From `profile_infra.yaml`, each node's defined roles and services are tracked:

- **`agx-orin`** — NVIDIA Jetson AGX Orin (aarch64, 32 GB unified RAM). Roles: `tier-2-deep-strategist`, `edge-ai-worker`. Services: `llama-server` (`:8080`), `qdrant` (`:6333`), `raphael-rag` (`:8002`). Loaded model: `Qwen4-35B-A3B-UD-IQ4_XS`.
- **`maynard-Z170N-Gaming-5`** — Intel i7-6700K, NVIDIA GTX 1080 Ti (x86_64). Roles: `tier-1-fast-tactician`, `bare-metal-inference`. Service: `llama-server` (`:8080`). Loaded model: `qwen2.5-coder-7b`.
- **`orin-nano`** — Jetson Nano-class edge device. Hosts the triage router (`:8085`), STT, TTS, and mapper services.

### llama-server Flags (Tier-1 Example)

The Ansible playbook for the Z170N node (`tune-z170n-coder.yml`) configures `llama-server` with these key flags:

```
--n-gpu-layers 99        # offload all layers to GPU
--ctx-size {{ ctx_size }}
--parallel 1             # single concurrent request
--jinja                  # enable Jinja chat template
--chat-template-file     # custom template path
--cache-type-k q8_0      # 8-bit KV cache (keys)
--cache-type-v q8_0      # 8-bit KV cache (values)
-fa on                   # Flash Attention enabled
--alias qwen2.5-coder-14b
```

The `q8_0` KV cache quantization reduces VRAM consumption significantly, critical on the 1080 Ti's 11 GB VRAM. Flash Attention (`-fa on`) further improves throughput by reducing memory bandwidth requirements during attention computation.

## 3. Deployment & Wiring

### Ports & Endpoints

| Service | Host | Port | Protocol |
|---------|------|------|----------|
| Triage Router | `orin-nano` | `8085` | HTTP (OpenAI-compat) |
| Tier-1 LLM | `maynard-Z170N-Gaming-5` | `8080` | HTTP (OpenAI-compat) |
| Tier-2 LLM | `agx-orin` | `8080` | HTTP (OpenAI-compat) |
| Vision (on-demand) | `agx-orin` | `8082` | HTTP (OpenAI-compat) |
| RAG | `agx-orin` | `800

---
*Curated by Raphael from Git + RAG on 2026-12-15 12:42 PM EST.*
