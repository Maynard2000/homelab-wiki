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

The service exposes an OpenAI-compatible API on port 8080. The Qwen4 variant adds `--parallel 1`, `--slots`, and `--metrics` flags for observability.

---

## RAG Knowledge Base — Qdrant + FastEmbed

### What Gets Installed

`deploy-orin-rag.yml` sets up the vector database and embedding server on the AGX Orin:

1. **Directory structure** at `/opt/raphael-rag/` with subdirectories `qdrant_storage/` and `cache/`.
2. **Qdrant** runs as a Docker container (`raphael-qdrant`) with `--restart unless-stopped`, mapping port `6333` and persisting data to the NVMe-backed volume.
3. **Python venv** at `/opt/raphael-rag/venv` with `fastapi`, `uvicorn`, `qdrant-client`, and `fastembed`.
4. **RAG server** (`server.py`) — a FastAPI app using the `BAAI/bge-small-en-v1.5` embedding model (384-dim vectors, cosine distance) stored in a Qdrant collection called `homelab_knowledge`.

### How It Works

The RAG server exposes two main endpoints:

| Endpoint | Function |
|---|---|
| `POST /index` | Accepts documents, chunks them (900 chars, 150 overlap), embeds via FastEmbed, upserts into Qdrant |
| `POST /search` | Embeds a query, performs cosine similarity search, returns top-k results |
| `GET /health` | Reports Qdrant connectivity and collection status |

The server listens on port **8002** and connects to Qdrant at `localhost:6333`.

---

## Text-to-Speech — Kokoro-82M

### What Gets Installed

`deploy-orin-kokoro.yml` deploys the **Kokoro-82M** ONNX TTS model on the AGX Orin:

1. **Model files** downloaded to `/opt/raphael-multimodal/tts/kokoro/`: `kokoro-v1.0.onnx` and `voices-v1.0.bin`.
2. **Python dependencies** (`kokoro-onnx`, `soundfile`) installed into the shared multimodal venv.
3. **DSP parameters** written to `raphael_dsp.json` — a "Great Sage Crystalline" post-processing profile with pitch lift (1.08), pre-emphasis, multi-tap delay gains, and stereo widening.

### How It Works

The TTS server (`server.py`) is a FastAPI app that:
- Loads the Kokoro ONNX model at startup
- Applies DSP post-processing (pitch shifting, reverb taps, stereo widening) to raw audio output
- Serves synthesis requests on port **8880**

---

## Tier-0 Migration — Orin Nano Sidecars

### What Gets Deployed

`migrate-tier0-to-orin-nano.yml` is a two-host playbook that:

**On orin-nano:**
- Installs system dependencies (`ffmpeg`, `libsndfile1`, `python3-venv`, `curl`)
- Deploys STT, TTS, and RAG services with systemd units: `raphael-stt`, `raphael-tts`, `raphael-rag`
- Ports: STT `8001`, TTS `8880`, RAG API `8002`, Qdrant `6333`
- Verifies health endpoints with retries (10 attempts, 2-second delay)

**On agx-orin:**
- Stops and disables the same three services (`raphael-stt`, `raphael-tts`, `raphael-rag`) to decommission them from the primary node

### Incremental Updates

`deploy_rag.yml` is a lightweight playbook for pushing updated `server.py` code to the Orin Nano's `/opt/raphael-rag/` directory and restarting the `raphael-rag` systemd service via a handler.

---

## Port Map Summary

| Port | Service | Node |
|---|---|---|
| 8080 | llama-server (LLM inference) | agx-orin |
| 6333 | Qdrant vector DB | agx-orin |
| 8002 | RAG API (FastEmbed + Qdrant) | agx-orin → migrated to orin-nano |
| 8880 | Kokoro TTS | agx-orin → migrated to orin-nano |
| 8001 | STT (speech-to-text) | orin-nano |

---

## Data Flow

```
User Query → llama-server (8080) → RAG API (8002) → Qdrant (6333)
                                    ↓
                            FastEmbed (bge-small-en-v1.5)
                                    ↓
                            Context-augmented response
                                    ↓
                            Kokoro TTS (8880) → Audio output
```

The Orin Nano handles the sensory edge (STT input, TTS output) while the AGX Orin provides the heavy inference and knowledge retrieval.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 10:12 AM EST.*
