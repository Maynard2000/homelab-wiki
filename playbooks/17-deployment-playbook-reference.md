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

The service exposes an OpenAI-compatible API. The Qwen4 variant adds `--parallel 1`, `--slots`, and `--metrics` flags for single-slot operation with observability.

---

## RAG Knowledge Base — Qdrant + FastEmbed

### What Gets Installed

`deploy-orin-rag.yml` sets up the retrieval layer on the AGX Orin:

1. **Qdrant** runs as a Docker container (`raphael-qdrant`) with its storage volume mounted at `/opt/raphael-rag/qdrant_storage` on local NVMe. It listens on port **6333**.
2. **FastEmbed RAG server** — a Python FastAPI app at `/opt/raphael-rag/server.py` running in a dedicated venv. It uses the `BAAI/bge-small-en-v1.5` embedding model (384-dimensional vectors, cosine distance) via the `fastembed` library.

### How It Works

The RAG server creates a Qdrant collection called `homelab_knowledge` on startup. It exposes:

| Endpoint | Port | Function |
|---|---|---|
| `/health` | 8002 | Liveness check |
| `/index` | 8002 | Ingest documents (chunked at 900 chars, 150 overlap) |
| `/search` | 8002 | Semantic search with configurable result limit |

Documents are chunked, embedded locally via FastEmbed (cached at `/opt/raphael-rag/cache`), and stored as points in Qdrant. The `deploy_rag.yml` playbook on orin-nano pushes updated `server.py` code and restarts the `raphael-rag.service` systemd unit.

---

## Text-to-Speech — Kokoro-82M

### What Gets Installed

`deploy-orin-kokoro.yml` deploys the **Kokoro-82M** ONNX model on the AGX Orin:

- Model files (`kokoro-v1.0.onnx`, `voices-v1.0.bin`) downloaded from GitHub releases into `/opt/raphael-multimodal/tts/kokoro/`.
- Python packages `kokoro-onnx` and `soundfile` installed into the multimodal venv.
- A custom DSP parameter file (`raphael_dsp.json`) with mathematically fitted post-processing: pitch lift (1.08), pre-emphasis (0.085), three-tap delay with specific gains, and stereo widening (6.8 ms).

### How It Works

The TTS server (`/opt/raphael-multimodal/tts/server.py`) is a FastAPI app on port **8880**. It lazily loads the Kokoro ONNX model on first request, synthesizes speech, then applies the DSP chain (pitch shifting, pre-emphasis, multi-tap delay, stereo widening) before returning WAV audio.

---

## Tier-0 Migration — Orin Nano Offload

### What Gets Deployed

`migrate-tier0-to-orin-nano.yml` is a two-host playbook that:

1. **On orin-nano**: Installs system dependencies (`ffmpeg`, `libsndfile1`, `python3-venv`, `python3-pip`, `curl`), then deploys STT, TTS, and RAG sidecars. The RAG server on orin-nano mirrors the AGX Orin version (same FastEmbed model, same Qdrant collection schema) but runs locally with its own Qdrant instance on port 6333 and API on port 8002.

2. **On agx-orin**: Stops and disables the original `raphael-stt`, `raphael-tts`, and `raphael-rag` systemd services (with `failed_when: false` for idempotency).

### Service Ports on Orin Nano

| Service | Systemd Unit | Port |
|---|---|---|
| STT | `raphael-stt` | 8001 |
| TTS | `raphael-tts` | 8880 |
| RAG API | `raphael-rag` | 8002 |

### Health Verification

After enabling and starting all three services, the playbook polls each `/health` endpoint (10 retries, 2-second delay) to confirm they're live before proceeding to decommission the AGX Orin copies.

---

## Data Flow Summary

```
User Query
    │
    ▼
llama-server (:8080, agx-orin)  ◄── OpenAI-compatible chat API
    │
    │  (RAG-augmented context)
    ▼
RAG API (:8002) ──► Qdrant (:6333) ──► Vector search results
    │
    ▼
Response text ──► TTS (:8880) ──► Audio output
```

On the Orin Nano, the same STT→RAG→TTS pipeline runs locally for low-latency edge interactions, while the AGX Orin handles heavy LLM inference. The migration playbook ensures no duplicate services run on both nodes after cutover.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 05:47 AM EST.*
