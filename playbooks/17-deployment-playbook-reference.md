# Deployment Playbook Reference

This page documents every Ansible playbook in the `homelab-iac` repository, what it installs, how each service works, and how the pieces are wired together across the Jetson nodes.

---

## Node Inventory

| Node | Role | Key Services |
|---|---|---|
| `agx-orin` (`192.168.1.128`) | Primary inference & RAG host | llama-server, Qdrant, RAG API, Kokoro TTS |
| `orin-nano` | Tier-0 sensory & voice edge | STT, TTS, RAG sidecars |

All services run as user `maynard`. All playbooks use `become: true` for privileged operations.

---

## Playbook Catalog

| Playbook | Target | Purpose |
|---|---|---|
| `deploy-orin-llm.yml` | agx-orin | Build llama.cpp, deploy Qwen2.5-32B |
| `deploy-agx-llamacpp-qwen4.yml` | agx-orin | Deploy Qwen4-35B-A3B with CUDA opts |
| `deploy-orin-rag.yml` | agx-orin | Qdrant container + FastEmbed RAG API |
| `deploy-orin-kokoro.yml` | agx-orin | Kokoro-82M ONNX TTS + DSP |
| `deploy_rag.yml` | orin-nano | Push RAG code, restart service |
| `migrate-tier0-to-orin-nano.yml` | both | Move STT/TTS/RAG to Orin Nano |

---

## LLM Inference — llama-server

### What Gets Installed

**`deploy-orin-llm.yml`** clones `llama.cpp` from GitHub, compiles it with CUDA targeting the Orin's SM 87 architecture, and downloads the **Qwen2.5-32B-Instruct Q4_K_M** GGUF model (~19.8 GB) from Hugging Face. It also creates a 16 GB NVMe swapfile at `/swapfile` for unified memory headroom.

**`deploy-agx-llamacpp-qwen4.yml`** deploys **Qwen4-35B-A3B** (UD-IQ4_XS quantization, split across two GGUF shards) with additional optimizations:

- `-ngl 99` — offload all layers to GPU
- `-ctk q8_0` / `-ctv q8_0` — quantized key/value cache tensors
- `-fa on` — flash attention enabled
- `--spec-type draft-mtp` — speculative decoding with multi-token prediction
- `-ot per_layer_token_embd=CPU` — token embedding layer pinned to CPU

### Service Configuration

Both playbooks deploy a systemd unit at `/etc/systemd/system/llama-server.service`:

- **User/Group:** `maynard`
- **Working directory:** `/opt/llama.cpp`
- **Environment:** CUDA paths set via `PATH` and `LD_LIBRARY_PATH`
- **Restart policy:** `always`, 5-second delay
- **Port:** `8080` on `0.0.0.0`
- **Context size:** 24576 (32B) or 32768 (Qwen4)

The unit orders after `network-online.target` and `jetson-clocks.service` to ensure GPU clocks are pinned before inference starts.

---

## RAG Stack — Qdrant + FastEmbed API

### What Gets Installed

**`deploy-orin-rag.yml`** sets up a two-component retrieval system:

1. **Qdrant** — runs as a Docker container (`raphael-qdrant`) with NVMe-backed storage at `/opt/raphael-rag/qdrant_storage`. Exposed on port `6333`.
2. **RAG API** — a FastAPI/Uvicorn server using `fastembed` (BAAI/bge-small-en-v1.5, 384-dim) for embedding and `qdrant-client` for vector search. Runs on port `8002`.

### Data Flow

- Documents are indexed via `POST /index` with source, path, text, and metadata fields.
- Semantic search via `POST /search` with query, limit, and optional filters (source, status, project, target_hw).
- The collection `homelab_knowledge` is auto-created on first run with cosine distance.
- Embedding cache stored at `/opt/raphael-rag/cache`.

---

## TTS — Kokoro-82M ONNX

### What Gets Installed

**`deploy-orin-kokoro.yml`** deploys a text-to-speech sidecar at `/opt/raphael-multimodal/tts/`:

- **Model:** Kokoro-82M ONNX (`kokoro-v1.0.onnx`) + voices bundle (`voices-v1.0.bin`)
- **DSP:** Mathematically fitted "Great Sage Crystalline" parameters in `raphael_dsp.json` (pitch lift 1.08, pre-emphasis 0.085, 3-tap reverb, stereo width 6.8ms)
- **Dependencies:** `kokoro-onnx`, `soundfile` in the multimodal venv
- **Port:** `8880`

The server lazily loads the model on first request, applies DSP post-processing, and returns WAV audio via FastAPI.

---

## Wiring & Port Summary

| Service | Port | Unit/Container |
|---|---|---|
| llama-server | 8080 | `llama-server.service` |
| Qdrant | 6333 | `raphael-qdrant` (Docker) |
| RAG API | 8002 | Uvicorn (venv) |
| Kokoro TTS | 8880 | FastAPI (venv) |

All services bind to `0.0.0.0` on `agx-orin` (`192.168.1.128`), making them reachable from other nodes on the LAN. The orchestrator connects to llama-server for inference, RAG API for knowledge retrieval, and Kokoro for voice output.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 12:20 PM EST.*
