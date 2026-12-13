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
| Role | Prompt classification + lightweight chat |

The router also hosts adjacent services: STT on port `8001`, TTS on port `8880`, and a mapper service on port `8003`.

### Tier-1: Fast Tactician (`maynard-Z170N-Gaming-5`)

| Setting | Value |
|---------|-------|
| Hardware | Intel i7-6700K, NVIDIA GTX 1080 Ti (11 GB VRAM) |
| Model | Qwen2.5-Coder-7B (detected) |
| API port | `8080` |
| Context size | `24,576` tokens |
| KV cache | `q8_0` (both K and V) |
| GPU layers | `99` (full offload) |
| Flash Attention | `on` |
| Parallel slots | `1` |
| Chat template | Jinja (`--jinja` + template file) |
| Alias | `qwen2.5-coder-14b` |

The systemd unit (`llama-server.service`) runs as a dedicated `service_user`, starts with `Restart=always` / `RestartSec=5`, and is ordered `After=network.target`. The Ansible playbook `tune-z170n-coder.yml` manages deployment and triggers a handler (`Restart llama-server`) with `daemon_reload: true` on config changes.

### Tier-2: Deep Strategist (`agx-orin`)

| Setting | Value |
|---------|-------|
| Hardware | NVIDIA Jetson AGX Orin (32 GB unified RAM) |
| Model | Qwen4-35B-A3B-UD-IQ4_XS (2-part GGUF) |
| Model path | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| API port | `8080` |
| Context size | `24,576` tokens |
| KV cache | `q8_0` |
| Flash Attention | `on` |
| Parallel slots | `1` |

The AGX Orin also runs **Qdrant** (vector DB, port `6333`) and **Raphael-RAG** (port `8002`) as co-located services. A **Vision** endpoint (`Qwen2.5-VL-7B`, port `8082`) is available on-demand via a systemd socket.

### Shared Config (`config.py`)

All endpoint URLs are driven by environment variables with sensible defaults:

| Variable | Default |
|----------|---------|
| `ROUTER_URL` | `http://192.168.1.116:8085/v1` |
| `Z170N_LLM_URL` | `http://192.168.1.103:8080/v1` |
| `ORIN_LLM_URL` | `http://192.168.1.128:8080/v1` |
| `VISION_URL` | `http://192.168.1.128:8082/v1/chat/completions` |
| `RAG_URL` | `http://192.168.1.128:8002` |

An `EXTRA_LLM_NODES` env var accepts a JSON array of additional `{id, url}` objects for dynamic node discovery.

---

## 3. Deployment & Wiring

### Triage Classification Logic

`classify_tier()` in `router_triage.py` applies rules in strict order:

1. **Explicit mentions** — `@router`/`@3b` → CHAT; `@14b`/`@tactician` → CODE; `@32b`/`@35b`/`@strategist`/`@think` or prompt ≥ 601 chars → STRATEGY.
2. **Strategy keywords** — "architect", "refactor", "surgery", "multi-file", "diagnose", "root cause", "strategy", "design", "ansible", "playbook", "systemd".
3. **Short-prompt heuristic** — ≤ 4 words with no known target (hostnames, file extensions) → CHAT.
4. **Tool keywords** — "hardware", "status", "health", "restart", "deploy", "git", "rag", "wiki", "gpu", etc. → CODE.
5. **3B model fallback** — sends truncated prompt (500 chars) to `ROUTER_URL` with `max_tokens: 6`, `temperature: 0.0`, 2.5 s timeout. Parses response for CHAT/CODE/STRATEGY.
6. **Default** — falls back to STRATEGY if strategy keywords match, otherwise CODE.

### Port Map

| Host | Port | Service |
|------|------|---------|
| `orin-nano` (`192.168.1.116`) | `8085` | Triage router |
| `orin-nano` | `8001` | STT

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 10:42 PM EST.*
