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

The service exposes an OpenAI-compatible API. The Qwen4 variant adds quantized KV-cache (`-ctk q8_0 -ctv q8_0`), memory-mapped loading (`--load-mode mmap`), lazy initialization (`--lazy-mode on`), single-slot parallelism (`--parallel 1`), and metrics collection (`--metrics`).

---

## RAG Stack — Qdrant + FastEmbed

### What Gets Installed

`deploy-orin-rag.yml` sets up the retrieval-augmented generation pipeline on the AGX Orin:

1. **Directory structure** under `/opt/raphael-rag/` with subdirectories `qdrant_storage/` and `cache/`.
2. **Qdrant** vector database via Docker container (`raphael-qdrant`), mapped to port `6333`, with persistent storage volume-mounted to NVMe.
3. **Python venv** at `/opt/raphael-rag/venv` with `fastapi`, `uvicorn`, `qdrant-client`, and `fastembed`.
4. **RAG server** (`server.py`) — a FastAPI app on port `8002`.

### How It Works

The RAG server uses the **BAAI/bge-small-en-v1.5** embedding model (384-dimensional vectors, cosine distance) via FastEmbed. On startup it ensures a Qdrant collection called `homelab_knowledge` exists. It exposes:

- **`POST /index`** — accepts documents, chunks them (900 chars, 150 overlap), embeds, and upserts into Qdrant.
- **`GET /health`** — health check endpoint.

The `deploy_rag.yml` playbook handles incremental updates to the Orin Nano's copy: it copies a new `server.py` and triggers a systemd restart via handler.

---

## TTS — Kokoro-82M with DSP

### What Gets Installed

`deploy-orin-kokoro.yml` deploys the Kokoro-82M ONNX text-to-speech engine on the AGX Orin:

1. **Model files** downloaded from GitHub releases: `kokoro-v1.0.onnx` and `voices-v1.0.bin` into `/opt/raphael-multimodal/tts/kokoro/`.
2. **Python packages** `kokoro-onnx` and `soundfile` installed into the multimodal venv.
3. **DSP parameters** (`raphael_dsp.json`) — a "Great Sage Crystalline" post-processing profile with pitch lift (1.08), pre-emphasis, multi-tap delay, and stereo widening.
4. **FastAPI server** at `/opt/raphael-multimodal/tts/server.py` on port `8880`.

The server lazily loads the Kokoro model on first request, applies DSP post-processing (pitch shifting, comb filtering, stereo width), and returns WAV audio.

---

## Tier-0 Migration — Orin Nano

### What Gets Deployed

`migrate-tier0-to-orin-nano.yml` is a two-host playbook that:

**On orin-nano:**
- Installs system dependencies (`ffmpeg`, `libsndfile1`, `python3-venv`, `python3-pip`, `curl`).
- Sets up `/opt/raphael-multimodal/` (TTS/Kokoro) and `/opt/raphael-rag/` (RAG sidecar).
- Writes the RAG server with the same FastEmbed + Qdrant architecture.
- Enables and starts three systemd services: `raphael-stt`, `raphael-tts`, `raphael-rag`.
- Verifies health endpoints on ports `8001` (STT), `8880` (TTS), and `8002` (RAG) with retries.

**On agx-orin:**
- Stops and disables the same three services (`raphael-stt`, `raphael-tts`, `raphael-rag`) to decommission them from the primary node.

---

## Port Map

| Port | Service | Node |
|---|---|---|
| 8080 | llama-server (LLM inference) | agx-orin |
| 6333 | Qdrant vector DB | agx-orin, orin-nano |
| 8001 | STT (speech-to-text) | orin-nano |
| 8002 | RAG API | agx-orin, orin-nano |
| 8880 | TTS (Kokoro) | agx-orin, orin-nano |

---

## Data Flow Summary

1. **User query** → RAG API (port 8002) retrieves relevant context from Qdrant via semantic search.
2. **Context + query** → llama-server (port 8080) generates a response.
3. **Response text** → TTS service (port 8880) synthesizes audio with DSP post-processing.
4. **Voice input** → STT service (port 8001) transcribes back to text, closing the loop.

The migration playbook shifts steps 1–4 to the Orin Nano for lower-latency edge processing, while the AGX Orin retains the heavyweight LLM inference workload.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 21:49 UTC.*
