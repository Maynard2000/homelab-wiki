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

The service exposes an OpenAI-compatible API on port **8080**.

---

## RAG (Retrieval-Augmented Generation)

### What Gets Installed

`deploy-orin-rag.yml` sets up the full RAG stack on the AGX Orin:

1. **Qdrant** — runs as a Docker container (`raphael-qdrant`) with storage mounted at `/opt/raphael-rag/qdrant_storage` on local NVMe. Exposed on port **6333**.
2. **RAG API server** — a FastAPI app at `/opt/raphael-rag/server.py` running in a Python venv. Uses **FastEmbed** with the `BAAI/bge-small-en-v1.5` model (384-dimensional vectors, cosine distance).

### How It Works

The server creates a Qdrant collection called `homelab_knowledge` on startup. It exposes:

| Endpoint | Port | Function |
|---|---|---|
| `/health` | 8002 | Health check |
| `/index` | 8002 | Accepts documents, chunks them (900 chars, 150 overlap), embeds, and upserts to Qdrant |
| `/search` | 8002 | Semantic search — embeds query, retrieves top-k similar chunks |

The `deploy_rag.yml` playbook handles incremental updates: it copies a new `server.py` to `/opt/raphael-rag/` and triggers a systemd restart via a handler.

---

## TTS — Kokoro-82M

### What Gets Installed

`deploy-orin-kokoro.yml` deploys the **Kokoro-82M** ONNX text-to-speech model on the AGX Orin:

- Model files (`kokoro-v1.0.onnx`, `voices-v1.0.bin`) downloaded from GitHub releases into `/opt/raphael-multimodal/tts/kokoro/`.
- Python packages `kokoro-onnx` and `soundfile` installed in the shared multimodal venv at `/opt/raphael-multimodal/venv`.
- A custom DSP configuration (`raphael_dsp.json`) with mathematically fitted parameters: pitch lift 1.08, pre-emphasis 0.085, three-tap delay with specific gains, and stereo width of 6.8 ms.

### How It Runs

The TTS server (`/opt/raphael-multimodal/tts/server.py`) is a FastAPI app on port **8880**. It lazily loads the Kokoro model on first request, applies the DSP post-processing chain, and returns WAV audio.

---

## Tier-0 Migration to Orin Nano

The `migrate-tier0-to-orin-nano.yml` playbook performs a two-phase operation:

### Phase 1 — Deploy to Orin Nano

Installs system dependencies (`ffmpeg`, `libsndfile1`, `python3-venv`, `python3-pip`, `curl`), then deploys STT (port **8001**), TTS (port **8880**), and RAG (port **8002**) services under `/opt/raphael-multimodal/` and `/opt/raphael-rag/`. Each service is enabled and started via systemd. Health endpoints are verified with 10 retries at 2-second intervals.

### Phase 2 — Decommission from AGX Orin

Stops and disables the same three services (`raphael-stt`, `raphael-tts`, `raphael-rag`) on the AGX Orin. Uses `failed_when: false` to tolerate services that may not exist.

---

## Port Map Summary

| Port | Service | Host |
|---|---|---|
| 8080 | llama-server (LLM inference) | agx-orin |
| 6333 | Qdrant vector DB | agx-orin |
| 8002 | RAG API | agx-orin → orin-nano |
| 8880 | Kokoro TTS | agx-orin → orin-nano |
| 8001 | STT (speech-to-text) | orin-nano |

---

## Data Flow

```
User Query → llama-server (:8080)
                ↓ (context injection)
            RAG API (:8002) → Qdrant (:6333)
                ↓ (semantic search results)
            llama-server generates response
                ↓ (if voice output)
            TTS (:8880) → WAV audio
```

The RAG server chunks and embeds documents into Qdrant. At query time, the LLM pipeline retrieves relevant chunks and injects them into the prompt context before generation.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 13:59 UTC.*
