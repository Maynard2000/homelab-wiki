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
| API Port | `8085` |
| Role | Prompt classification + lightweight chat |

The router also hosts STT (`:8001`), TTS (`:8880`), and a mapper service (`:8003`) per `config.py`.

### Tier-1: Fast Tactician (`maynard-Z170N-Gaming-5`)

| Setting | Value |
|---------|-------|
| Hardware | Intel i7-6700K, GTX 1080 Ti (11 GB VRAM) |
| Model | Qwen2.5-Coder-7B (detected) / 14B (playbook target) |
| API Port | `8080` |
| Context | 24,576 tokens |
| KV Cache | `q8_0` (both K and V) |
| GPU Layers | 99 (full offload) |
| Flash Attention | Enabled (`-fa on`) |
| Parallel | 1 |
| Template | Jinja chat template via `--chat-template-file` |
| Alias | `qwen2.5-coder-14b` |

The Ansible playbook `tune-z170n-coder.yml` manages the systemd unit. Key flags: `--n-gpu-layers 99` forces all layers onto the 1080 Ti, `--parallel 1` prevents VRAM contention, and `--jinja` enables structured tool-calling output.

### Tier-2: Deep Strategist (`agx-orin`)

| Setting | Value |
|---------|-------|
| Hardware | NVIDIA Jetson AGX Orin (32 GB unified RAM) |
| Model | Qwen4-35B-A3B-UD-IQ4_XS (2-part GGUF) |
| API Port | `8080` |
| Context | 24,576 tokens |
| KV Cache | `q8_0` |
| Flash Attention | Enabled |
| Parallel | 1 |
| Vision (on-demand) | Qwen2.5-VL-7B on `:8082` |

The AGX Orin also runs **Qdrant** (`:6333`) for vector storage and **Raphael-RAG** (`:8002`) for retrieval-augmented generation, making it the knowledge hub of the inference stack.

### Triage Classification Logic

`classify_tier()` uses a layered decision tree:

1. **Explicit mentions** — `@router`/`@3b` → CHAT; `@14b`/`@tactician` → CODE; `@32b`/`@35b`/`@strategist`/`@think` or prompt ≥ 601 chars → STRATEGY.
2. **Strategy keywords** — "architect", "refactor", "surgery", "multi-file", "diagnose", "root cause", "ansible", "playbook", "systemd".
3. **Short-prompt heuristic** — ≤ 4 words with no known target → CHAT.
4. **Tool keywords** — "hardware", "status", "health", "deploy", "git", "restart", etc. → CODE.
5. **3B model fallback** — sends first 500 chars to `orin-nano:8085` with `max_tokens: 6`, `temperature: 0.0`.
6. **Default** — falls back to STRATEGY if strategy keywords match, otherwise CODE.

---

## 3. Deployment & Wiring

### Ports & Endpoints

| Service | Host | Port |
|---------|------|------|
| Tier-0 Router (3B) | `orin-nano` | `8085` |
| Tier-1 Coder (7B/14B) | `maynard-Z170N-Gaming-5` | `8080` |
| Tier-2 Strategist (35B) | `agx-orin` | `8080` |
| Vision (on-demand) | `agx-orin` | `8082` |
| RAG | `agx-orin` | `8002` |
| Qdrant | `agx-orin` | `6333` |
| STT | `orin-nano` | `8001` |
| TTS | `orin-nano` | `8880` |

All URLs are constructed in `config.py` using environment variables with sensible defaults (e.g., `Z170N_LLM_URL`, `ORIN_LLM_URL`, `ROUTER_URL`).

### Systemd Service (Tier-1 Example)

The `tune-z170n-coder.yml` Ansible playbook deploys a systemd unit:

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

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 08:01 PM EST.*
