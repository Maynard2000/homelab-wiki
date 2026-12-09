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
- `-ot per_layer_token_embd=CPU` — offload token embedding layer to CPU
- `--load-mode mmap` / `--lazy-mode on` — memory-mapped lazy loading

### Ports & Systemd

| Service | Port | Unit |
|---|---|---|
| llama-server (32B) | 8080 | `llama-server.service` |
| llama-server (Qwen4) | 8080 | `llama-server.service` |

Both playbooks write the same systemd unit to `/etc/systemd/system/llama-server.service`. The unit:

- Runs as `maynard:maynard`
- Sets `LD_LIBRARY_PATH=/usr/local/cuda/lib64`
- Depends on `network-online.target` and `jetson-clocks.service`
- Restarts automatically on failure (`Restart=always`, 5-second delay)
- Context size: 24576 (32B) or 32768 (Qwen4)

### Data Flow

```
User request → llama-server :8080 → CUDA inference on Orin GPU
                                   → GGUF model from /opt/models/
                                   → 16 GB NVMe swap for overflow
```

---

## RAG Knowledge Base — Qdrant + FastEmbed

### What Gets Installed

**`deploy-orin-rag.yml`** sets up a two-component RAG stack on `agx-orin`:

1. **Qdrant** — vector database running in a Docker container named `raphael-qdrant`, with persistent storage mounted at `/opt/raphael-rag/qdrant_storage`
2. **RAG API** — a FastAPI server using `fastembed` (BAAI/bge-small-en-v1.5, 384-dim) for embeddings and `qdrant-client` for vector search

### Ports & Endpoints

| Component | Port | Path |
|---|---|---|
| Qdrant | 6333 | REST API |
| RAG API | 8002 | FastAPI/Uvicorn |

### Data Flow

```
Document ingest → RAG API :8002 → FastEmbed (local ONNX)
                                  → Qdrant :6333 (upsert vectors)

Query → RAG API :8002 → embed query → cosine search in Qdrant
                                       → return top-k chunks
```

The collection is named `homelab_knowledge` with cosine distance. The embedding model cache lives at `/opt/raphael-rag/cache`.

---

## Text-to-Speech — Kokoro-82M

### What Gets Installed

**`deploy-orin-kokoro.yml`** deploys a Kokoro-82M ONNX TTS engine with a custom DSP post-processing layer called "Great Sage Crystalline DSP."

- Installs `kokoro-onnx` and `soundfile` into the multimodal venv at `/opt/raphael-multimodal/venv`
- Downloads `kokoro-v1.0.onnx` and `voices-v1.0.bin` from GitHub releases
- Writes fitted DSP parameters (`raphael_dsp.json`) with pitch lift, pre-emphasis, and multi-tap reverb

### Port & Service

| Component | Port | Framework |
|---|---|---|
| Kokoro TTS | 8880 | FastAPI |

### Data Flow

```
Text input → TTS server :8880 → Kokoro ONNX inference
                                → DSP post-processing (pitch/reverb)
                                → WAV response
```

---

## How It All Wires Together

1. **`deploy-orin-llm.yml`** or **`deploy-agx-llamacpp-qwen4.yml`** builds and starts `llama-server` on port 8080
2. **`deploy-orin-rag.yml`** starts Qdrant (port 6333) and the RAG API (port 8002) — the LLM can query RAG for context-augmented responses
3. **`deploy-orin-kokoro.yml`** starts the TTS sidecar (port 8880) for voice output
4. All services share the `/opt/` tree, run as `maynard`, and are managed via systemd or Docker restart policies
5. The orchestrator (recent commit `350d283`) adds a 4-zone KV cache architecture and thread lifecycle management on top of these services, with a context-aware `create_tool` gate

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 06:07 AM EST.*
