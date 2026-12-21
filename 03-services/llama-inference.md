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

- **Explicit mentions:** `@router`/`@3b` → CHAT; `@14b`/`@tactician` → CODE; `@32b`/`@35b`/`@strategist`/`@think` → STRATEGY.
- **Strategy keywords:** "architect", "refactor", "surgery", "multi-file", "diagnose", "root cause", "ansible", "playbook", "systemd".
- **Short-prompt guard:** ≤4 words with no known target → CHAT.
- **Tool keywords:** "hardware", "status", "health", "deploy", "git", "restart", "gpu", etc. → CODE.
- **Fallback:** 3B model classification call, then keyword re-check; defaults to CODE if unresolved.

## 2. Configuration & Components

### Service Configuration

Each tier runs `llama-server` as a systemd service. The Z170N (Tier-1) playbook (`tune-z170n-coder.yml`) reveals the canonical service template:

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

Key flags: `--n-gpu-layers 99` offloads all layers to GPU; `--ctx-size 24576` provides a 24K-token context window; `--cache-type-k q8_0` / `--cache-type-v q8_0` quantizes KV cache to save VRAM; `-fa on` enables Flash Attention; `--parallel 1` limits concurrent requests to one.

### Model Paths & Endpoints (from `config.py`)

| Component | Host | Port | Model / URL |
|-----------|------|------|-------------|
| Tier-0 (Router) | `orin-nano` | `8085` | Qwen2.5-3B-Instruct |
| Tier-1 (Coder) | `z170n` | `8080` | qwen2.5-coder-7b |
| Tier-2 (Strategist) | `agx-orin` | `8080` | Qwen4-35B-A3B-UD-IQ4_XS |
| Vision (on-demand) | `agx-orin` | `8082` | Qwen2.5-VL-7B |
| STT | `orin-nano` | `8001` | Audio transcription |
| TTS | `orin-nano` | `8880` | Audio synthesis |
| RAG | `agx-orin` | `8002` | Raphael RAG service |

The `config.py` module centralizes all endpoint URLs via environment variables with sensible defaults. `ROUTER_URL` points to `orin-nano:8085/v1`, `ORIN_LLM_URL` to `agx-orin:8080/v1`, and `Z170N_LLM_URL` to `z170n.home`. An `EXTRA_LLM_NODES` env var accepts a JSON array of additional `{id, url}` nodes for dynamic scaling.

### Infrastructure Profile (`profile_infra.yaml`)

The profile confirms each node's defined roles and loaded models:

- **`agx-orin`** (NVIDIA Jetson AGX Orin, aarch64, 32 GB unified RAM): roles `tier-2-deep-strategist`, `edge-ai-worker`. Services: `llama-server` (`:8080`), `qdrant` (`:6333`), `raphael-rag` (`:8002`). Loaded model: `Qwen4-35B-A3B-UD-IQ4_XS`.
- **`maynard-Z170N-Gaming-5`** (Intel i7-6700K, NVIDIA GTX 1080 Ti 11 GB VRAM): role `tier-1-fast-tactician`. Service: `llama-server` (`:8080`). Loaded model: `qwen2.5-coder-7b`.
- **`orin-nano`** (Jetson Nano, aarch64): hosts the triage router and auxiliary services (STT, TTS, mapper).

## 3. Deployment & Wiring

### Ports & Network Map

| Service | Hostname | Port | Protocol |
|---------|----------|------|----------|
| llama-server (T1) | `maynard-Z170N-Gaming-5` | `8080` | HTTP |
| llama-server (T2) | `agx-orin` | `8080` | HTTP |
| Triage Router | `orin-nano` | `8085` | HTTP |
| Vision (on-demand) | `agx-orin` | `8082` | HTTP |
| STT |

---
*Curated by Raphael from Git + RAG on 2026-12-20 08:13 PM EST.*
