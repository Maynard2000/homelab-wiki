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

| Trigger Type | Examples | Result |
|---|---|---|
| `@`-mentions | `@router`, `@3b` | `CHAT` |
| `@`-mentions | `@14b`, `@tactician` | `CODE` |
| `@`-mentions | `@32b`, `@35b`, `@strategist`, `@think` | `STRATEGY` |
| Length | ≥ 601 characters | `STRATEGY` |
| Strategy keywords | architect, refactor, surgery, multi-file, diagnose, root cause, ansible, playbook, systemd | `STRATEGY` |
| Tool keywords | hardware, status, health, scan, check, deploy, git, service, gpu, log, restart | `CODE` |
| Short + no targets | ≤ 4 words, no known hostnames or file extensions | `CHAT` |
| Fallback | 3B model single-word classification (2.5 s timeout) | `CHAT`/`CODE`/`STRATEGY` |

If the 3B model call times out or fails, the router falls back to a final keyword check and defaults to `CODE`.

---

## 2. Configuration & Components

### Model Paths & Environment Variables

All endpoints and model identifiers are centralised in `config.py` and overridable via `.env`:

| Variable | Default Value |
|---|---|
| `ORIN_NANO_MODEL` | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` |
| `Z170N_MODEL` | `qwen2.5-coder-7b` |
| `ORIN_MODEL` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` |
| `Z170N_LLM_URL` | `http://z170n.home` |
| `VISION_URL` | `http://agx-orin.home:8082/v1/chat/completions` |

An `EXTRA_LLM_NODES` env var accepts a JSON array of `{id, url}` dicts for additional backends beyond the core three tiers.

### Hardware Profiles (`profile_infra.yaml`)

Each node is declared with defined roles, services, and hardware specs:

| Node | Hardware | Defined Role |
|---|---|---|
| `orin-nano` | Jetson Nano (aarch64) | Tier-0 router/triage |
| `maynard-Z170N-Gaming-5` | i7-6700K + GTX 1080 Ti (11 GB VRAM) | Tier-1 fast tactician |
| `agx-orin` | Jetson AGX Orin (32 GB unified) | Tier-2 deep strategist |

The `agx-orin` also hosts **Qdrant** (port `6333`) for vector storage and **Raphael-RAG** (port `8002`) for retrieval-augmented generation. A **vision model** (`Qwen2.5-VL-7B` on port `8082`) is planned as an on-demand systemd socket service.

### llama-server Key Flags (Tier-1 Example)

From the Ansible playbook (`tune-z170n-coder.yml`):

```
--n-gpu-layers 99        # offload all layers to GPU
--ctx-size {{ ctx_size }}
--parallel 1             # single concurrent request
--jinja                  # Jinja2 chat template
--chat-template-file     # custom template path
--cache-type-k q8_0      # 8-bit KV cache (keys)
--cache-type-v q8_0      # 8-bit KV cache (values)
-fa on                   # Flash Attention enabled
--alias qwen2.5-coder-14b
```

The `q8_0` KV cache quantisation halves memory usage versus `f16`, critical on the 1080 Ti's 11 GB VRAM. Flash Attention (`-fa on`) further reduces memory and speeds up long-context inference.

---

## 3. Deployment & Wiring

### Ports & Endpoints

| Service | Host | Port |
|---|---|---|
| Tier-0 llama-server (router) | `orin-nano` | `8085` |
| Tier-1 llama-server (coder) | `maynard-Z170N-Gaming-5` | `8080` |
| Tier-2 llama-server (strategist) | `agx-orin` | `8080` |
| Vision model (on-demand) | `agx-orin` | `8082` |
| Qdrant vector DB | `agx-orin` | `6333` |
| Raphael-RAG | `agx-orin` | `8002` |
| STT (speech-to-text) | `orin-nano` | `8001` |
| TTS (text-to-speech) | `orin-nano` | `8880` |

### Systemd Service Unit

Each `llama-server` instance runs as a

---
*Curated by Raphael from Git + RAG on 2026-12-20 06:41 AM EST.*
