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
- `-ot per_layer_token_embd=CPU` — token embedding layer offloaded to CPU

### Ports & Systemd

Both playbooks write `/etc/systemd/system/llama-server.service` and bind to `0.0.0.0:8080`. The unit runs as `maynard`, depends on `network-online.target` and `jetson-clocks.service`, and restarts automatically on failure (`Restart=always`, `RestartSec=5`).

| Service | Port | Context Size |
|---|---|---|
| llama-server (32B) | 8080 | 24576 |
| llama-server (Qwen4) | 8080 | 32768 |

> **Note:** Only one llama-server unit can bind port 8080 at a time. Switching models requires stopping one and starting the other.

---

## RAG Knowledge Base — Qdrant + FastEmbed API

### What Gets Installed

**`deploy-orin-rag.yml`** sets up a two-component retrieval pipeline:

1. **Qdrant** — runs as a Docker container (`raphael-qdrant`) with NVMe-backed storage at `/opt/raphael-rag/qdrant_storage`. Exposed on port **6333**.
2. **RAG API** — a FastAPI/Uvicorn server in a Python venv at `/opt/raphael-rag/venv`. Uses `BAAI/bge-small-en-v1.5` (384-dim, cosine distance) via FastEmbed for embeddings. Listens on port **8002**.

The API auto-creates a `homelab_knowledge` collection on first boot. It supports document indexing (`/index`), semantic search (`/search`), and thread lifecycle management.

### Data Flow

```
Document → FastEmbed (384-dim) → Qdrant upsert
Query → FastEmbed → Qdrant cosine search → ranked results
```

---

## Text-to-Speech — Kokoro-82M

### What Gets Installed

**`deploy-orin-kokoro.yml`** deploys a FastAPI TTS sidecar at `/opt/raphael-multimodal/tts/server.py` using:

- **Kokoro-82M ONNX** model (`kokoro-v1.0.onnx`) + voices bundle (`voices-v1.0.bin`)
- **Fitted Great Sage DSP** parameters (`raphael_dsp.json`) — pitch lift 1.08, pre-emphasis 0.085, 3-tap reverb, stereo widening at 6.8 ms

Runs in the multimodal venv at `/opt/raphael-multimodal/venv` with `kokoro-onnx` and `soundfile` installed.

| Service | Port | Framework |
|---|---|---|
| Kokoro TTS | 8880 | FastAPI |

---

## Port Summary

| Service | Port | Protocol |
|---|---|---|
| llama-server | 8080 | HTTP (OpenAI-compat) |
| Qdrant | 6333 | HTTP/gRPC |
| RAG API | 8002 | HTTP |
| Kokoro TTS | 8880 | HTTP |

All services bind on `agx-orin` (`192.168.1.128`) and are accessible on the local network.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 06:35 PM EST.*
