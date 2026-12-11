# Deployment Playbook Reference

This page documents every Ansible playbook in the `homelab-iac` repository, what each installs, how the service works in plain English, and how the pieces are wired together under the hood.

---

## Node Inventory

| Node (`hostname` / IP) | Role | Key Services |
|---|---|---|
| `ai-master` | Control Plane | `raphael-web`, Ansible controller |
| `orin-nano` | Sensory & RAG Hub | `raphael-router`, STT/TTS, Qdrant, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | Tier-1 Fast Tactician | `llama-server` (bare-metal GPU) |
| `agx-orin` | Tier-2 Deep Strategist | `llama-server`, Qdrant, RAG API, Kokoro TTS |
| `pihole` | Infra / DNS / PXE | `pihole-FTL`, `caddy`, `cloudflared` |
| `sandbox` | CI / Staging | Ansible `--check --diff` |
| `appliance` | Diskless PXE Worker | Alpine Linux, `distcc` |
| `worker-01` | Diskless PXE Worker | Alpine Linux, `distcc` |

**Hardware (agx-orin):** NVIDIA Jetson AGX Orin Developer Kit · aarch64 · 32 GB RAM · NVMe storage · Ubuntu 26.04.1 LTS · Docker enabled.

All services run as user `maynard`. All playbooks use `become: true` for privileged operations.

---

## Playbook Catalog

| Playbook | Target | Purpose |
|---|---|---|
| `deploy-orin-llm.yml` | agx-orin | Build llama.cpp, deploy Qwen2.5-32B |
| `deploy-agx-llamacpp-qwen4.yml` | agx-orin | Deploy Qwen4-35B-A3B with CUDA opts |
| `deploy-orin-rag.yml` | agx-orin | Qdrant container + FastEmbed RAG API |
| `deploy-orin-kokoro.yml` | agx-orin | Kokoro-82M ONNX TTS + DSP |

---

## Playbook Deep-Dives

### `deploy-orin-llm.yml` — Build & Deploy Qwen2.5-32B

**What it does:** Compiles `llama.cpp` from source with native CUDA support for the Orin's GPU (compute capability `sm_87`), downloads the Qwen2.5-32B-Instruct Q4_K_M GGUF model (~19.8 GB), and registers a systemd service.

**Under the hood:**

- Creates a 16 GB NVMe swapfile at `/swapfile` for unified-memory headroom (idempotent — checks if file exists first).
- Installs build deps (`cmake`, `libcurl4-openssl-dev`, etc.) via `apt`.
- Clones `llama.cpp` from GitHub, configures with `cmake -DGGML_CUDA=ON -DCMAKE_CUDA_ARCHITECTURES=87`, and compiles the `llama-server` binary.
- Writes `/etc/systemd/system/llama-server.service` — runs as `maynard`, binds `0.0.0.0:8080`, context size 24576 tokens.
- Handler restarts the service on change.

**Key paths:** `/opt/llama.cpp` (source + build), `/opt/models/` (GGUF files).

---

### `deploy-agx-llamacpp-qwen4.yml` — Deploy Qwen4-35B-A3B

**What it does:** Deploys the newer Qwen4-35B-A3B model (Mixture-of-Experts architecture) with advanced CUDA inference flags. Assumes `llama.cpp` is already built.

**Under the hood:**

- Sets model directory ownership to `maynard`.
- Writes a systemd unit with optimized flags:
  - `-ngl 99` — offload all layers to GPU
  - `-c 32768` — 32K context window
  - `-ctk q8_0 -ctv q8_0` — quantized KV-cache tensors
  - `-fa on` — flash attention enabled
  - `--spec-type draft-mtp --spec-draft-n-max 2` — speculative decoding with multi-token prediction
  - `-ot per_layer_token_embd` — offload token embeddings
- Model file: `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`
- Port: `8080`, binds all interfaces.

---

### `deploy-orin-rag.yml` — Qdrant + FastEmbed RAG API

**What it does:** Spins up a Qdrant vector database in Docker and a Python FastAPI sidecar that handles document indexing and semantic search.

**Under the hood:**

- Creates `/opt/raphael-rag/` with subdirectories for Qdrant storage and embedding cache.
- Runs `qdrant/qdrant:latest` container named `raphael-qdrant`, mapping port `6333`, with persistent volume at `/opt/raphael-rag/qdrant_storage`.
- Creates a Python venv, installs `fastapi`, `uvicorn`, `qdrant-client`, and `fastembed`.
- Writes `server.py` — a FastAPI app that:
  - Uses `BAAI/bge-small-en-v1.5` (384-dim embeddings, cosine distance).
  - Auto-creates collection `homelab_knowledge` on startup.
  - Exposes `/index` (upsert + delete docs) and `/search` (semantic query with metadata filters) endpoints.
- RAG API listens on port `8002`.

**Data flow:** Documents are pushed to `/index` → embedded by FastEmbed → stored in Qdrant. Queries hit `/search` → embedded → cosine similarity lookup → ranked results returned.

---

### `deploy-orin-kokoro.yml` — Kokoro-82M TTS Sidecar

**What it does:** Deploys a text-to-speech server using the Kokoro-82M ONNX model with custom DSP ("Great Sage Crystalline") post-processing.

**Under the hood:**

- Creates `/opt/raphael-multimodal/tts/kokoro/` directory.
- Installs `kokoro-onnx` and `soundfile` into the multimodal venv.
- Downloads `kokoro-v1.0.onnx` and `voices-v1.0.bin` from GitHub releases (idempotent — checks file size).
- Writes `raphael_dsp.json` with fitted DSP parameters (pitch lift, pre-emphasis, multi-tap delay gains, stereo width).
- Writes `server.py` — a FastAPI app that loads the Kokoro model, synthesizes speech, applies DSP, and returns WAV audio.
- TTS server listens on port `8880`.

---

## Service Port Map

| Service | Port | Node |
|---|---|---|
| `llama-server` (inference) | 8080 | agx-orin |
| Qdrant (vector DB) | 6333 | agx-orin |
| RAG API (FastEmbed) | 8002 | agx-orin |
| Kokoro TTS | 8880 | agx-orin |

---

## Deployment Flow

1. **Prerequisites:** `llama.cpp` must be compiled before `deploy-agx-llamacpp-qwen4.yml` runs (handled by `deploy-orin-llm.yml`).
2. **Idempotency:** All playbooks are idempotent — they check for existing files, containers, and swap before acting.
3. **Systemd integration:** L

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 01:22 PM EST.*
