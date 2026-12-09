# Deployment Playbook Reference

This page documents every Ansible playbook in the `homelab-iac` repository, what it installs, how each service works, and how the pieces are wired together across the Jetson nodes.

---

## Node Inventory

| Node | Role | Key Services |
|---|---|---|
| `agx-orin` (`192.168.1.128`) | Primary inference & RAG host | llama-server, Qdrant, RAG API, Kokoro TTS |

All services run as user `maynard`. All playbooks use `become: true` for privileged operations.

---

## Playbook Catalog

| Playbook | Target | Purpose |
|---|---|---|
| `deploy-orin-llm.yml` | agx-orin | Build llama.cpp, deploy Qwen2.5-32B |
| `deploy-agx-llamacpp-qwen4.yml` | agx-orin | Deploy Qwen4-35B-A3B with CUDA opts |
| `deploy-orin-rag.yml` | agx-orin | Qdrant container + FastEmbed RAG API |
| `deploy-orin-kokoro.yml` | agx-orin | Kokoro-82M ONNX TTS + DSP |

---

## LLM Inference — llama-server

### What Gets Installed

**`deploy-orin-llm.yml`** clones `llama.cpp` from GitHub, compiles it with CUDA targeting the Orin's SM 87 architecture (`-DCMAKE_CUDA_ARCHITECTURES=87`), and downloads the **Qwen2.5-32B-Instruct Q4_K_M** GGUF model (~19.8 GB) from Hugging Face. It also creates a 16 GB NVMe swapfile at `/swapfile` for unified memory headroom.

**`deploy-agx-llamacpp-qwen4.yml`** deploys **Qwen4-35B-A3B** (UD-IQ4_XS quantization, split across two GGUF shards) with additional optimizations:

- `-ngl 99` — offload all layers to GPU
- `-ctk q8_0` / `-ctv q8_0` — quantized key/value cache tensors
- `-fa on` — flash attention enabled
- `--spec-type draft-mtp` — speculative decoding with multi-token prediction
- `-ot per_layer_token_embd=CPU` — token embedding layer offloaded to CPU

### Ports & Systemd

Both playbooks write `/etc/systemd/system/llama-server.service` and bind to `0.0.0.0:8080`.

| Setting | 32B Playbook | Qwen4 Playbook |
|---|---|---|
| Context size | 24576 | 32768 |
| Model path | `/opt/models/Qwen2.5-32B…` | `/opt/models/UD-IQ4_XS/…` |
| Restart policy | `always` / 5s | `always` / 5s |

The service unit depends on `network-online.target` and `jetson-clocks.service`, ensuring GPU clocks are pinned before inference starts.

---

## RAG Knowledge Base — Qdrant + FastEmbed API

### What Gets Installed

**`deploy-orin-rag.yml`** sets up a two-part retrieval stack:

1. **Qdrant** runs as a Docker container (`raphael-qdrant`) with NVMe-backed storage mounted at `/opt/raphael-rag/qdrant_storage`. It listens on port **6333**.
2. **RAG API** is a FastAPI/Uvicorn server using `fastembed` with the `BAAI/bge-small-en-v1.5` model (384-dim vectors, cosine distance). It listens on port **8002**.

### Data Flow

- Documents are indexed via `POST /index` — text is chunked, embedded locally, and upserted into the `homelab_knowledge` collection.
- Semantic search via `POST /search` — query is embedded, top-K vectors retrieved from Qdrant, results returned with source metadata.
- Thread lifecycle tracking via `POST /thread-status` — threads can be marked active, completed, or deprecated with a reason string.

### Directory Layout

- `/opt/raphael-rag/` — project root
- `/opt/raphael-rag/qdrant_storage/` — persistent vector data
- `/opt/raphael-rag/cache/` — FastEmbed model cache
- `/opt/raphael-rag/venv/` — Python virtualenv

---

## Text-to-Speech — Kokoro-82M + DSP

### What Gets Installed

**`deploy-orin-kokoro.yml`** deploys a FastAPI TTS sidecar using the **Kokoro-82M** ONNX model with a custom "Great Sage Crystalline DSP" post-processing chain.

### Components

- **Model**: `kokoro-v1.0.onnx` + `voices-v1.0.bin` downloaded from GitHub releases
- **DSP parameters** (`raphael_dsp.json`): pitch lift 1.08, pre-emphasis 0.085, three-tap reverb (8/15.5/24 ms), stereo widening 6.8 ms
- **Server**: FastAPI app at `/opt/raphael-multimodal/tts/server.py`, port **8880**
- **Dependencies**: `kokoro-onnx`, `soundfile` installed into `/opt/raphael-multimodal/venv`

### Audio Pipeline

Text input → Kokoro ONNX inference → raw waveform → DSP (pitch shift, pre-emphasis, reverb taps, stereo) → WAV response.

---

## Service Port Summary

| Service | Port | Protocol |
|---|---|---|
| llama-server | 8080 | HTTP (OpenAI-compat) |
| Qdrant | 6333 | HTTP/gRPC |
| RAG API | 8002 | HTTP |
| Kokoro TTS | 8880 | HTTP |

All services bind `0.0.0.0` on `agx-orin` (`192.168.1.128`), making them reachable across the local network. The orchestrator connects to these endpoints for inference, retrieval, and voice synthesis during conversation threads.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 03:26 PM EST.*
