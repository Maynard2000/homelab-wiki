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

The router also hosts speech-to-text (`STT_URL`), text-to-speech (`TTS_URL`), and a mapper service (`MAPPER_URL`), making `orin-nano` the edge gateway for both inference triage and audio I/O.

### Tier-1: Fast Tactician (`maynard-Z170N-Gaming-5`)

| Setting | Value |
|---------|-------|
| Hardware | Intel i7-6700K + GTX 1080 Ti (11 GB VRAM) |
| Model | Qwen2.5-Coder-7B (detected) |
| LLM URL | `http://192.168.1.103:8080/v1` |
| GPU layers | `--n-gpu-layers 99` (full offload) |
| Context size | `24,576` tokens |
| KV cache | `q8_0` (both K and V) |
| Flash Attention | `-fa on` |
| Parallel slots | `--parallel 1` |
| Chat template | Jinja via `--jinja --chat-template-file` |
| Alias | `qwen2.5-coder-14b` (systemd unit alias) |

The Z170N runs a dedicated Ansible playbook (`tune-z170n-coder.yml`) that templates the systemd service file. Key flags include `--cache-type-k q8_0` and `--cache-type-v q8_0` to maximize throughput within the 1080 Ti's VRAM budget. The service restarts automatically (`Restart=always`, `RestartSec=5`).

### Tier-2: Deep Strategist (`agx-orin`)

| Setting | Value |
|---------|-------|
| Hardware | NVIDIA Jetson AGX Orin (32 GB unified RAM) |
| Model | Qwen4-35B-A3B-UD-IQ4_XS (2-part GGUF) |
| Model path | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| LLM port | `8080` |
| Vision port | `8082` (on-demand `Qwen2.5-VL-7B`) |
| RAG port | `8002` (`raphael-rag.service`) |
| Vector DB | Qdrant on port `6333` |

The AGX Orin also runs the RAG stack (`raphael-rag.service` on `:8002`) and Qdrant (`:6333`), co-locating retrieval with deep reasoning. A vision model (`Qwen2.5-VL-7B`) is available on-demand via systemd socket activation on port `8082`.

---

## 3. Deployment & Wiring

### Ports & Endpoints

| Service | Host | Port |
|---------|------|------|
| Router triage | `orin-nano` | `8085` |
| Tier-0 LLM | `orin-nano` | (via router) |
| Tier-1 LLM | `maynard-Z170N-Gaming-5` | `8080` |
| Tier-2 LLM | `agx-orin` | `8080` |
| Vision (on-demand) | `agx-orin` | `8082` |
| RAG API | `agx-orin` | `8002` |
| Qdrant | `agx-orin` | `6333` |
| STT | `orin-nano` | `8001` |
| TTS | `orin-nano` | `8880` |

### Systemd Service (Z170N Example)

The Ansible playbook `tune-z170n-coder.yml` deploys a systemd unit:

```ini
[Unit]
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
  --alias qwen2.5-coder-14b
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

A handler (`Restart llama-server`) triggers `daemon_reload` and `state: restarted` on any config change.

### Configuration (`config.py`)

All endpoints are driven by environment variables with sensible defaults:

- `ROUTER_URL` → `http://192.168.1.116:8085/v1`

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 07:51 AM EST.*
