# Deployment Playbook Reference

This page documents every Ansible playbook in the `homelab-iac` repository, what it installs, how each service works, and how the pieces are wired together on the Jetson AGX Orin node.

---

## Node Inventory

| Node | Role | Key Services |
|---|---|---|
| `agx-orin` (`192.168.1.117`) | Deep strategist, edge AI | llama-server, Qdrant, RAG API, Kokoro TTS |

**Hardware:** NVIDIA Jetson AGX Orin Developer Kit · aarch64 · 32 GB RAM · NVMe storage · Ubuntu 26.04.1 LTS · Docker enabled.

All services run as user `maynard`. All playbooks use `become: true` for privileged operations.

> **Note:** `pi4-worker-01` has been renamed to `worker-01` in telemetry metadata, triage, and inventory (commit `da25942`).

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

Both playbooks write a systemd unit at `/etc/systemd/system/llama-server.service` that runs as `maynard`, starts after `network-online.target` and `jetson-clocks.service`, and auto-restarts on failure (`Restart=always`, `RestartSec=5`).

### Ports & Endpoints

- **llama-server** binds `0.0.0.0:8080` (Qwen4 playbook) or `0.0.0.0:8080` (Qwen2.5 playbook)
- Context size: 32768 tokens (Qwen4) / 24576 tokens (Qwen2.5)
- Qwen4 adds `--slots` and `--metrics` for multi-slot scheduling and Prometheus-style metrics

---

## RAG Knowledge Base — Qdrant + FastEmbed

### What Gets Installed

**`deploy-orin-rag.yml`** sets up a two-part RAG stack under `/opt/raphael-rag/`:

1. **Qdrant** — runs as a Docker container (`raphael-qdrant`) with NVMe-backed storage mounted at `/opt/raphael-rag/qdrant_storage`. Container restarts with `unless-stopped` policy.
2. **RAG API server** — a FastAPI app in a Python venv at `/opt/raphael-rag/venv` using `fastembed` (model: `BAAI/bge-small-en-v1.5`, 384-dim vectors) and `qdrant-client`.

The server auto-creates a Qdrant collection called `homelab_knowledge` on startup. It exposes endpoints for indexing documents (`/index`), semantic search (`/search`), and thread status management.

### Ports & Endpoints

- **Qdrant** — `6333` (mapped from container internal port)
- **RAG API** — `8002`

---

## Text-to-Speech — Kokoro-82M

### What Gets Installed

**`deploy-orin-kokoro.yml`** deploys a Kokoro-82M ONNX TTS sidecar under `/opt/raphael-multimodal/tts/`. It installs `kokoro-onnx` and `soundfile` into a shared multimodal venv, downloads the ONNX model and voices bundle from GitHub releases, and writes a custom **Great Sage DSP** parameter file (`raphael_dsp.json`) with mathematically fitted pitch lift, pre-emphasis, and multi-tap delay settings.

The server is a FastAPI app that lazily loads the Kokoro model on first request, applies DSP post-processing, and returns WAV audio.

### Ports & Endpoints

- **Kokoro TTS** — `8880`

---

## How It All Wires Together

```
User Request
    │
    ▼
llama-server (:8080)  ◄── RAG API (:8002) injects context
    │                          │
    │                          ▼
    │                    Qdrant (:6333)
    │                    [homelab_knowledge]
    │
    ▼
Kokoro TTS (:8880)  ◄── optional voice output
```

1. **Ingestion:** Documents are pushed to the RAG API (`:8002/index`), which embeds them via FastEmbed and stores vectors in Qdrant (`:6333`).
2. **Retrieval:** At query time, the RAG API performs semantic search against Qdrant and returns relevant chunks.
3. **Inference:** llama-server (`:8080`) receives the augmented prompt and generates completions using GPU-accelerated CUDA inference.
4. **Voice:** Optionally, generated text is sent to Kokoro TTS (`:8880`) for spoken output with custom DSP shaping.

All four services coexist on `agx-orin` (`192.168.1.117`), managed by systemd (llama-server) or Docker (Qdrant), with Python venvs isolating the RAG and TTS dependencies from the system Python.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 09:01 PM EST.*
