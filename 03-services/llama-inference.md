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
| Router port | `8085` |
| STT port | `8001` |
| TTS port | `8880` |
| Mapper port | `8003` |

The router also hosts speech-to-text (`STT_URL`), text-to-speech (`TTS_URL`), and a mapper service (`MAPPER_URL`), making `orin-nano` the edge gateway for voice and routing tasks.

### Tier-1: Fast Tactician (`maynard-Z170N-Gaming-5`)

| Setting | Value |
|---------|-------|
| CPU | Intel i7-6700K @ 4.00 GHz |
| GPU | NVIDIA GTX 1080 Ti (11 GB VRAM) |
| Model | Qwen2.5-Coder-7B |
| LLM port | `8080` |
| Context size | `24,576` tokens |
| KV cache | `q8_0` (K and V) |
| GPU layers | `99` (full offload) |
| Parallel slots | `1` |

The systemd unit (`llama-server.service`) launches with `--jinja` and a chat-template file, Flash Attention enabled (`-fa on`), and `Restart=always` with a 5-second restart delay. The alias is set to `qwen2.5-coder-14b` in the playbook template (the 14B variant is the intended production model on this node; the 7B is the currently detected loaded model).

### Tier-2: Deep Strategist (`agx-orin`)

| Setting | Value |
|---------|-------|
| Hardware | NVIDIA Jetson AGX Orin (32 GB unified) |
| Model | Qwen4-35B-A3B-UD-IQ4_XS |
| Model path | `/opt/models/UD-IQ4_XS/` (2-part GGUF) |
| LLM port | `8080` |
| Vision port | `8082` (on-demand socket) |
| RAG port | `8002` |
| Qdrant port | `6333` |
| Context size | `24,576` tokens |
| KV cache | `q8_0` |

The AGX Orin also runs **Qdrant** (vector database) and **Raphael-RAG** (retrieval-augmented generation service), making it the knowledge backbone alongside inference. A `Qwen2.5-VL-7B` vision model is available on-demand via systemd socket activation on port `8082`.

### Shared Configuration (`config.py`)

All endpoint URLs are driven by environment variables with sensible defaults:

- `ROUTER_URL` → `http://192.168.1.116:8085/v1`
- `Z170N_LLM_URL` → `http://192.168.1.103:8080/v1`
- `ORIN_LLM_URL` → `http://192.168.1.128:8080/v1`
- `VISION_URL` → `http://192.168.1.128:8082/v1/chat/completions`
- `RAG_URL` → `http://192.168.1.128:8002`

An `EXTRA_LLM_NODES` env var accepts a JSON array of additional `{id, url}` objects for dynamic node discovery.

---

## 3. Deployment & Wiring

### Triage Classification Logic

`router_triage.py` uses a layered decision cascade:

1. **Explicit mentions** — `@router`/`@3b` → CHAT; `@14b`/`@tactician` → CODE; `@32b`/`@35b`/`@strategist`/`@think` or prompt ≥ 601 chars → STRATEGY.
2. **Strategy keywords** — "architect", "refactor", "surgery", "multi-file", "diagnose", "root cause", "ansible", "playbook", "systemd".
3. **Short-prompt heuristic** — ≤ 4 words with no known target (hostnames, file extensions) → CHAT.
4. **Tool keywords** — "hardware", "status", "health", "restart", "deploy", "git", "rag", "wiki", etc. → CODE.
5. **3B model fallback** — sends first 500 chars to `orin-nano:8085` with `max_tokens: 6`, `temperature: 0.0`, 2.5 s timeout.
6. **Final fallback** — defaults to STRATEGY if strategy keywords match, otherwise CODE.

### Systemd & Ansible

The Z170N playbook (`tune-z170n-coder.yml`) templates the systemd unit with Jinja2 variables (`{{ llama_bin }}`, `{{ model_path }}`, `{{ bind_host }}`, `{{ bind_port }}`, `{{ ctx_size }}`, `{{ template_path }}`). A handler triggers `daemon_reload` and restart on any change.

Key `llama-server` flags across tiers:

| Flag | Purpose |
|------

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 12:02 AM EST.*
