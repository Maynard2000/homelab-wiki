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

The service exposes an OpenAI-compatible API. The Qwen4 variant adds KV-cache quantization (`-ctk q8_0 -ctv q8_0`), memory-mapped loading (`--load-mode mmap`), lazy initialization (`--lazy-mode on`), single-slot parallelism (`--parallel 1`), and metrics collection (`--metrics`).

---

## RAG Knowledge Base — Qdrant + FastEmbed

### What Gets Installed

`deploy-orin-rag.yml` sets up the vector database and semantic search layer on the AGX Orin:

1. **Directory structure** under `/opt/raphael-rag/` with subdirectories `qdrant_storage/` and `cache/`.
2. **Qdrant** runs as a Docker container (`raphael-qdrant`) with `--restart unless-stopped`, mapping port `6333` and bind-mounting NVMe storage.
3. **Python venv** at `/opt/raphael-rag/venv` with `fastapi`, `uvicorn`, `qdrant-client`, and `fastembed`.
4. **RAG server** (`server.py`) — a FastAPI app using the `BAAI/bge-small-en-v1.5` embedding model (384-dim vectors, cosine distance) stored in a Qdrant collection called `homelab_knowledge`.

### How It Works

The server exposes:

| Endpoint | Port | Function |
|---|---|---|
| `/health` | 8002 | Health check |
| Index endpoint | 8002 | Accepts documents, chunks them (900 chars, 150 overlap), embeds via FastEmbed, upserts to Qdrant |
| Search endpoint | 8002 | Embeds query, performs cosine similarity search, returns top-K results |

Documents are chunked with overlap to preserve context across boundaries. The `reset` flag allows full collection rebuild.

---

## Text-to-Speech — Kokoro-82M

### What Gets Installed

`deploy-orin-kokoro.yml` deploys the **Kokoro-82M** ONNX text-to-speech engine on the AGX Orin:

- **Model files** downloaded from GitHub releases: `kokoro-v1.0.onnx` and `voices-v1.0.bin` into `/opt/raphael-multimodal/tts/kokoro/`.
- **Python packages** `kokoro-onnx` and `soundfile` installed into the multimodal venv.
- **DSP parameters** written to `raphael_dsp.json` — a "Great Sage Crystalline" post-processing profile with pitch lift (1.08), pre-emphasis (0.085), three-tap reverb (8.0/15.5/24.0 ms), stereo widening (6.8 ms), and an MSE loss of 0.201.

### How It Runs

The TTS server (`server.py`) is a FastAPI app on port **8880** that lazily loads the Kokoro model, synthesizes speech, applies DSP post-processing (pitch, reverb, stereo), and returns WAV audio.

---

## Tier-0 Migration — Orin Nano

### What Gets Deployed

`migrate-tier0-to-orin-nano.yml` is a two-host playbook that:

1. **On orin-nano**: Installs system dependencies (`ffmpeg`, `libsndfile1`, `python3-venv`, `curl`), then deploys three systemd services:

| Service | Port | Role |
|---|---|---|
| `raphael-stt` | 8001 | Speech-to-text |
| `raphael-tts` | 8880 | Text-to-speech |
| `raphael-rag` | 8002 | RAG indexing & search |

2. **Verifies health** by hitting `/health` on each port (10 retries, 2-second delay).
3. **On agx-orin**: Stops and disables the same three services (`raphael-stt`, `raphael-tts`, `raphael-rag`) to decommission them from the primary node.

The RAG server on Orin Nano uses the same architecture as the AGX Orin version — FastEmbed with `bge-small-en-v1.5`, Qdrant on port 6333, collection `homelab_knowledge`.

### Incremental Updates

`deploy_rag.yml` is a lightweight playbook for pushing updated `server.py` code to the Orin Nano's `/opt/raphael-rag/` directory and restarting the `raphael-rag` systemd service via a handler.

---

## Port Map Summary

| Port | Service | Node | Protocol |
|---|---|---|---|
| 8080 | llama-server (LLM inference) | agx-orin | HTTP (OpenAI-compat) |
| 6333 | Qdrant vector DB | agx-orin / orin-nano | HTTP |
| 8002 | RAG API (FastAPI) | agx-orin / orin-nano | HTTP |
| 8880 | Kokoro TTS | agx-orin / orin-nano | HTTP |
| 8001 | STT (speech-to-text) | orin-nano | HTTP |

---

## Data Flow

```
User Query → llama-server (8080) → generates response
                ↓ (RAG augmentation)
         RAG API (8002) → FastEmbed → Qdrant (6333) → top-K chunks
                ↓ (voice output)
         TTS (8880) → Kokoro-82M + DSP → WAV audio
```

The STT service (8001) on Orin Nano handles incoming voice input, converting it to text before the LLM pipeline processes it.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 12:20 PM EST.*
