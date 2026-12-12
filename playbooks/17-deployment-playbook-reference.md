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

1. **Swap headroom** — Creates a 16 GB NVMe swapfile at `/swapfile` (idempotent: skips if already present), formats it, and adds it to `/etc/fstab`. This prevents OOM kills when the 32B model's KV-cache exceeds physical RAM.
2. **Build dependencies** — Installs `git`, `cmake`, `build-essential`, `libcurl4-openssl-dev`, `curl` via `apt`.
3. **Clone & compile** — Clones `llama.cpp` master into `/opt/llama.cpp`, configures with `GGML_CUDA=ON` and `CMAKE_CUDA_ARCHITECTURES=87`, then builds the `llama-server` target using all available vCPUs. Recompilation only triggers when the git repo actually changes.
4. **Model download** — Fetches the Q4_K_M quantized GGUF from Hugging Face into `/opt/models/` (1-hour timeout).
5. **Systemd unit** — Writes `/etc/systemd/system/llama-server.service` configured for port `8080`, context size `24576`, user `maynard`, with `Restart=always`.

**Data flow:** `llama-server` listens on `0.0.0.0:8080`, exposing an OpenAI-compatible `/v1/chat/completions` endpoint consumed by `raphael-router` on `ai-master`.

---

### `deploy-agx-llamacpp-qwen4.yml` — Deploy Qwen4-35B-A3B

**What it does:** Registers a second systemd service for the Qwen4-35B-A3B Mixture-of-Experts model using a pre-built `llama-server` binary. This is a *configuration-only* playbook (no compilation).

**Key configuration:**

- **Model:** `Qwen4-35B-A3B-UD-IQ4_XS` (split GGUF, entry file `00001-of-00002.gguf`)
- **Port:** `8080` (same port — only one model runs at a time)
- **Context:** `32768` tokens
- **GPU offload:** `-ngl 99` (all layers to GPU)
- **KV-cache quantization:** `-ctk q8_0 -ctv q8_0` (8-bit key/value cache to save memory)
- **Flash Attention:** `-fa on`
- **Speculative decoding:** `--spec-type draft-mtp --spec-draft-n-max 2` (multi-token prediction with 2 draft tokens)
- **Parallel slots:** `--parallel 1 --slots --metrics`

**Systemd ordering:** Starts after `network-online.target` and `jetson-clocks.service` (ensures GPU is clocked to max performance).

---

### `deploy-orin-rag.yml` — Qdrant + FastEmbed RAG API

**What it does:** Deploys a vector-database-backed Retrieval-Augmented Generation sidecar on `agx-orin`'s NVMe storage.

**Components:**

- **Qdrant** — Runs as a Docker container (`raphael-qdrant`) on port `6333`, with persistent storage mounted at `/opt/raphael-rag/qdrant_storage`.
- **RAG API server** — A FastAPI app (`server.py`) on port `8002` using:
  - **FastEmbed** with `BAAI/bge-small-en-v1.5` (384-dim embeddings)
  - **Collection:** `homelab_knowledge` with cosine distance
  - **Endpoints:** `/index` (upsert + delete docs), `/search` (semantic query with filters for source, status, project, target_hw)

**Data flow:** Documents are synced from `ai-master` via `sync_rag` (triggered on every commit). Deleted document paths are sent during incremental sync. The RAG API is queried by `raphael-router` to ground LLM responses in homelab documentation.

---

### `deploy-orin-kokoro.yml` — Kokoro-82M TTS Sidecar

**What it does:** Deploys a text-to-speech service using the Kokoro-82M ONNX model with custom DSP ("Great Sage Crystalline") post-processing.

**Components:**

- **Model files:** `kokoro-v1.0.onnx` + `voices-v1.0.bin` downloaded from GitHub releases into `/opt/raphael-multimodal/tts/kokoro/`
- **DSP parameters:** `raphael_dsp.json` with pitch lift (1.08), pre-emphasis, 3-tap reverb, stereo widening, and MSE-optimized gains
- **Server:** FastAPI app on port `8880` that loads the model lazily, synthesizes speech, applies DSP, and returns WAV audio
- **Dependencies:** `kokoro-onnx`, `soundfile`, `numpy`, `fastapi`, `uvicorn` in a shared multimodal venv at `/opt/raphael-multimodal/venv`

**Data flow:** `raphael-router` sends text → Kokoro TTS returns audio → streamed to client or saved for notification.

---

## Wiring Summary

```
ai-master (

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 08:59 PM EST.*
