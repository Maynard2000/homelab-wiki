# Deployment Playbook Reference

This page documents every Ansible playbook in the `homelab-iac` repository, what each installs, how the service works in plain English, and how the pieces are wired together under the hood.

---

## Node Inventory

| Node (`hostname` / IP) | Role | Key Services |
|---|---|---|
| `ai-master` | Control Plane | `raphael-web`, Ansible controller |
| `orin-nano` | Sensory & RAG Hub | `raphael-router`, STT/TTS, Qdrant, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | Tier-1 Fast Tactician | `llama-server` (bare-metal GPU) |
| `agx-orin` | Tier-2 Deep Strategist | `llama-server`, Qdrant, RAG API, Kokoro TTS |
| `pihole` | Infra / DNS / PXE | `pihole-FTL`, `caddy`, `cloudflared` |
| `sandbox` | CI / Staging | Ansible `--check --diff` |
| `appliance` | Diskless PXE Worker | Alpine Linux, `distcc` |
| `worker-01` | Diskless PXE Worker | Alpine Linux, `distcc` |

**Hardware (`agx-orin`):** NVIDIA Jetson AGX Orin Developer Kit · aarch64 · 32 GB RAM · NVMe storage · Ubuntu 26.04.1 LTS · Docker enabled.

All services run as user `maynard`. All playbooks use `become: true` for privileged operations.

---

## Playbook Catalog

| Playbook | Target | Purpose |
|---|---|---|
| `deploy-orin-llm.yml` | `agx-orin` | Build llama.cpp, deploy Qwen2.5-32B |
| `deploy-agx-llamacpp-qwen4.yml` | `agx-orin` | Deploy Qwen4-35B-A3B with CUDA opts |
| `deploy-orin-rag.yml` | `agx-orin` | Qdrant container + FastEmbed RAG API |
| `deploy-orin-kokoro.yml` | `agx-orin` | Kokoro-82M ONNX TTS + DSP |

---

## Playbook Deep-Dives

### `deploy-orin-llm.yml` — Build & Deploy Qwen2.5-32B

**What it does:** Compiles `llama.cpp` from source with native CUDA support for the Orin's GPU (compute capability `sm_87`), downloads the Qwen2.5-32B-Instruct Q4_K_M GGUF model (~19.8 GB), and registers a systemd service.

**Under the hood:**

- **Swap headroom:** Creates a 16 GB NVMe swapfile at `/swapfile` (mode `0600`), formats it, and adds it to `/etc/fstab`. This prevents OOM kills when the 32B model's KV-cache exceeds physical RAM during long-context inference.
- **Build deps:** Installs `git`, `cmake`, `build-essential`, `libcurl4-openssl-dev`, `curl` via apt.
- **Source:** Clones `ggml-org/llama.cpp` (master) into `/opt/llama.cpp`.
- **CUDA compile:** Runs `cmake` with `-DGGML_CUDA=ON -DCMAKE_CUDA_ARCHITECTURES=87` targeting the Orin's Ampere GPU, then builds the `llama-server` binary with `-j $(nproc)`.
- **Model download:** Fetches `Qwen2.5-32B-Instruct-Q4_K_M.gguf` from HuggingFace into `/opt/models/` (timeout 3600 s).
- **Systemd unit:** Writes `/etc/systemd/system/llama-server.service` — runs as `maynard`, binds `0.0.0.0:8080`, context size 24576, `-ngl 99` (all layers offloaded to GPU), restarts on failure after 5 s. Depends on `network-online.target` and `jetson-clocks.service`.

**Data flow:** Client → `agx-orin:8080` → `llama-server` → GGUF model on NVMe.

---

### `deploy-agx-llamacpp-qwen4.yml` — Deploy Qwen4-35B-A3B

**What it does:** Registers a second systemd service for the newer Qwen4-35B-A3B (Mixture-of-Experts) model using a pre-downloaded split GGUF.

**Under the hood:**

- **Model path:** `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` (split file, first shard).
- **Key flags:**
  - `-ngl 99` — full GPU offload
  - `-c 32768` — 32K context window
  - `-ctk q8_0 -ctv q8_0` — quantized KV-cache (saves memory)
  - `-fa on` — flash attention enabled
  - `--load-mode mmap --lazy-mode on` — memory-mapped lazy loading
  - `--spec-type draft-mtp --spec-draft-n-max 2` — speculative decoding with Multi-Token Prediction draft (2 tokens ahead)
  - `--parallel 1 --slots --metrics` — single-slot with metrics endpoint
- **Systemd unit:** Same pattern as above — `maynard` user, port `8080`, `Restart=always`.

**Note:** This playbook overwrites the same `llama-server.service` unit file. Only one model runs at a time on `agx-orin`.

---

### `deploy-orin-rag.yml` — Qdrant + FastEmbed RAG API

**What it does:** Deploys a vector database and semantic search sidecar so Raphael can retrieve relevant documents before answering.

**Under the hood:**

- **Directories:** Creates `/opt/raphael-rag/`, `qdrant_storage/`, and `cache/` on NVMe.
- **Qdrant:** Runs `qdrant/qdrant:latest` in Docker (container name `raphael-qdrant`), mapping port `6333` and persisting to `/opt/raphael-rag/qdrant_storage`.
- **Python venv:** Creates `/opt/raphael-rag/venv` with `fastapi`, `uvicorn`, `qdrant-client`, `fastembed`.
- **RAG server (`server.py`):**
  - Embedding model: `BAAI/bge-small-en-v1.5` (384-dim, cosine distance)
  - Collection: `homelab_knowledge`
  - Endpoints: `POST /index` (upsert docs + deletions), `POST /search` (semantic query with optional filters by source, status, project, target_hw)
  - Port: `8002`
- **Sync integration:** Per recent commits, `sync_rag` now sends deleted document paths for incremental cleanup, and OtterWiki content is synced on every commit.

**Data flow:** `sync_rag` → `POST /index` → FastEmbed → Qdrant. Query: `raphael-router` → `POST /search` → ranked chunks → LLM prompt.

---

### `deploy-orin-kokoro.yml` — Kokoro-82M TTS Sidecar

**What it does:** Deploys a lightweight text-to-speech engine with custom DSP ("Great Sage Crystalline") for Raphael's voice output.

**Under the hood:**

- **Model:** Downloads `kokoro-v1.0.onnx` (~82M params) and `voices-v1.0.bin` from GitHub releases into `/opt/raphael-multimodal/tts/kokoro/`.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 05:08 PM EST.*
