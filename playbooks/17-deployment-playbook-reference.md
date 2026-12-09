# Deployment Playbook Reference

This page documents every Ansible playbook in the `homelab-iac` repository, what it installs, how each service works, and how the pieces are wired together across the Jetson nodes.

---

## Node Inventory

| Node | Role | Key Services |
|---|---|---|
| **agx-orin** | Primary inference & RAG host | llama-server, Qdrant, RAG API, Kokoro TTS |
| **orin-nano** | Tier-0 sensory & voice edge | STT, TTS, RAG sidecars |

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
- Context size: **32768** tokens

### How It's Wired

Both playbooks write a systemd unit at `/etc/systemd/system/llama-server.service`:

- **Binary:** `/opt/llama.cpp/build/bin/llama-server`
- **Bind:** `0.0.0.0:8080`
- **User/Group:** `maynard`
- **Restart policy:** `always`, 5-second delay
- **Dependencies:** `network-online.target`, `jetson-clocks.service`

---

## RAG Knowledge Base — Qdrant + FastEmbed

### What Gets Installed

`deploy-orin-rag.yml` sets up a two-part retrieval system on NVMe:

- **Qdrant** runs as a Docker container (`raphael-qdrant`) with persistent storage at `/opt/raphael-rag/qdrant_storage`
- **RAG API** is a FastAPI/Uvicorn server using `fastembed` with the `BAAI/bge-small-en-v1.5` model (384-dim vectors, cosine distance)

### Key Details

- **Collection:** `homelab_knowledge`
- **Embedding cache:** `/opt/raphael-rag/cache`
- **Virtualenv:** `/opt/raphael-rag/venv`
- **Dependencies:** `fastapi`, `uvicorn[standard]`, `qdrant-client`, `fastembed`

### Ports

- **Qdrant:** `6333` (Docker-mapped)
- **RAG API:** `8002`

The RAG server exposes endpoints for document indexing (`/index`) and semantic search (`/search`), with optional filtering by source, status, project, and target hardware.

---

## Text-to-Speech — Kokoro-82M

### What Gets Installed

`deploy-orin-kokoro.yml` deploys the **Kokoro-82M** ONNX model with a custom "Great Sage" DSP post-processing pipeline:

- **Model files:** `kokoro-v1.0.onnx` + `voices-v1.0.bin` downloaded from GitHub releases
- **DSP config:** `raphael_dsp.json` with fitted parameters (pitch lift 1.08, pre-emphasis 0.085, multi-tap reverb)
- **Server:** FastAPI app at `/opt/raphael-multimodal/tts/server.py`
- **Virtualenv:** `/opt/raphael-multimodal/venv`
- **Dependencies:** `kokoro-onnx`, `soundfile`

### Port

- **TTS API:** `8880`

---

## Service Bring-Up SOP

Per the runbook, deploying any new service follows this sequence:

1. Select target node from inventory
2. Create service directory (e.g., `/opt/<service>`)
3. Run the Ansible playbook from `~/homelab-iac/playbooks/`
4. Start and enable via systemd
5. Verify health check and logs
6. Commit changes to `homelab-iac` and update wiki

---

## Port Summary

| Service | Port | Node |
|---|---|---|
| llama-server | 8080 | agx-orin |
| Qdrant | 6333 | agx-orin |
| RAG API | 8002 | agx-orin |
| Kokoro TTS | 8880 | agx-orin |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 03:02 AM EST.*
