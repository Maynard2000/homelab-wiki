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

### Service Wiring

Both playbooks install a systemd unit at `/etc/systemd/system/llama-server.service`:

- **User:** `maynard`
- **Port:** `8080` (bound to `0.0.0.0`)
- **Context:** 24576 tokens (32B) or 32768 tokens (Qwen4)
- **Restart policy:** `always`, 5-second delay
- **Dependencies:** `network-online.target`, `jetson-clocks.service`

---

## RAG Knowledge Base — Qdrant + FastEmbed

### What Gets Installed

**`deploy-orin-rag.yml`** sets up a two-part RAG stack:

1. **Qdrant** runs as a Docker container (`raphael-qdrant`) with persistent storage mounted at `/opt/raphael-rag/qdrant_storage`.
2. **FastEmbed RAG API** — a Python FastAPI server using `BAAI/bge-small-en-v1.5` embeddings (384-dim, cosine distance).

### Service Wiring

| Component | Port | Storage |
|---|---|---|
| Qdrant | `6333` | `/opt/raphael-rag/qdrant_storage` |
| RAG API | `8002` | `/opt/raphael-rag/cache` |

The RAG server exposes endpoints for indexing documents (`/index`), semantic search (`/search`), and thread status management. It auto-creates the `homelab_knowledge` collection on startup. Embedding cache lives at `/opt/raphael-rag/cache` via the `FASTEMBED_CACHE_PATH` env var.

---

## Text-to-Speech — Kokoro-82M

### What Gets Installed

**`deploy-orin-kokoro.yml`** deploys a FastAPI TTS sidecar using the **Kokoro-82M ONNX** model with a custom "Great Sage Crystalline DSP" post-processing chain.

- **Model files:** `kokoro-v1.0.onnx` + `voices-v1.0.bin` downloaded from GitHub releases
- **DSP parameters:** Mathematically fitted pitch lift (1.08), pre-emphasis, multi-tap delay with specific gains, and stereo widening
- **Python venv:** `/opt/raphael-multimodal/venv` with `kokoro-onnx`, `soundfile`, FastAPI, Uvicorn

### Service Wiring

- **Port:** `8880`
- **Root:** `/opt/raphael-multimodal/tts/`
- **DSP config:** `/opt/raphael-multimodal/tts/kokoro/raphael_dsp.json`
- **Server:** `/opt/raphael-multimodal/tts/server.py`

The server lazily loads the Kokoro model on first request, applies DSP transforms (pitch, reverb taps, stereo), and returns WAV audio.

---

## Port Summary

| Service | Port | Protocol |
|---|---|---|
| llama-server | `8080` | HTTP (OpenAI-compat) |
| Qdrant | `6333` | HTTP/gRPC |
| RAG API | `8002` | HTTP (FastAPI) |
| Kokoro TTS | `8880` | HTTP (FastAPI) |

---

## Data Flow

```
User Request → llama-server (:8080) → Inference Response
                                    ↘ RAG API (:8002) → Qdrant (:6333)
                                    ↘ Kokoro TTS (:8880) → WAV Audio
```

All services share the same physical NVMe storage on the AGX Orin. The swapfile at `/swapfile` provides overflow headroom when loading large models that exceed the 30 GB unified RAM budget.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 02:51 PM EST.*
