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
- `-ot per_layer_token_embd=CPU` — token embedding layer offloaded to CPU RAM

### Service Wiring

Both playbooks install a **systemd unit** at `/etc/systemd/system/llama-server.service`:

- **User/Group:** `maynard`
- **Working directory:** `/opt/llama.cpp`
- **Environment:** CUDA paths set via `PATH` and `LD_LIBRARY_PATH`
- **Dependencies:** `network-online.target`, `jetson-clocks.service`
- **Restart policy:** `always`, 5-second delay
- **Port:** `8080` (binds `0.0.0.0`)
- **Context size:** 24576 tokens (32B) / 32768 tokens (Qwen4)

The unit is enabled and started immediately. A handler triggers a restart whenever the unit file changes.

---

## RAG Knowledge Base — Qdrant + FastEmbed

### What Gets Installed

**`deploy-orin-rag.yml`** sets up a two-part retrieval system:

1. **Qdrant vector database** — runs as a Docker container (`raphael-qdrant`) with persistent storage mounted at `/opt/raphael-rag/qdrant_storage`. Exposed on port `6333`.
2. **RAG API server** — a FastAPI app in a Python venv at `/opt/raphael-rag/venv` using `fastembed` (BAAI/bge-small-en-v1.5, 384-dim cosine similarity) and `qdrant-client`.

### Service Wiring

- **Docker container:** `raphael-qdrant`, restart policy `unless-stopped`, port `6333:6333`
- **RAG API:** listens on port `8002`
- **Collection:** `homelab_knowledge` (auto-created on first run)
- **Embedding cache:** `/opt/raphael-rag/cache`
- **Endpoints:** `/index` (POST documents), `/search` (semantic query with filters by source, status, project, target_hw)

---

## Text-to-Speech — Kokoro-82M

### What Gets Installed

**`deploy-orin-kokoro.yml`** deploys the **Kokoro-82M ONNX** model with a custom "Great Sage Crystalline DSP" post-processing pipeline:

- Model files: `kokoro-v1.0.onnx` + `voices-v1.0.bin` downloaded from GitHub releases
- DSP parameters: mathematically fitted pitch lift (1.08), pre-emphasis, multi-tap delay with stereo widening
- Python server: FastAPI app in `/opt/raphael-multimodal/venv`

### Service Wiring

- **Port:** `8880`
- **Model directory:** `/opt/raphael-multimodal/tts/kokoro/`
- **Server script:** `/opt/raphael-multimodal/tts/server.py`
- **DSP config:** `raphael_dsp.json` (pitch, taps, gains, stereo width)
- **Dependencies:** `kokoro-onnx`, `soundfile`, `numpy`, `fastapi`

---

## Port Map Summary

| Service | Port | Protocol |
|---|---|---|
| llama-server | 8080 | HTTP (OpenAI-compat) |
| Qdrant | 6333 | HTTP/gRPC |
| RAG API | 8002 | HTTP (FastAPI) |
| Kokoro TTS | 8880 | HTTP (FastAPI) |

All services bind to `0.0.0.0` on the AGX Orin, making them reachable from other homelab nodes on the `192.168.1.0/24` network.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 03:35 AM EST.*
