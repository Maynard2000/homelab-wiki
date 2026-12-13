# 3-Tier llama-server Inference Backends

## 1. Purpose & Architecture

The homelab runs a **three-tier inference pipeline** built on `llama-server` (llama.cpp's OpenAI-compatible HTTP server). Each tier matches a hardware class to a reasoning depth, so routine chat never burns GPU time that complex architecture work needs.

| Tier | Role | Host | Model |
|------|------|------|-------|
| Tier-0 | Router / Triage | `orin-nano` (`192.168.1.116`) | Qwen2.5-3B-Instruct |
| Tier-1 | Fast Tactician | `maynard-Z170N-Gaming-5` (`192.168.1.103`) | Qwen2.5-Coder-7B |
| Tier-2 | Deep Strategist | `agx-orin` (`192.168.1.128`) | Qwen4-35B-A3B-UD-IQ4_XS |

A lightweight **triage router** (`router_triage.py`) classifies every incoming prompt into one of three buckets — `CHAT`, `CODE`, or `STRATEGY` — using keyword heuristics first, then a fast 3B model call (2.5 s timeout) as fallback. The classification result determines which backend handles the request.

**Request flow:**

1. User prompt arrives at the router (port `8085` on `orin-nano`).
2. `classify_tier()` inspects the prompt for explicit `@`-mentions (`@router`, `@14b`, `@32b`), keyword triggers, and word count.
3. Ambiguous prompts are sent to the 3B model with a strict system prompt that demands a single-word answer.
4. The result (`CHAT` → Tier-0, `CODE` → Tier-1, `STRATEGY` → Tier-2) is returned to the caller, which then forwards the full request to the appropriate `llama-server` endpoint.

This design keeps latency low for simple queries while reserving the AGX Orin's 32 GB unified memory for tasks that genuinely need deep reasoning.

---

## 2. Configuration & Components

### Tier-0: Router / Triage (`orin-nano`)

| Setting | Value |
|---------|-------|
| Hardware | NVIDIA Jetson Orin Nano |
| Model | Qwen2.5-3B-Instruct-Q4_K_M.gguf |
| Model path | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` |
| API port | `8085` |
| Router URL | `http://192.168.1.116:8085/v1` |

The router also hosts adjacent services: STT on port `8001`, TTS on port `8880`, and a mapper service on port `8003`.

### Tier-1: Fast Tactician (`maynard-Z170N-Gaming-5`)

| Setting | Value |
|---------|-------|
| Hardware | Intel i7-6700K + GTX 1080 Ti (11 GB VRAM) |
| Model | Qwen2.5-Coder-7B |
| API port | `8080` |
| LLM URL | `http://192.168.1.103:8080/v1` |

The `tune-z170n-coder.yml` Ansible playbook manages the systemd unit. Key `llama-server` flags:

- `--n-gpu-layers 99` — offload all layers to the 1080 Ti.
- `--ctx-size {{ ctx_size }}` — context window (templated; README references 24,576).
- `--parallel 1` — single concurrent request.
- `--jinja` + `--chat-template-file` — Jinja2 chat template for correct token formatting.
- `--cache-type-k q8_0 --cache-type-v q8_0` — 8-bit quantized KV cache to save VRAM.
- `-fa on` — Flash Attention enabled.
- `--alias qwen2.5-coder-14b` — model alias reported via the API.

The systemd unit runs as `{{ service_user }}`, uses `Restart=always` with `RestartSec=5`, and is `WantedBy=multi-user.target`.

### Tier-2: Deep Strategist (`agx-orin`)

| Setting | Value |
|---------|-------|
| Hardware | NVIDIA Jetson AGX Orin (32 GB unified RAM) |
| Model | Qwen4-35B-A3B-UD-IQ4_XS (2-part GGUF) |
| Model path | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| API port | `8080` |
| LLM URL | `http://192.168.1.128:8080/v1` |

The AGX Orin also runs **Qdrant** (vector DB, port `6333`) and **Raphael-RAG** (port `8002`) as co-located services. A **Vision** endpoint (`Qwen2.5-VL-7B`) is available on-demand at port `8082` via a systemd socket.

### Shared Config (`config.py`)

All URLs and model paths are centralized in `config.py` with `.env` overrides. Key variables:

| Variable | Default |
|----------|---------|
| `ROUTER_URL` | `http://192.168.1.116:8085/v1` |
| `Z170N_LLM_URL` | `http://192.168.1.103:8080/v1` |
| `ORIN_LLM_URL` | `http://192.168.1.128:8080/v1` |
| `VISION_URL` | `http://192.168.1.128:8082/v1/chat/completions` |
| `RAG_URL` | `http://192.168.1.128:8002` |

An `EXTRA_LLM_NODES` env var accepts a JSON array of additional `{id, url}` nodes for dynamic scaling.

---

## 3. Deployment & Wiring

### Triage Logic (`router_triage.py`)

The `classify_tier()` function applies rules in strict order:

1. **Explicit mentions** — `@router`/`@3b` → CHAT; `@14b`/`@tactician` → CODE; `@32b`/`@35b`/`@strategist`/`@think` or prompt ≥ 601 chars → STRATEGY.
2. **Strategy keywords** — "architect", "refactor", "surgery", "multi-file", "diagnose", "root cause", "strategy", "design", "ansible", "playbook", "systemd".
3. **Short-prompt heuristic** — ≤ 4 words with no known target (hostnames, file extensions) → CHAT.
4. **Tool keywords** — "hardware", "status", "health", "restart", "deploy", "git", "rag", "wiki", etc. → CODE.
5. **3B model fallback** — sends the prompt (truncated to 500 chars) to the Tier-0 model with `max_tokens: 6`, `temperature: 0.0`, and a 2.5 s timeout. Parses the single-word response.
6. **Final fallback

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 09:23 PM EST.*
