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

The service exposes an OpenAI-compatible API. The Qwen4 variant adds quantized KV-cache (`-ctk q8_0 -ctv q8_0`), mmap loading, lazy mode, and `--parallel 1 --slots --metrics` for single-slot throughput tracking.

---

## RAG Stack — Qdrant + FastEmbed

### What Gets Installed

`deploy-orin-rag.yml` sets up the full retrieval-augmented generation pipeline on the AGX Orin:

1. **Directory structure** under `/opt/raphael-rag/` with subdirectories `qdrant_storage/` and `cache/`.
2. **Qdrant** vector database via Docker container (`raphael-qdrant`), mapped to port `6333`, with persistent storage bind-mounted to NVMe.
3. **Python venv** with `fastapi`, `uvicorn`, `qdrant-client`, and `fastembed`.
4. **RAG server** (`server.py`) — a FastAPI app using the `BAAI/bge-small-en-v1.5` embedding model (384-dim vectors, cosine distance) to index and semantically search documents in the `homelab_knowledge` collection.

### How It Works

The server chunks incoming text (900 chars, 150 overlap), embeds chunks via FastEmbed, and upserts them into Qdrant with SHA-256 content hashes as point IDs (deduplication). Search queries are embedded and matched via cosine similarity. The API listens on port **8002**.

---

## TTS — Kokoro-82M with DSP

### What Gets Installed

`deploy-orin-kokoro.yml` deploys the **Kokoro-82M** ONNX text-to-speech model on the AGX Orin:

- Model files (`kokoro-v1.0.onnx`, `voices-v1.0.bin`) downloaded from GitHub releases into `/opt/raphael-multimodal/tts/kokoro/`.
- `kokoro-onnx` and `soundfile` installed in the multimodal venv.
- A **fitted DSP profile** (`raphael_dsp.json`) with pitch lift (1.08), pre-emphasis, three-tap reverb, and stereo widening parameters.

### How It Works

The TTS server (`server.py`) is a FastAPI app that lazily loads the Kokoro model on first request, synthesizes speech, applies the DSP post-processing chain, and returns WAV audio. It listens on port **8880**.

---

## Tier-0 Migration — Orin Nano

### What Gets Deployed

`migrate-tier0-to-orin-nano.yml` is a two-host playbook that:

1. **On orin-nano**: Installs system dependencies (`ffmpeg`, `libsndfile1`, `python3-venv`, `curl`), deploys STT (port `8001`), TTS (port `8880`), and RAG (port `8002`) services with their own systemd units (`raphael-stt`, `raphael-tts`, `raphael-rag`). The RAG server on Orin Nano mirrors the AGX Orin version — same FastEmbed model, same Qdrant client, same collection name.

2. **Verification**: Polls `/health` endpoints on all three services (10 retries, 2-second delay) to confirm startup.

3. **On agx-orin**: Stops and disables the original `raphael-stt`, `raphael-tts`, and `raphael-rag` systemd units (with `failed_when: false` for idempotency).

### Incremental Updates

`deploy_rag.yml` is a lightweight playbook for pushing updated `server.py` code to the Orin Nano's `/opt/raphael-rag/` directory and restarting the `raphael-rag` service via a handler.

---

## Port Map Summary

| Service | Port | Host |
|---|---|---|
| llama-server (LLM inference) | 8080 | agx-orin |
| Qdrant (vector DB) | 6333 | agx-orin |
| RAG API | 8002 | agx-orin → migrated to orin-nano |
| Kokoro TTS | 8880 | agx-orin → migrated to orin-nano |
| STT | 8001 | orin-nano |

---

## Data Flow

```
User Query → llama-server (8080) → RAG API (8002) → Qdrant (6333)
                                    ↓ (context retrieval)
              llama-server generates response
                                    ↓
              TTS (8880) synthesizes audio → User hears response
```

The RAG sidecar sits between the LLM and the vector store, providing semantic search over indexed homelab knowledge. The migration playbook shifted this sensory/voice pipeline to the Orin Nano to free AGX Orin resources for heavier inference workloads.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 17:46 UTC.*
