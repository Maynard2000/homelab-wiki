# Deployment Playbook Reference

This page documents every Ansible playbook in the `homelab-iac` repository, what each installs, how the service works in plain English, and how the pieces are wired together on the Jetson AGX Orin node.

---

## Node Inventory

| Node (`hostname`) | Role | Key Services |
|---|---|---|
| `agx-orin` | Tier-2 Deep Strategist | llama-server, Qdrant, RAG API, Kokoro TTS |

**Hardware:** NVIDIA Jetson AGX Orin Developer Kit · aarch64 · 32 GB RAM · NVMe storage · Ubuntu 26.04.1 LTS · Docker enabled.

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
- `--spec-draft-n-max 2` — up to 2 draft tokens per step
- `--load-mode mmap` / `--lazy-mode on` — memory-mapped lazy loading
- `--parallel 1` / `--slots` / `--metrics` — single-slot with metrics endpoint

### How It's Wired

Both playbooks write a **systemd unit** at `/etc/systemd/system/llama-server.service`:

- **User/Group:** `maynard`
- **Working directory:** `/opt/llama.cpp`
- **Environment:** CUDA paths (`/usr/local/cuda/bin`, `/usr/local/cuda/lib64`)
- **Dependencies:** `network-online.target`, `jetson-clocks.service`
- **Restart policy:** `Restart=always`, `RestartSec=5`
- **Port:** `8080` (bound to `0.0.0.0`)
- **Context size:** 24576 (Qwen2.5-32B) or 32768 (Qwen4-35B)

The handler `Restart llama-server` triggers a `daemon_reload` + `state: restarted` whenever the unit file changes.

---

## RAG Knowledge Base — Qdrant + FastEmbed API

### What Gets Installed

**`deploy-orin-rag.yml`** sets up a two-part retrieval system:

1. **Qdrant** — a vector database running in a Docker container (`raphael-qdrant`), with persistent storage mounted at `/opt/raphael-rag/qdrant_storage`.
2. **RAG API** — a FastAPI/Uvicorn Python server using `fastembed` (model: `BAAI/bge-small-en-v1.5`, 384-dim vectors) to embed documents and perform cosine-similarity semantic search.

### How It's Wired

- **Qdrant container:** port `6333` mapped to host, restart policy `unless-stopped`.
- **RAG API:** port `8002`, Python venv at `/opt/raphael-rag/venv`.
- **Collection:** `homelab_knowledge` — auto-created on first run with 384-dim cosine distance.
- **Indexing endpoint** accepts `docs` (with source, path, text, metadata) and `deleted` paths for incremental sync.
- **Search endpoint** accepts a query string with optional filters (`source`, `status`, `project`, `target_hw`).
- **Embedding cache:** stored at `/opt/raphael-rag/cache` via `FASTEMBED_CACHE_PATH`.

---

## Text-to-Speech — Kokoro-82M TTS

### What Gets Installed

**`deploy-orin-kokoro.yml`** deploys a **Kokoro-82M** ONNX-based TTS engine with a custom "Great Sage Crystalline DSP" post-processing layer:

- **Model files:** `kokoro-v1.0.onnx` + `voices-v1.0.bin` downloaded from GitHub releases.
- **DSP parameters:** mathematically fitted pitch lift (1.08), pre-emphasis, multi-tap delay with specific gains, and stereo widening.
- **Python server:** FastAPI app using `kokoro-onnx` and `soundfile` in a shared multimodal venv at `/opt/raphael-multimodal/venv`.

### How It's Wired

- **Port:** `8880`
- **Model directory:** `/opt/raphael-multimodal/tts/kokoro/`
- **Server script:** `/opt/raphael-multimodal/tts/server.py`
- **DSP config:** `raphael_dsp.json` loaded at startup; falls back to hardcoded defaults if missing.
- **Lazy model loading:** The Kokoro model is loaded on first request (`_kokoro` global), not at import time.

---

## Data Flow Summary

```
User Query → Raphael Control Plane (ai-master)
  → Tier-1 Fast Tactician (maynard-Z170N-Gaming-5) for quick tasks
  → Tier-2 Deep Strategist (agx-orin) for complex reasoning
      ├── RAG lookup (port 8002) → Qdrant (port 6333)
      ├── LLM inference (port 8080) → llama-server
      └── TTS output (port 8880) → Kokoro server
```

The `sync_rag` process (referenced in recent commits) pushes document paths and deleted paths to the RAG API on every commit, keeping the knowledge base current. The `orin-nano` node also runs a Qdrant/RAG mirror for redundancy.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **GGUF** | GPT-Generated Unified Format | The quantized model file format used by llama.cpp; stores weights + metadata in a single file |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's GPU programming platform; enables llama.cpp to offload inference to the Orin's GPU |
| **SM 87** | Streaming Multiprocessor 8.7 | The compute capability of the Jetson AGX Orin's GPU; must be targeted during compilation |
| **KV-cache** | Key-Value Cache | Stores attention keys/values during inference; quantized here (`q8_0`) to save memory |
| **MoE** | Mixture of

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 05:49 AM EST.*
