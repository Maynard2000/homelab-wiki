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
- **Build:** Clones `llama.cpp` from GitHub (`master`), runs `cmake` with `-DGGML_CUDA=ON -DCMAKE_CUDA_ARCHITECTURES=87 -DLLAMA_CURL=ON`, then compiles the `llama-server` target using all available vCPUs.
- **Model:** Downloads `Qwen2.5-32B-Instruct-Q4_K_M.gguf` from Hugging Face to `/opt/models/` (owner `maynard`).
- **Systemd unit:** Writes `/etc/systemd/system/llama-server.service` — runs as `maynard`, binds `0.0.0.0:8080`, context size 24576, restarts on failure after 5 s. Depends on `network-online.target` and `jetson-clocks.service`.

**Data flow:** Client → `agx-orin:8080` → `llama-server` → GGUF model in `/opt/models/`.

---

### `deploy-agx-llamacpp-qwen4.yml` — Deploy Qwen4-35B-A3B

**What it does:** Configures a systemd service for the newer Qwen4-35B-A3B model (a Mixture-of-Experts variant) with optimized CUDA inference flags.

**Under the hood:**

- **Model file:** Points to a sharded GGUF at `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`.
- **Inference flags:**
  - `-ngl 99` — offload all layers to GPU
  - `-c 32768` — 32K context window
  - `-ctk q8_0 -ctv q8_0` — quantized KV-cache (key and value) to save memory
  - `-fa on` — flash attention enabled
  - `--load-mode mmap` — memory-mapped model loading
  - `--lazy-mode on` — lazy layer initialization
  - `--spec-type draft-mtp --spec-draft-n-max 2` — speculative decoding with MTP (Multi-Token Prediction) draft
  - `--parallel 1 --slots --metrics` — single-slot with metrics endpoint
- **Systemd unit:** Same pattern as above — `maynard` user, port 8080, `Restart=always`.

**Data flow:** Client → `agx-orin:8080` → `llama-server` → sharded Qwen4 GGUF.

---

### `deploy-orin-rag.yml` — Qdrant + FastEmbed RAG API

**What it does:** Deploys a vector database (Qdrant) and a Python RAG sidecar that handles document indexing and semantic search.

**Under the hood:**

- **Qdrant:** Runs as a Docker container (`raphael-qdrant`) with NVMe-backed storage at `/opt/raphael-rag/qdrant_storage`, exposed on port `6333`.
- **RAG API:** A FastAPI/Uvicorn server in a Python venv at `/opt/raphael-rag/venv`, listening on port `8002`. Uses `BAAI/bge-small-en-v1.5` (384-dim embeddings) via FastEmbed.
- **Collection:** Auto-creates `homelab_knowledge` with cosine distance.
- **Indexing:** Accepts `POST /index` with documents (source, path, text, metadata) and deleted paths. Supports full reset.
- **Search:** Accepts `POST /search` with query text, limit, and optional filters (source, status, project, target_hw).

**Data flow:** `sync_rag` commits → RAG API `:8002/index` → Qdrant `:6333` → semantic search queries from `raphael-router`.

---

### `deploy-orin-kokoro.yml` — Kokoro-82M TTS Sidecar

**What it does:** Deploys a text-to-speech server using the Kokoro-82M ONNX model with custom DSP (digital signal processing) parameters for a signature voice.

**Under the hood:**

- **Model:** Downloads `kokoro-v1.0.onnx` and `voices-v1.0.bin` from GitHub releases to `/opt/raphael-multimodal/tts/kokoro/`.
- **DSP:** Writes `raphael_dsp.json` with mathematically fitted parameters (pitch lift 1.08, pre-emphasis, multi-tap delay gains, stereo width) — minimizes MSE loss against a target voice profile.
- **Server:** FastAPI app serving synthesized WAV audio on port `8880`. Lazy-loads the Kokoro model on first request.

**Data flow:** `raphael-router` → TTS API `:8880` → Kokoro ONNX inference → WAV response.

---

##

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 12:07 PM EST.*
