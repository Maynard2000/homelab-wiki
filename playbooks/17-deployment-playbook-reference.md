# Deployment Playbook Reference

This page documents every Ansible playbook in the `homelab-iac` repository, what it installs, how each service works, and how the pieces are wired together across the Jetson nodes.

---

## Node Inventory

| Node | Role | Key Services |
|---|---|---|
| `agx-orin` (`192.168.1.128`) | Primary inference & RAG host | llama-server, Qdrant, RAG API, Kokoro TTS |
| `orin-nano` | Tier-0 sensory & voice edge | STT, TTS, RAG sidecars |

All services run as user `maynard`. All playbooks use `become: true` for privileged operations.

---

## Playbook Catalog

| Playbook | Target | Purpose |
|---|---|---|
| `deploy-orin-llm.yml` | agx-orin | Build llama.cpp, deploy Qwen2.5-32B |
| `deploy-agx-llamacpp-qwen4.yml` | agx-orin | Deploy Qwen4-35B-A3B with CUDA opts |
| `deploy-orin-rag.yml` | agx-orin | Qdrant container + FastEmbed RAG API |
| `deploy-orin-kokoro.yml` | agx-orin | Kokoro-82M ONNX TTS + DSP |
| `deploy_rag.yml` | orin-nano | Push RAG code, restart service |
| `migrate-tier0-to-orin-nano.yml` | both | Move STT/TTS/RAG to Orin Nano |

---

## LLM Inference — llama-server

### What Gets Installed

**`deploy-orin-llm.yml`** clones `llama.cpp` from GitHub, compiles it with CUDA targeting the Orin's SM 87 architecture, and downloads the **Qwen2.5-32B-Instruct Q4_K_M** GGUF model (~19.8 GB) from Hugging Face. It also creates a 16 GB NVMe swapfile at `/swapfile` for unified memory headroom.

**`deploy-agx-llamacpp-qwen4.yml`** deploys **Qwen4-35B-A3B** (UD-IQ4_XS quantization, split across two GGUF shards) with additional optimizations:

- `-ngl 99` — offload all layers to GPU
- `-ctk q8_0` / `-ctv q8_0` — quantized key/value cache tensors
- `-fa on` — flash attention enabled
- `--spec-type draft-mtp` — speculative decoding with multi-token prediction
- `-ot per_layer_token_embd=CPU` — token embedding layer pinned to CPU
- `--load-mode mmap` / `--lazy-mode on` — memory-mapped lazy loading

### Service Wiring

Both playbooks write a systemd unit at `/etc/systemd/system/llama-server.service`:

- **User:** `maynard`
- **Port:** `8080` (binds `0.0.0.0`)
- **Context:** 24576 tokens (32B) or 32768 tokens (Qwen4)
- **Restart policy:** `always`, 5-second delay
- **Dependency:** starts after `network-online.target` and `jetson-clocks.service`

The Qwen4 playbook sets `model_entry_file` to the first shard (`00001-of-00002.gguf`); llama.cpp automatically loads the second shard.

---

## RAG Stack — Qdrant + FastEmbed

### What Gets Installed

**`deploy-orin-rag.yml`** sets up a two-tier retrieval system on the AGX Orin's NVMe:

1. **Qdrant** runs as a Docker container (`raphael-qdrant`) with persistent storage mounted at `/opt/raphael-rag/qdrant_storage`. It listens on port **6333**.
2. **RAG API** is a FastAPI/Uvicorn server in a Python venv at `/opt/raphael-rag/venv`, listening on port **8002**. It uses `BAAI/bge-small-en-v1.5` (384-dim, cosine distance) via FastEmbed for on-device embedding.

### Data Flow

- Documents are indexed via `POST /index` with source, path, text, and metadata fields.
- Semantic search via `POST /search` supports filtering by source, status, project, and target hardware.
- The collection `homelab_knowledge` is auto-created on first run.
- Embedding cache lives at `/opt/raphael-rag/cache`.

---

## TTS — Kokoro-82M + DSP

### What Gets Installed

**`deploy-orin-kokoro.yml`** deploys a text-to-speech sidecar at `/opt/raphael-multimodal/tts/`:

- **Model:** Kokoro-82M ONNX (`kokoro-v1.0.onnx`) + voices bundle (`voices-v1.0.bin`)
- **DSP:** Fitted "Great Sage Crystalline" parameters in `raphael_dsp.json` (pitch lift 1.08, pre-emphasis 0.085, 3-tap reverb, stereo width 6.8 ms)
- **Dependencies:** `kokoro-onnx`, `soundfile` in the multimodal venv
- **Port:** **8880**

The server lazily loads the model on first request, applies DSP post-processing, and returns WAV audio.

---

## Port Summary

| Service | Port | Protocol |
|---|---|---|
| llama-server | 8080 | HTTP (OpenAI-compat) |
| Qdrant | 6333 | HTTP/gRPC |
| RAG API | 8002 | HTTP (FastAPI) |
| Kokoro TTS | 8880 | HTTP (FastAPI) |

---

## Deployment Order

1. `deploy-orin-llm.yml` or `deploy-agx-llamacpp-qwen4.yml` (mutually exclusive — both write the same systemd unit)
2. `deploy-orin-rag.yml` (independent, can run in parallel)
3. `deploy-orin-kokoro.yml` (independent)

All playbooks are idempotent: they check for existing artifacts (swapfile, git repo, Docker container, model files) before re-creating.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 09:14 AM EST.*
