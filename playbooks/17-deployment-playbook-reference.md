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

The service exposes an OpenAI-compatible API. The Qwen4 variant adds `--parallel 1`, `--slots`, and `--metrics` flags for observability and slot management.

---

## RAG Stack — Qdrant + FastEmbed

### What Gets Installed

`deploy-orin-rag.yml` sets up the full retrieval pipeline on the AGX Orin:

1. **Directory structure** under `/opt/raphael-rag/` with subdirectories `qdrant_storage/` and `cache/`.
2. **Qdrant** runs as a Docker container (`raphael-qdrant`) with `--restart unless-stopped`, mapping port `6333` and bind-mounting NVMe storage.
3. **Python venv** at `/opt/raphael-rag/venv` with `fastapi`, `uvicorn`, `qdrant-client`, and `fastembed`.
4. **RAG server** (`server.py`) — a FastAPI app using the `BAAI/bge-small-en-v1.5` embedding model (384-dim vectors, cosine distance) against a Qdrant collection named `homelab_knowledge`.

### How It Works

The server exposes:

| Endpoint | Port | Function |
|---|---|---|
| `/health` | 8002 | Liveness check |
| Index endpoint | 8002 | Accepts `DocItem` list, chunks text (900 chars, 150 overlap), embeds via FastEmbed, upserts to Qdrant |
| Search endpoint | 8002 | Semantic search with configurable `limit` |

The `deploy_rag.yml` playbook on orin-nano is a lightweight update mechanism — it copies a new `server.py` and triggers a systemd restart via handler notification.

---

## TTS — Kokoro-82M with DSP

### What Gets Installed

`deploy-orin-kokoro.yml` deploys the **Kokoro-82M** ONNX text-to-speech model on the AGX Orin:

- Downloads `kokoro-v1.0.onnx` and `voices-v1.0.bin` from the `thewh1teagle/kokoro-onnx` GitHub release.
- Installs `kokoro-onnx` and `soundfile` into the multimodal venv at `/opt/raphael-multimodal/venv`.
- Writes a **fitted DSP parameter file** (`raphael_dsp.json`) with pitch lift (1.08), pre-emphasis, multi-tap delay gains, and stereo width — tuned via MSE loss optimization (0.201).

### How It Runs

The TTS server (`/opt/raphael-multimodal/tts/server.py`) is a FastAPI app on port **8880**. It lazily loads the Kokoro model and DSP parameters, synthesizes speech, applies the DSP post-processing chain, and returns WAV audio.

---

## Tier-0 Migration — Orin Nano

### What Gets Deployed

`migrate-tier0-to-orin-nano.yml` is a two-host playbook that:

1. **On orin-nano**: Installs system dependencies (`ffmpeg`, `libsndfile1`, `python3-venv`, `curl`), then deploys STT (port `8001`), TTS (port `8880`), and RAG (port `8002`) sidecars under `/opt/raphael-multimodal/` and `/opt/raphael-rag/`.
2. **Enables systemd units**: `raphael-stt`, `raphael-tts`, `raphael-rag` — all started and enabled.
3. **Verifies health**: Polls `/health` on each service (10 retries, 2-second delay).
4. **On agx-orin**: Stops and disables the same three services (`raphael-stt`, `raphael-tts`, `raphael-rag`) with `failed_when: false` for idempotency.

### Data Flow After Migration

```
User voice → orin-nano STT (:8001) → agx-orin llama-server (:8080) → agx-orin RAG (:8002) → orin-nano TTS (:8880) → speaker
```

The Orin Nano handles edge I/O (microphone capture, speaker output) while the AGX Orin handles heavy inference and vector search.

---

## Port Map Summary

| Port | Service | Host |
|---|---|---|
| 8080 | llama-server (LLM inference) | agx-orin |
| 6333 | Qdrant (vector DB) | agx-orin |
| 8002 | RAG API (FastEmbed + Qdrant) | agx-orin → orin-nano |
| 8880 | Kokoro TTS | agx-orin → orin-nano |
| 8001 | STT (speech-to-text) | orin-nano |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 03:39 AM EST.*
