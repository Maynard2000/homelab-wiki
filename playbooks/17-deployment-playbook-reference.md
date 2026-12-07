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

The service exposes an OpenAI-compatible API. The Qwen4 deployment adds `-ctk q8_0 -ctv q8_0` (quantized key/value cache), `--load-mode mmap`, `--lazy-mode on`, `--parallel 1`, `--slots`, and `--metrics` for observability.

---

## RAG Stack — Qdrant + FastEmbed

### What Gets Installed

`deploy-orin-rag.yml` sets up the full retrieval-augmented generation pipeline on the AGX Orin:

1. **Directory structure** under `/opt/raphael-rag/` with subdirectories `qdrant_storage/` and `cache/`.
2. **Qdrant** vector database via Docker container (`raphael-qdrant`), mapped to port `6333`, with persistent storage bind-mounted to NVMe.
3. **Python venv** at `/opt/raphael-rag/venv` with `fastapi`, `uvicorn`, `qdrant-client`, and `fastembed`.
4. **RAG server** (`server.py`) — a FastAPI app on port `8002`.

### How It Works

The RAG server uses the **BAAI/bge-small-en-v1.5** embedding model (384-dimensional vectors, cosine distance) via FastEmbed. On startup it ensures a Qdrant collection called `homelab_knowledge` exists. It exposes:

| Endpoint | Method | Purpose |
|---|---|---|
| `/health` | GET | Health check |
| Index endpoint | POST | Accepts documents, chunks them (900 chars, 150 overlap), embeds, and upserts to Qdrant |
| Search endpoint | POST | Semantic search with configurable result limit |

The `deploy_rag.yml` playbook handles incremental updates to the Orin Nano's RAG server — it copies a new `server.py` and triggers a systemd restart via a handler.

---

## TTS — Kokoro-82M

### What Gets Installed

`deploy-orin-kokoro.yml` deploys the **Kokoro-82M** ONNX text-to-speech model on the AGX Orin:

- Model files (`kokoro-v1.0.onnx`, `voices-v1.0.bin`) downloaded from GitHub releases into `/opt/raphael-multimodal/tts/kokoro/`.
- Python packages `kokoro-onnx` and `soundfile` installed into the multimodal venv.
- A **Fitted Great Sage DSP** configuration (`raphael_dsp.json`) with mathematically optimized parameters: pitch lift 1.08, pre-emphasis 0.085, three-tap delay with specific gains, and stereo width of 6.8 ms.

### How It Works

The TTS server (`server.py`) is a FastAPI app on port `8880`. It lazily loads the Kokoro model and DSP parameters on first request, applies post-processing (pitch shifting, pre-emphasis, multi-tap delay, stereo widening) to produce the "crystalline" voice character.

---

## Tier-0 Migration — Orin Nano

### What Gets Deployed

`migrate-tier0-to-orin-nano.yml` is a two-host playbook that:

1. **On orin-nano**: Installs system dependencies (`ffmpeg`, `libsndfile1`, `python3-venv`, `curl`), then deploys three systemd services:

| Service | Port | Function |
|---|---|---|
| `raphael-stt` | 8001 | Speech-to-text |
| `raphael-tts` | 8880 | Text-to-speech |
| `raphael-rag` | 8002 | RAG indexing & search |

2. **Verifies health** by hitting `/health` on each service (10 retries, 2-second delay).
3. **On agx-orin**: Stops and disables the same three services (`raphael-stt`, `raphael-tts`, `raphael-rag`), decommissioning them from the AGX Orin.

The Orin Nano's RAG server uses the same architecture as the AGX Orin version — FastEmbed with `BAAI/bge-small-en-v1.5`, Qdrant on localhost:6333, collection `homelab_knowledge`.

---

## Port Map Summary

| Port | Service | Node |
|---|---|---|
| 8080 | llama-server (LLM inference) | agx-orin |
| 6333 | Qdrant vector DB | agx-orin, orin-nano |
| 8001 | STT (speech-to-text) | orin-nano |
| 8002 | RAG API | agx-orin → orin-nano |
| 8880 | TTS (Kokoro) | agx-orin → orin-nano |

---

## Data Flow

```
User Query → llama-server (8080) → RAG API (8002) → Qdrant (6333)
                                    ↓
                              FastEmbed (bge-small-en-v1.5)
                                    ↓
                              Vector search → context injection → LLM response
                                    ↓
                              TTS (8880) → audio output
```

All inter-service communication uses `localhost` within each node. Cross-node coordination is managed by Ansible orchestration, not runtime service discovery.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 01:32 AM EST.*
