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

**Step-by-step:**

1. **Swap headroom** — Creates a 16 GB NVMe swapfile at `/swapfile` (mode `0600`), formats it, and adds it to `/etc/fstab`. This prevents OOM kills when the 32B model's KV-cache exceeds physical RAM.
2. **Build dependencies** — Installs `git`, `cmake`, `build-essential`, `libcurl4-openssl-dev`, `curl` via apt.
3. **Clone & compile** — Clones `llama.cpp` master into `/opt/llama.cpp`, configures with `-DGGML_CUDA=ON -DCMAKE_CUDA_ARCHITECTURES=87`, and builds the `llama-server` target using all available vCPUs.
4. **Model download** — Fetches the Q4_K_M quantized GGUF from Hugging Face into `/opt/models/` (1-hour timeout).
5. **Systemd unit** — Writes `/etc/systemd/system/llama-server.service` running as `maynard`, bound to `0.0.0.0:8080`, with `Restart=always` and `RestartSec=5`. Depends on `network-online.target` and `jetson-clocks.service`.

**Key flags:** `-ngl 99` (offload all layers to GPU), context size 24576 tokens, `--load-mode mmap` for lazy memory mapping.

---

### `deploy-agx-llamacpp-qwen4.yml` — Deploy Qwen4-35B-A3B

**What it does:** Deploys the newer Qwen4-35B-A3B model (a Mixture-of-Experts variant) using the same `llama-server` binary already compiled by `deploy-orin-llm.yml`.

**Key differences from the 32B playbook:**

- **Model file:** Multi-part GGUF at `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`
- **Context size:** 32768 tokens (larger window)
- **Quantized KV-cache:** `-ctk q8_0 -ctv q8_0` — quantizes both key and value cache tensors to 8-bit, saving ~50% memory vs FP16
- **Flash Attention:** `-fa on` for faster attention computation
- **Speculative decoding:** `--spec-type draft-mtp --spec-draft-n-max 2` — uses a draft model with multi-token prediction to accelerate generation
- **Parallel slots:** `--parallel 1 --slots --metrics` for request batching and observability
- **Layer override:** `-ot per_layer_token_embd=<redacted>` offloads specific layers

**Systemd unit:** Same path (`llama-server.service`), same port 8080. The playbook overwrites the previous unit file, so only one model runs at a time on this node.

---

### `deploy-orin-rag.yml` — Qdrant + FastEmbed RAG API

**What it does:** Deploys a vector-database-backed Retrieval-Augmented Generation sidecar on `agx-orin`'s NVMe storage.

**Components:**

- **Qdrant** — Runs as a Docker container (`raphael-qdrant`) on port `6333`, with persistent storage mounted at `/opt/raphael-rag/qdrant_storage`.
- **RAG API server** — A FastAPI app in a Python venv at `/opt/raphael-rag/venv`, listening on port `8002`. Uses `BAAI/bge-small-en-v1.5` (384-dim embeddings) via FastEmbed, cached at `/opt/raphael-rag/cache`.

**API endpoints:**

- `POST /index` — Accepts documents (with source, path, text, metadata) and deleted paths. Supports `reset: true` to wipe the collection.
- `POST /search` — Semantic search with optional filters by `source`, `status`, `project`, `target_hw`.

**Data flow:** Documents are chunked, embedded locally, and upserted into the `homelab_knowledge` collection (cosine distance). The `sync_rag` pipeline (triggered on every commit) sends incremental updates including deleted document paths.

---

### `deploy-orin-kokoro.yml` — Kokoro-82M TTS Sidecar

**What it does:** Deploys a text-to-speech server using the Kokoro-82M ONNX model with custom DSP ("Great Sage Crystalline") post-processing.

**Components:**

- **Model files** — Downloads `kokoro-v1.0.onnx` and `voices-v1.0.bin` from GitHub releases into `/opt/raphael-multimodal/tts/kokoro/`.
- **DSP parameters** — Writes `raphael_dsp.json` with mathematically fitted pitch lift (1.08), pre-emphasis, multi-tap delay gains, and stereo width.
- **Server** — FastAPI app at `/opt/raphael-multimodal/tts/server.py`, listening on port `8880`. Loads the ONNX model lazily, applies DSP post-processing, and returns WAV audio.

**Dependencies:** `

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 12:47 AM EST.*
