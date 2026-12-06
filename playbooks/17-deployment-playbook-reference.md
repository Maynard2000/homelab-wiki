# Deployment Playbook Reference

This page documents every Ansible playbook in the `homelab-iac` repository, what it installs, how each service works, and how the pieces are wired together across the two Jetson nodes.

---

## Node Inventory

| Node | Role | Key Services |
|---|---|---|
| **agx-orin** (Jetson AGX Orin) | Primary inference & RAG host | llama-server (Qwen4-35B), Qdrant, RAG API, Kokoro TTS |
| **orin-nano** (Jetson Orin Nano) | Tier-0 sensory & voice edge | STT, TTS, RAG sidecars (migrated from AGX Orin) |

All services run as user `maynard`. All playbooks use `become: true` for privileged operations.

---

## Playbook Catalog

| Playbook | Target Host | Purpose |
|---|---|---|
| `deploy-orin-llm.yml` | agx-orin | Build llama.cpp from source, deploy 32B Qwen model |
| `deploy-agx-llamacpp-qwen4.yml` | agx-orin | Deploy Qwen4-35B-A3B with optimized CUDA flags |
| `deploy-orin-rag.yml` | agx-orin | Qdrant container + FastEmbed RAG server |
| `deploy-orin-kokoro.yml` | agx-orin | Kokoro-82M ONNX TTS with DSP post-processing |
| `deploy_rag.yml` | orin-nano | Push updated RAG server code, restart service |
| `migrate-tier0-to-orin-nano.yml` | orin-nano + agx-orin | Deploy STT/TTS/RAG to Orin Nano, decommission from AGX Orin |

---

## LLM Inference — llama-server

### What Gets Installed

The `deploy-orin-llm.yml` playbook clones `llama.cpp` from GitHub, compiles it with CUDA support targeting the Orin's SM 87 architecture, and downloads the **Qwen2.5-32B-Instruct Q4_K_M** GGUF model (~19.8 GB) from Hugging Face. It also creates a 16 GB NVMe swapfile at `/swapfile` for unified memory headroom.

The newer `deploy-agx-llamacpp-qwen4.yml` playbook deploys **Qwen4-35B-A3B** (UD-IQ4_XS quantization, split across two GGUF shards) with additional optimizations: flash attention (`-fa on`), speculative decoding via MTP draft tokens (`--spec-type draft-mtp`, `--spec-draft-n-max 2`), and CPU offload for token embeddings (`-ot per_layer_token_embd=CPU`).

### How It Runs

Both playbooks write a systemd unit at `/etc/systemd/system/llama-server.service`:

| Setting | Value |
|---|---|
| **Binary** | `/opt/llama.cpp/build/bin/llama-server` |
| **Port** | `8080` |
| **Bind** | `0.0.0.0` (all interfaces) |
| **Context** | 24576 (32B) or 32768 (Qwen4) |
| **GPU layers** | `-ngl 99` (all layers to GPU) |
| **Restart policy** | `always`, 5-second delay |
| **Ordering** | After `network-online.target` and `jetson-clocks.service` |

The service exposes an OpenAI-compatible API. The Qwen4 variant adds `--parallel 1`, `--slots`, and `--metrics` flags for observability and slot management.

---

## RAG Knowledge Base — Qdrant + FastEmbed

### What Gets Installed

`deploy-orin-rag.yml` sets up the vector database and semantic search layer on the AGX Orin:

1. **Directory structure** under `/opt/raphael-rag/` — including `qdrant_storage/` for persistent vector data and `cache/` for embedding model weights.
2. **Qdrant** runs as a Docker container (`raphael-qdrant`) with `--restart unless-stopped`, mapping port `6333` and bind-mounting NVMe storage.
3. **Python venv** at `/opt/raphael-rag/venv` with `fastapi`, `uvicorn`, `qdrant-client`, and `fastembed`.
4. **RAG server** (`server.py`) — a FastAPI app using the `BAAI/bge-small-en-v1.5` embedding model (384-dim vectors, cosine distance) against a Qdrant collection called `homelab_knowledge`.

### How It Works

The RAG server exposes port **8002** and provides:

- **`/health`** — health check endpoint
- **Index endpoint** — accepts documents, chunks them (900 chars, 150 overlap), embeds via FastEmbed, and upserts into Qdrant
- **Search endpoint** — embeds a query, performs cosine similarity search, returns top-k results

The `deploy_rag.yml` playbook handles incremental updates to the Orin Nano's RAG sidecar by copying a new `server.py` and triggering a systemd restart via handler notification.

---

## Text-to-Speech — Kokoro-82M

### What Gets Installed

`deploy-orin-kokoro.yml` deploys the **Kokoro-82M** ONNX TTS engine on the AGX Orin:

1. Downloads `kokoro-v1.0.onnx` and `voices-v1.0.bin` from the `thewh1teagle/kokoro-onnx` GitHub release into `/opt/raphael-multimodal/tts/kokoro/`.
2. Installs `kokoro-onnx` and `soundfile` into the multimodal venv.
3. Writes a **DSP parameter file** (`raphael_dsp.json`) with mathematically fitted "Great Sage Crystalline" post-processing: pitch lift (1.08), pre-emphasis (0.085), three-tap delay with specific gains, and stereo widening (6.8 ms).

### How It Runs

The TTS server (`server.py`) is a FastAPI app on port **8880** that lazily loads the Kokoro model on first request, applies DSP post-processing to the raw waveform, and returns WAV audio. The DSP parameters are loaded from the JSON file at startup.

---

## Tier-0 Migration — Orin Nano

### What Gets Deployed

`migrate-tier0-to-orin-nano.yml` is a two-host playbook that:

**On orin-nano:**
- Installs system dependencies (`ffmpeg`, `libsndfile1`, `python3-venv`, `python3-pip`, `curl`)
- Deploys STT, TTS, and RAG sidecars under `/opt/raphael-multimodal/` and `/opt/raphael-rag/`
- Enables and starts three systemd services: `raphael-stt`, `raphael-tts`, `raphael-rag`
- Verifies health endpoints on ports **8001** (STT), **8880** (TTS), and **8002** (RAG) with 10 retries at 2-second intervals

**On agx-orin:**
- Stops and disables the same three services (`raphael-stt`, `raphael-tts`, `raphael-rag`) to decommission them from the primary node

### Port Map Summary

| Service | Port | Node |
|---|---|---|
| llama-server (LLM) | 8080 | agx-orin |
| Qdrant (vector DB) | 6333 | agx-orin |
| RAG API | 8002 | agx-orin / orin-nano |
| STT | 8001 | orin-nano |
| TTS (Kokoro) | 8880 | agx-orin / orin-nano |

---

## Data Flow Overview

1. **User query** hits the RAG API (port 8002) → FastEmbed generates a 384-dim embedding → Qdrant returns relevant chunks.
2. **Context + query** sent to llama-server (port 8080) → Qwen4 generates a response.
3. **Response text** sent to TTS (port 8880) → Kokoro synthesizes speech with DSP post-processing → WAV returned.
4. **Voice input** captured by STT (port 8001) on Orin Nano → transcribed text fed back into the pipeline.

All services are systemd-managed, owned by `maynard`, and deployed idempotently via Ansible with `become: true` for system-level operations.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 19:51 UTC.*
