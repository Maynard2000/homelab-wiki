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

The service exposes an OpenAI-compatible API. The Qwen4 variant adds quantized KV-cache types (`-ctk q8_0 -ctv q8_0`), mmap load mode, lazy initialization, `--parallel 1`, `--slots`, and `--metrics` for observability.

---

## RAG Stack — Qdrant + FastEmbed

### What Gets Installed

`deploy-orin-rag.yml` sets up the full retrieval-augmented generation pipeline on the AGX Orin:

1. **Directory structure** under `/opt/raphael-rag/` with subdirectories `qdrant_storage/` and `cache/`.
2. **Qdrant** vector database via Docker container (`raphael-qdrant`), mapped to port `6333`, with persistent storage volume-mounted to NVMe.
3. **Python venv** at `/opt/raphael-rag/venv` with `fastapi`, `uvicorn`, `qdrant-client`, and `fastembed`.
4. **RAG server** (`server.py`) — a FastAPI app using the `BAAI/bge-small-en-v1.5` embedding model (384-dimensional vectors, cosine distance).

### How It Works

The RAG server exposes port `8002` and provides:

- **`/health`** — health check endpoint
- **`/index`** — accepts documents, chunks them (900 chars, 150 overlap), embeds via FastEmbed, stores in Qdrant collection `homelab_knowledge`
- **`/search`** — semantic search with configurable result limit (default 5)

The collection is auto-created on startup if it doesn't exist. Documents are deduplicated by content hash.

---

## TTS — Kokoro-82M with DSP

### What Gets Installed

`deploy-orin-kokoro.yml` deploys the Kokoro-82M ONNX text-to-speech engine on the AGX Orin:

1. **Model files** downloaded from GitHub releases: `kokoro-v1.0.onnx` and `voices-v1.0.bin` into `/opt/raphael-multimodal/tts/kokoro/`.
2. **Python packages** `kokoro-onnx` and `soundfile` installed into the multimodal venv.
3. **DSP parameters** (`raphael_dsp.json`) — a "Great Sage Crystalline" post-processing profile with pitch lift (1.08), pre-emphasis, multi-tap delay, and stereo widening.

### How It Works

The TTS server (`server.py`) runs as a FastAPI app on port `8880`. It lazily loads the Kokoro model on first request, applies the fitted DSP parameters to shape the output audio (pitch, reverb taps, stereo width), and returns WAV responses.

---

## Tier-0 Migration — Orin Nano

### What Gets Deployed

`migrate-tier0-to-orin-nano.yml` is a two-host playbook that:

**On orin-nano:**
- Installs system dependencies (`python3-venv`, `ffmpeg`, `libsndfile1`, `curl`)
- Sets up `/opt/raphael-multimodal/` for TTS and `/opt/raphael-rag/` for RAG
- Deploys STT (port `8001`), TTS (port `8880`), and RAG (port `8002`) services
- Enables and starts systemd units: `raphael-stt`, `raphael-tts`, `raphael-rag`
- Verifies health endpoints with retries (10 attempts, 2-second delay)

**On agx-orin:**
- Stops and disables the same three services (`raphael-stt`, `raphael-tts`, `raphael-rag`) — gracefully handles if they don't exist (`failed_when: false`)

### Update Workflow

`deploy_rag.yml` is a lightweight patch playbook: it copies an updated `server.py` to `/opt/raphael-rag/` and triggers a handler to restart `raphael-rag.service`. This is the fast path for iterating on RAG logic without a full redeploy.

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
                                    ↓
                              FastEmbed (bge-small-en-v1.5)
                                    ↓
                              Context injected → LLM generates response
                                    ↓
                              TTS (8880) → Audio output
```

The RAG sidecar chunks and embeds documents into Qdrant. At inference time, relevant chunks are retrieved and prepended to the prompt. The TTS service converts the final response to speech with DSP shaping.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 09:12 PM EST.*
