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

### Tier-1: Fast Tactician (`maynard-Z170N-Gaming-5`)

| Setting | Value |
|---------|-------|
| Hardware | Intel i7-6700K, GTX 1080 Ti (11 GB VRAM) |
| Model | `qwen2.5-coder-7b` |
| Port | `8080` |
| GPU layers | `--n-gpu-layers 99` (full offload) |
| Context | `24,576` tokens |
| KV cache | `q8_0` (both K and V) |
| Flash Attention | `-fa on` |
| Parallel slots | `--parallel 1` |
| Chat template | Jinja via `--jinja --chat-template-file` |
| Alias | `qwen2.5-coder-14b` (legacy alias) |

The systemd unit runs as a dedicated service user, restarts on failure after 5 seconds, and is managed by the `tune-z170n-coder.yml` Ansible playbook.

### Tier-2: Deep Strategist (`agx-orin`)

| Setting | Value |
|---------|-------|
| Hardware | NVIDIA Jetson AGX Orin (32 GB unified) |
| Model | `Qwen4-35B-A3B-UD-IQ4_XS` (2-part GGUF) |
| Port | `8080` |
| GPU layers | `--n-gpu-layers 99` |
| Context | `24,576` tokens |
| KV cache | `q8_0` |
| Flash Attention | Enabled |
| Parallel slots | `--parallel 1` |

The AGX Orin also hosts **Qdrant** (vector DB, port `6333`) and **Raphael-RAG** (port `8002`) for retrieval-augmented generation, plus an on-demand **Vision** endpoint (`Qwen2.5-VL-7B`, port `8082`) via systemd socket activation.

### Tier-0: Router (`orin-nano`)

| Setting | Value |
|---------|-------|
| Model | `Qwen2.5-3B-Instruct-Q4_K_M.gguf` |
| Router port | `8085` |
| STT port | `8001` |
| TTS port | `8880` |
| Mapper port | `8003` |

The Orin Nano handles speech-to-text, text-to-speech, and the triage classification model — all lightweight enough for its edge-class hardware.

### Shared Configuration (`config.py`)

All endpoints are driven by environment variables with sensible defaults. Key URLs:

- `Z170N_LLM_URL` → `http://192.168.1.103:8080/v1`
- `ORIN_LLM_URL` → `http://192.168.1.128:8080/v1`
- `ROUTER_URL` → `http://192.168.1.116:8085/v1`
- `VISION_URL` → `http://192.168.1.128:8082/v1/chat/completions`

An `EXTRA_LLM_NODES` env var accepts a JSON array of additional `{id, url}` objects for dynamic scaling.

---

## 3. Deployment & Wiring

### Ports Summary

| Host | Port | Service |
|------|------|---------|
| `orin-nano` (`192.168.1.116`) | `8085` | Triage router (3B) |
| `orin-nano` | `8001` | STT (speech-to-text) |
| `orin-nano` | `8880` | TTS (text-to-speech) |
| `orin-nano` | `8003` | Mapper |
| `maynard-Z170N` (`192.168.1.103`) | `8080` | Tier-1 llama-server |
| `agx-orin` (`192.168.1.128`) | `8080` | Tier-2 llama-server |
| `agx-orin` | `6333` | Qdrant vector DB |
| `agx-orin` | `8002` | Raphael-RAG |
| `agx-orin` | `8082` | Vision (on-demand) |

### Systemd Service Template

Each `llama-server` instance runs under a systemd unit with this structure:

```ini
[Unit]
Description=llama-server inference backend
After=network.target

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
  --alias {{ model_alias }}
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

Key flags explained:

- **`--n-gpu-layers 99`** — offload all layers to GPU (the number exceeds any

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 07:22 PM EST.*
