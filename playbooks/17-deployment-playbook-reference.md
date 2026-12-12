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

1. **Swap headroom** — Creates a 16 GB NVMe swapfile at `/swapfile` (mode `0600`), formats it, and adds it to `/etc/fstab`. This prevents OOM kills when the 32B model's KV-cache exceeds physical RAM during long-context inference.
2. **Build dependencies** — Installs `git`, `cmake`, `build-essential`, `libcurl4-openssl-dev`, `curl` via `apt`.
3. **Clone & compile** — Clones `llama.cpp` master to `/opt/llama.cpp`, then runs `cmake` with `-DGGML_CUDA=ON -DCMAKE_CUDA_ARCHITECTURES=87` (Orin's SM architecture). Builds only the `llama-server` target using all available vCPUs.
4. **Model download** — Fetches the Q4_K_M quantized GGUF from Hugging Face to `/opt/models/` (1-hour timeout).
5. **Systemd unit** — Writes `/etc/systemd/system/llama-server.service` configured to start after `network-online.target` and `jetson-clocks.service`. Runs as `maynard`, binds `0.0.0.0:8080`, context size 24576 tokens, with `-ngl 99` (offload all layers to GPU).

**Port:** `8080` (OpenAI-compatible API)

---

### `deploy-agx-llamacpp-qwen4.yml` — Deploy Qwen4-35B-A3B

**What it does:** Replaces the Qwen2.5-32B service with Qwen4-35B-A3B (a Mixture-of-Experts model), tuned for the Orin's unified memory with aggressive quantization and speculative decoding.

**Under the hood:**

1. **Ownership** — Ensures `/opt/models` is owned by `maynard` recursively.
2. **Systemd unit** — Overwrites `llama-server.service` with new flags:
   - Model: `UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` (split GGUF, first shard)
   - Context: 32768 tokens
   - KV-cache quantization: `-ctk q8_0 -ctv q8_0` (8-bit key/value cache to save memory)
   - Flash attention: `-fa on`
   - Load mode: `mmap` + `--lazy-mode on` (memory-map model, lazy-load layers)
   - Speculative decoding: `--spec-type draft-mtp --spec-draft-n-max 2` (multi-token prediction draft)
   - Tensor override: `-ot per_layer_token_embd=<redacted>` (offload embedding to CPU)
   - Parallelism: `--parallel 1 --slots --metrics`
3. **Restart** — Daemon-reloads and restarts the service via handler.

**Port:** `8080` (same endpoint, model swapped)

---

### `deploy-orin-rag.yml` — Qdrant + FastEmbed RAG API

**What it does:** Deploys a vector database (Qdrant) and a Python embedding/search sidecar so Raphael can perform Retrieval-Augmented Generation against homelab knowledge.

**Under the hood:**

1. **Directories** — Creates `/opt/raphael-rag/`, `qdrant_storage/`, and `cache/` on NVMe.
2. **Qdrant container** — Runs `qdrant/qdrant:latest` in Docker, mapping port `6333` and bind-mounting `qdrant_storage` for persistence. Container name: `raphael-qdrant`, restart policy `unless-stopped`.
3. **Python venv** — Creates a virtualenv at `/opt/raphael-rag/venv` with `fastapi`, `uvicorn[standard]`, `qdrant-client`, and `fastembed`.
4. **RAG server** — Writes `server.py` implementing:
   - Embedding model: `BAAI/bge-small-en-v1.5` (384-dim, cosine distance)
   - Collection: `homelab_knowledge` (auto-created on first run)
   - Endpoints: `POST /index` (upsert docs + deletions), `POST /search` (semantic query with filters by source, status, project, target_hw)
   - Incremental sync: accepts `deleted` array to remove stale vectors (supports OtterWiki sync per recent commits)

**Ports:** `6333` (Qdrant gRPC/REST), `8002` (RAG API)

---

### `deploy-orin-kokoro.yml` — Kokoro-82M TTS Sidecar

**What it does:** Deploys a lightweight text-to-speech engine using Kokoro-82M (ONNX) with custom DSP post-processing ("Great Sage Crystalline" voice profile).

**Under the hood:**

1. **Model download** — Fetches `kokoro-v1.0.onnx` and `voices-v1.0.bin` from GitHub releases into `/opt/raphael-multimodal/t

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 08:22 AM EST.*
