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

The router also hosts speech-to-text (`STT_URL`), text-to-speech (`TTS_URL`), and a mapper service (`MAPPER_URL`), making `orin-nano` the edge gateway for voice and routing.

### Tier-1: Fast Tactician (`maynard-Z170N-Gaming-5`)

| Setting | Value |
|---------|-------|
| Hardware | Intel i7-6700K + GTX 1080 Ti (11 GB VRAM) |
| Model | Qwen2.5-Coder-7B |
| LLM port | `8080` |
| Context size | `24,576` tokens |
| KV cache | `q8_0` (K and V) |
| GPU layers | `99` (full offload) |
| Parallel slots | `1` |
| Flash Attention | `on` |
| Chat template | Jinja (`--jinja`) |

The Ansible playbook (`tune-z170n-coder.yml`) deploys a systemd unit with `Restart=always` and `RestartSec=5`, ensuring the server recovers from crashes automatically.

### Tier-2: Deep Strategist (`agx-orin`)

| Setting | Value |
|---------|-------|
| Hardware | NVIDIA Jetson AGX Orin (32 GB unified RAM) |
| Model | Qwen4-35B-A3B-UD-IQ4_XS |
| Model path | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| LLM port | `8080` |
| Vision port | `8082` (on-demand `Qwen2.5-VL-7B`) |
| RAG port | `8002` |
| Qdrant port | `6333` |
| Context size | `24,576` tokens |
| KV cache | `q8_0` |
| Flash Attention | `on` |
| Parallel slots | `1` |

The AGX Orin also runs **Qdrant** (vector database) and **Raphael-RAG** (retrieval-augmented generation service), making it the knowledge backbone alongside inference.

---

## 3. Deployment & Wiring

### Ports & Endpoints

| Service | Host | Port | URL pattern |
|---------|------|------|-------------|
| Router triage | `orin-nano` | `8085` | `http://192.168.1.116:8085/v1` |
| Tier-1 LLM | `maynard-Z170N` | `8080` | `http://192.168.1.103:8080/v1` |
| Tier-2 LLM | `agx-orin` | `8080` | `http://192.168.1.128:8080/v1` |
| Vision (on-demand) | `agx-orin` | `8082` | `http://192.168.1.128:8082/v1/chat/completions` |
| RAG | `agx-orin` | `8002` | `http://192.168.1.128:8002` |
| STT | `orin-nano` | `8001` | `http://192.168.1.116:8001/v1/audio/transcriptions` |
| TTS | `orin-nano` | `8880` | `http://192.168.1.116:8880/v1/audio/speech` |
| Qdrant | `agx-orin` | `6333` | `http://192.168.1.128:6333` |

All endpoints expose OpenAI-compatible `/v1/chat/completions` routes, so any client (PWA, CLI, automation) can swap backends by changing the base URL.

### Configuration (`config.py`)

All URLs and model paths are driven by environment variables with sensible defaults. Key variables:

- `ROUTER_URL` — triage endpoint (defaults to `orin-nano:8085`)
- `Z170N_LLM_URL` — Tier-1 endpoint
- `ORIN_LLM_URL` — Tier-2 endpoint
- `VISION_URL` — on-demand vision model
- `RAG_URL` — retrieval service
- `EXTRA_LLM_NODES` — JSON array for adding additional inference nodes dynamically

### Triage Logic (`router_triage.py`)

The `classify_tier()` function uses a layered decision cascade:

1. **Explicit mentions** — `@router`/`@3b` → CHAT; `@14b`/`@tactician`

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 05:56 AM EST.*
