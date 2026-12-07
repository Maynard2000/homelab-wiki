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

The service exposes an OpenAI-compatible API. The Qwen4 variant adds KV-cache quantization (`-ctk q8_0 -ctv q8_0`), memory-mapped loading (`--load-mode mmap`), lazy mode, and metrics collection (`--metrics`).

---

## RAG Knowledge Base — Qdrant + FastEmbed

### What Gets Installed

`deploy-orin-rag.yml` sets up the vector database and semantic search layer on the AGX Orin:

1. **Qdrant** runs as a Docker container (`raphael-qdrant`) with persistent storage mounted at `/opt/raphael-rag/qdrant_storage`. It listens on port **6333**.
2. **FastEmbed RAG server** — a Python FastAPI app at `/opt/raphael-rag/server.py` running in a dedicated venv. It uses the `BAAI/bge-small-en-v1.5` embedding model (384-dimensional vectors, cosine distance) via the `fastembed` library.

### How It Works

The server auto-creates a collection called `homelab_knowledge` on startup. It exposes:

| Endpoint | Port | Function |
|---|---|---|
| `/health` | 8002 | Health check |
| Index endpoint | 8002 | Accepts documents, chunks them (900 chars, 150 overlap), embeds via FastEmbed, stores in Qdrant |
| Search endpoint | 8002 | Semantic search over indexed documents |

The FastEmbed model cache lives at `/opt/raphael-rag/cache`. The server connects to Qdrant at `http://localhost:6333`.

---

## Text-to-Speech — Kokoro-82M

### What Gets Installed

`deploy-orin-kokoro.yml` deploys the **Kokoro-82M** ONNX text-to-speech engine on the AGX Orin:

- **Model files**: `kokoro-v1.0.onnx` and `voices-v1.0.bin` downloaded from the `thewh1teagle/kokoro-onnx` GitHub releases into `/opt/raphael-multimodal/tts/kokoro/`.
- **Python packages**: `kokoro-onnx` and `soundfile` installed into the multimodal venv.
- **DSP configuration**: A `raphael_dsp.json` file with mathematically fitted "Great Sage Crystalline DSP" parameters (pitch lift 1.08, pre-emphasis 0.085, three-tap delay with specific gains, stereo width 6.8ms).

### How It Runs

The TTS server (`/opt/raphael-multimodal/tts/server.py`) is a FastAPI app that loads the Kokoro ONNX model and applies the DSP post-processing chain to produce shaped audio output. It listens on port **8880**.

---

## Tier-0 Migration — Orin Nano

### What Gets Deployed

`migrate-tier0-to-orin-nano.yml` is a two-host playbook that moves sensory/voice services off the AGX Orin onto the Orin Nano:

**On orin-nano:**
- Installs system dependencies: `python3-venv`, `python3-pip`, `ffmpeg`, `libsndfile1`, `curl`
- Deploys STT (port **8001**), TTS (port **8880**), and RAG (port **8002**, Qdrant on **6333**) sidecars
- Writes a RAG server using the same FastEmbed + Qdrant pattern as the AGX Orin version
- Enables and starts three systemd services: `raphael-stt`, `raphael-tts`, `raphael-rag`
- Verifies health endpoints with retries (10 attempts, 2-second delay)

**On agx-orin:**
- Stops and disables `raphael-stt`, `raphael-tts`, and `raphael-rag` (with `failed_when: false` for idempotency)

### Incremental Updates

`deploy_rag.yml` is a lightweight playbook for pushing updated `server.py` code to the Orin Nano's `/opt/raphael-rag/` directory and restarting the `raphael-rag` service via a handler.

---

## Port Map Summary

| Port | Service | Host |
|---|---|---|
| 8080 | llama-server (LLM inference) | agx-orin |
| 6333 | Qdrant vector DB | agx-orin, orin-nano |
| 8001 | STT sidecar | orin-nano |
| 8002 | RAG API (FastEmbed) | agx-orin, orin-nano |
| 8880 | TTS (Kokoro) | agx-orin, orin-nano |

---

## Data Flow

1. **User query** → hits llama-server on port 8080 (AGX Orin)
2. **RAG augmentation** → RAG API on port 8002 embeds the query via FastEmbed, searches Qdrant (port 6333) for relevant chunks, returns context
3. **Response generation** → llama-server produces text using the augmented prompt
4. **Voice output** → TTS sidecar (port 8880) synthesizes speech via Kokoro-82M with DSP shaping
5. **Voice input** → STT sidecar (port 8001) on Orin Nano transcribes audio to text for the pipeline

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 07:54 AM EST.*
