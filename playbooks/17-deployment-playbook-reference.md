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

`deploy-orin-rag.yml` sets up the vector database and embedding server on the AGX Orin:

1. **Directory structure** at `/opt/raphael-rag/` with subdirectories `qdrant_storage/` and `cache/`.
2. **Qdrant** runs as a Docker container (`raphael-qdrant`) with `--restart unless-stopped`, mapping port `6333` and bind-mounting NVMe storage.
3. **Python venv** at `/opt/raphael-rag/venv` with `fastapi`, `uvicorn`, `qdrant-client`, and `fastembed`.
4. **RAG server** (`server.py`) — a FastAPI app that uses the `BAAI/bge-small-en-v1.5` model (384-dim, cosine distance) via FastEmbed to embed and retrieve documents from a Qdrant collection called `homelab_knowledge`.

### How It Works

The server exposes:

| Endpoint | Port | Function |
|---|---|---|
| `/health` | 8002 | Health check |
| Index endpoint | 8002 | Accepts `DocItem` list, chunks text (900 chars, 150 overlap), embeds, upserts to Qdrant |
| Search endpoint | 8002 | Semantic search with configurable `limit` |

The collection is auto-created on startup if it doesn't exist.

---

## Text-to-Speech — Kokoro-82M

### What Gets Installed

`deploy-orin-kokoro.yml` deploys a lightweight ONNX-based TTS engine:

1. **Model files** — `kokoro-v1.0.onnx` and `voices-v1.0.bin` downloaded from GitHub releases into `/opt/raphael-multimodal/tts/kokoro/`.
2. **Python dependencies** — `kokoro-onnx` and `soundfile` installed into the shared multimodal venv.
3. **DSP configuration** — `raphael_dsp.json` with mathematically fitted parameters (pitch lift 1.08, pre-emphasis 0.085, three-tap delay with specific gains, stereo width 6.8ms, MSE loss 0.20101).
4. **Server** — A FastAPI app at `/opt/raphael-multimodal/tts/server.py` serving on port `8880`.

The DSP post-processing gives the voice a distinctive character tuned via least-squares optimization against a target profile.

---

## Tier-0 Migration — Orin Nano

### What Gets Deployed

`migrate-tier0-to-orin-nano.yml` is a two-host playbook that:

**On orin-nano:**
- Installs system dependencies (`python3-venv`, `ffmpeg`, `libsndfile1`, `curl`)
- Sets up STT on port `8001`, TTS on port `8880`, RAG on port `8002` (with Qdrant on `6333`)
- Writes the RAG server with identical logic to the AGX Orin version (FastEmbed + Qdrant, `homelab_knowledge` collection)
- Enables and starts three systemd services: `raphael-stt`, `raphael-tts`, `raphael-rag`
- Verifies health endpoints with retries (10 attempts, 2-second delay)

**On agx-orin:**
- Stops and disables `raphael-stt`, `raphael-tts`, `raphael-rag` (with `failed_when: false` for idempotency)

### Incremental Updates

`deploy_rag.yml` is a lightweight playbook for pushing code changes to the Orin Nano's RAG server. It copies an updated `server.py` to `/opt/raphael-rag/` and triggers a handler to restart `raphael-rag.service`.

---

## Port Map Summary

| Service | Port | Host |
|---|---|---|
| llama-server (LLM) | 8080 | agx-orin |
| Qdrant (vector DB) | 6333 | agx-orin, orin-nano |
| RAG API | 8002 | agx-orin, orin-nano |
| STT | 8001 | orin-nano |
| TTS (Kokoro) | 8880 | agx-orin, orin-nano |

---

## Data Flow

```
User Query → llama-server (8080) → RAG API (8002) → Qdrant (6333)
                                    ↓ (context retrieval)
                              llama-server generates response
                                    ↓
                              TTS (8880) → Audio output
```

The RAG sidecar chunks documents at 900 characters with 150-character overlap, embeds them using `bge-small-en-v1.5` (384 dimensions), and stores vectors in Qdrant with cosine similarity. At query time, the search endpoint returns the top-k most relevant chunks for injection into the LLM context window.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 11:10 PM EST.*
