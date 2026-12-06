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

The service exposes an OpenAI-compatible API. The Qwen4 variant adds `--parallel 1`, `--slots`, and `--metrics` flags, plus quantized KV-cache types (`-ctk q8_0 -ctv q8_0`) and `--load-mode mmap` / `--lazy-mode on` for memory-efficient loading.

---

## RAG Knowledge Base — Qdrant + FastEmbed

### What Gets Installed

`deploy-orin-rag.yml` sets up the retrieval-augmented generation stack on the AGX Orin:

1. **Qdrant** runs as a Docker container (`raphael-qdrant`) with its storage volume mounted at `/opt/raphael-rag/qdrant_storage` on local NVMe. It listens on port **6333**.
2. **FastEmbed** provides lightweight embedding via the `BAAI/bge-small-en-v1.5` model (384-dimensional vectors, cosine distance).
3. A **FastAPI server** (`server.py`) wraps both, installed in a Python venv at `/opt/raphael-rag/venv` with `fastapi`, `uvicorn`, `qdrant-client`, and `fastembed`.

### How It Works

The RAG server auto-creates a Qdrant collection called `homelab_knowledge` on startup. It exposes:

| Endpoint | Method | Purpose |
|---|---|---|
| `/health` | GET | Health check |
| Index endpoint | POST | Accepts documents, chunks them (900 chars, 150 overlap), embeds via FastEmbed, upserts into Qdrant |
| Search endpoint | POST | Embeds a query, performs cosine similarity search, returns top-K results |

The API listens on port **8002**. The embedding model cache lives at `/opt/raphael-rag/cache`.

---

## Text-to-Speech — Kokoro-82M

### What Gets Installed

`deploy-orin-kokoro.yml` deploys the **Kokoro-82M** ONNX text-to-speech model on the AGX Orin:

- Downloads `kokoro-v1.0.onnx` and `voices-v1.0.bin` from the `thewh1teagle/kokoro-onnx` GitHub release into `/opt/raphael-multimodal/tts/kokoro/`.
- Installs `kokoro-onnx` and `soundfile` into the multimodal venv.
- Writes a **DSP post-processing configuration** (`raphael_dsp.json`) with mathematically fitted parameters: pitch lift (1.08), pre-emphasis (0.085), three-tap reverb (8.0/15.5/24.0 ms with gains 0.315/0.2163/0.1275), stereo width (6.8 ms), and an MSE loss of 0.20101.

### How It Works

A FastAPI server at `/opt/raphael-multimodal/tts/server.py` loads the Kokoro ONNX model lazily, applies the DSP chain (pitch shifting, pre-emphasis, multi-tap reverb, stereo widening) to the raw audio output, and returns WAV responses. It listens on port **8880**.

---

## Tier-0 Migration — Orin Nano Edge Services

### What Gets Deployed

`migrate-tier0-to-orin-nano.yml` is a two-host playbook that:

1. **On orin-nano**: Installs system dependencies (`python3-venv`, `python3-pip`, `ffmpeg`, `libsndfile1`, `curl`), then deploys three services:

| Service | Systemd Unit | Port |
|---|---|---|
| Speech-to-Text | `raphael-stt` | 8001 |
| Text-to-Speech | `raphael-tts` | 8880 |
| RAG Sidecar | `raphael-rag` | 8002 |

The RAG server on Orin Nano uses the same architecture as the AGX Orin version — FastAPI + FastEmbed + Qdrant client — but connects to a local Qdrant instance on port **6333**.

2. **Health verification**: The playbook polls each service's `/health` endpoint (10 retries, 2-second delay) to confirm all three are responsive.

3. **On agx-orin**: Stops and disables the original `raphael-stt`, `raphael-tts`, and `raphael-rag` services, freeing GPU and memory resources on the primary node.

### Incremental Updates

`deploy_rag.yml` is a lightweight playbook for pushing code updates to the Orin Nano RAG server. It copies an updated `server.py` from the repo's `files/raphael-rag/` directory to `/opt/raphael-rag/server.py` and triggers a handler to restart `raphael-rag.service`.

---

## Port Map Summary

| Port | Service | Node |
|---|---|---|
| 8080 | llama-server (LLM inference) | agx-orin |
| 6333 | Qdrant vector DB | agx-orin, orin-nano |
| 8001 | STT (speech-to-text) | orin-nano |
| 8002 | RAG API | agx-orin, orin-nano |
| 8880 | TTS (text-to-speech) | agx-orin, orin-nano |

---

## Data Flow Overview

1. **Voice input** arrives at Orin Nano's STT service (port 8001), transcribed via `ffmpeg` + Python audio libraries.
2. **Transcribed text** is sent to the RAG sidecar (port 8002) for semantic search against the `homelab_knowledge` collection in Qdrant.
3. **Retrieved context** is passed to the LLM on AGX Orin (port 8080) for generation.
4. **Generated response** is sent to the TTS service (port 8880) on Orin Nano, which synthesizes speech using Kokoro-82M with DSP post-processing and returns audio.

This architecture keeps latency-sensitive sensory/voice workloads on the edge (Orin Nano) while concentrating heavy GPU inference on the AGX Orin.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 14:08 UTC.*
