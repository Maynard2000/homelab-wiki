# Deployment Playbook Reference

This page documents every Ansible playbook in the `homelab-iac` repository, what it installs, how each service works, and how the pieces are wired together on the Jetson AGX Orin node.

---

## Node Inventory

| Node | Role | Key Services |
|---|---|---|
| `agx-orin` (`192.168.1.128`) | Primary inference & RAG host | llama-server, Qdrant, RAG API, Kokoro TTS |

**Hardware:** NVIDIA Jetson AGX Orin Developer Kit · aarch64 · 30 GB RAM · Orin nvgpu · Ubuntu 22.04.5 · Docker enabled.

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
- `-ot per_layer_token_embd=CPU` — token embedding offloaded to CPU

### Service Configuration

Both playbooks write a systemd unit at `/etc/systemd/system/llama-server.service`:

- **User:** `maynard`
- **Port:** `8080` (bind `0.0.0.0`)
- **Context:** 24576 tokens (32B) or 32768 tokens (Qwen4)
- **Restart policy:** `always`, 5-second delay
- **Dependencies:** `network-online.target`, `jetson-clocks.service`

The Qwen4 variant adds `--load-mode mmap`, `--lazy-mode on`, `--parallel 1`, `--slots`, and `--metrics` for production observability.

---

## RAG Knowledge Base — Qdrant + FastEmbed

### What Gets Installed

**`deploy-orin-rag.yml`** sets up a two-component retrieval system:

1. **Qdrant** — runs as a Docker container (`raphael-qdrant`) with persistent storage at `/opt/raphael-rag/qdrant_storage`, exposed on port `6333`.
2. **RAG API** — a FastAPI server using `fastembed` (BAAI/bge-small-en-v1.5, 384-dim vectors) for embedding and `qdrant-client` for vector search, listening on port `8002`.

### Data Flow

- Documents are indexed via `POST /index` with source, path, text, and metadata fields.
- Semantic search via `POST /search` accepts a query string, optional filters (source, status, project, target_hw), and returns ranked results.
- The collection `homelab_knowledge` is auto-created on first run with cosine distance.
- Embedding cache stored at `/opt/raphael-rag/cache`.

---

## Text-to-Speech — Kokoro-82M

### What Gets Installed

**`deploy-orin-kokoro.yml`** deploys a FastAPI TTS sidecar at `/opt/raphael-multimodal/tts/`:

- **Model:** Kokoro-82M ONNX (`kokoro-v1.0.onnx`) with voices bundle (`voices-v1.0.bin`)
- **DSP:** Fitted "Great Sage Crystalline" parameters in `raphael_dsp.json` (pitch lift 1.08, pre-emphasis 0.085, 3-tap reverb)
- **Port:** `8880`
- **Dependencies:** `kokoro-onnx`, `soundfile`, FastAPI, NumPy in a shared venv at `/opt/raphael-multimodal/venv`

The server lazily loads the model on first request and applies DSP post-processing before returning WAV audio.

---

## Port Summary

| Service | Port | Protocol |
|---|---|---|
| llama-server | 8080 | HTTP (OpenAI-compat) |
| Qdrant | 6333 | HTTP/gRPC |
| RAG API | 8002 | HTTP |
| Kokoro TTS | 8880 | HTTP |

All services bind `0.0.0.0` on the AGX Orin, accessible at `192.168.1.128`.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 10:20 PM EST.*
