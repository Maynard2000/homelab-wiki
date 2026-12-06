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

The service exposes an OpenAI-compatible API. The Qwen4 variant adds `--parallel 1`, `--slots`, and `--metrics` flags for observability.

---

## RAG Knowledge Base — Qdrant + FastEmbed

### What Gets Installed

`deploy-orin-rag.yml` sets up the vector database and semantic search layer on the AGX Orin:

1. **Directory structure** under `/opt/raphael-rag/` — including `qdrant_storage/` for persistent vectors and `cache/` for embedding model weights.
2. **Qdrant** runs as a Docker container (`raphael-qdrant`) with `--restart unless-stopped`, mapping port `6333` and bind-mounting NVMe storage.
3. **Python venv** at `/opt/raphael-rag/venv` with `fastapi`, `uvicorn`, `qdrant-client`, and `fastembed`.
4. **RAG server** (`server.py`) — a FastAPI app using the `BAAI/bge-small-en-v1.5` embedding model (384-dim, cosine distance) via FastEmbed, writing to Qdrant on `localhost:6333`.

### How It Works

The server exposes three endpoints on port **8002**:

| Endpoint | Method | Purpose |
|---|---|---|
| `/health` | GET | Liveness check |
| `/index` | POST | Ingest documents (chunked at 900 chars, 150 overlap) |
| `/search` | POST | Semantic search with configurable result limit |

Documents are chunked, hashed for deduplication, embedded locally, and stored in a Qdrant collection called `homelab_knowledge`.

---

## Text-to-Speech — Kokoro-82M

### What Gets Installed

`deploy-orin-kokoro.yml` deploys the **Kokoro-82M** ONNX model for local TTS on the AGX Orin:

1. **Model files** downloaded from GitHub releases (`kokoro-v1.0.onnx` + `voices-v1.0.bin`) into `/opt/raphael-multimodal/tts/kokoro/`.
2. **Python dependencies** (`kokoro-onnx`, `soundfile`) installed into the shared multimodal venv.
3. **DSP parameters** (`raphael_dsp.json`) — a "Great Sage Crystalline" post-processing profile with pitch lift (1.08), pre-emphasis, multi-tap delay, and stereo widening tuned via MSE optimization.
4. **FastAPI server** (`server.py`) that loads the model lazily, synthesizes speech, applies DSP, and returns WAV audio.

The service listens on port **8880**.

---

## Tier-0 Migration — Orin Nano

### What Gets Deployed

`migrate-tier0-to-orin-nano.yml` is a two-host playbook that:

1. **On orin-nano**: Installs system audio dependencies (`ffmpeg`, `libsndfile1`), creates the multimodal and RAG directory trees, deploys STT (port `8001`), TTS (port `8880`), and RAG (port `8002`) services, then enables and starts all three systemd units (`raphael-stt`, `raphael-tts`, `raphael-rag`).
2. **Verification**: Polls `/health` on each service (10 retries, 2-second delay) to confirm startup.
3. **On agx-orin**: Stops and disables the original `raphael-stt`, `raphael-tts`, and `raphael-rag` services (with `failed_when: false` for idempotency).

The RAG server on Orin Nano uses the same architecture as the AGX Orin version — FastEmbed + Qdrant on `localhost:6333` — but is deployed independently with its own local vector store.

### Incremental Updates

`deploy_rag.yml` is a lightweight playbook for pushing code changes to the Orin Nano RAG server. It copies an updated `server.py` to `/opt/raphael-rag/` and triggers a handler to restart `raphael-rag.service`.

---

## Port Map Summary

| Port | Service | Node | Protocol |
|---|---|---|---|
| 8080 | llama-server (LLM inference) | agx-orin | HTTP (OpenAI-compat) |
| 6333 | Qdrant vector DB | agx-orin / orin-nano | HTTP (gRPC internal) |
| 8002 | RAG API (index/search) | agx-orin / orin-nano | HTTP (FastAPI) |
| 8880 | Kokoro TTS | agx-orin / orin-nano | HTTP (FastAPI) |
| 8001 | STT (speech-to-text) | orin-nano | HTTP |

---

## Data Flow

```
User Query → llama-server (8080) → RAG API (8002) → Qdrant (6333)
                                    ↓ (context injection)
              Response ← llama-server ← augmented prompt
                                    ↓
              Audio output ← Kokoro TTS (8880)
```

The RAG sidecar enriches LLM prompts with retrieved knowledge before inference. TTS converts the final response to speech. On the Orin Nano, STT handles incoming voice input, completing the voice-to-voice loop at the edge.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 15:47 UTC.*
