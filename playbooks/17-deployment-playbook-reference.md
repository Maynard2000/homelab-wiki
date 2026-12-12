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
- **Build:** Clones `llama.cpp` master, runs `cmake` with `-DGGML_CUDA=ON -DCMAKE_CUDA_ARCHITECTURES=87`, then compiles the `llama-server` target using all available vCPUs.
- **Model:** Downloads the Q4_K_M quantized GGUF from Hugging Face to `/opt/models/`.
- **Systemd unit:** Writes `/etc/systemd/system/llama-server.service` — runs as `maynard`, binds `0.0.0.0:8080`, context size 24576, `-ngl 99` (offload all layers to GPU), restarts on failure after 5 s. Depends on `network-online.target` and `jetson-clocks.service`.

---

### `deploy-agx-llamacpp-qwen4.yml` — Deploy Qwen4-35B-A3B

**What it does:** Replaces the Qwen2.5-32B service with Qwen4-35B-A3B (a Mixture-of-Experts model), tuned for the Orin's memory constraints.

**Under the hood:**

- **Model entry:** Points to a multi-part GGUF at `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`.
- **Inference flags:**
  - `-ngl 99` — full GPU offload
  - `-c 32768` — 32K context window
  - `-ctk q8_0 -ctv q8_0` — quantized KV-cache (key & value tensors at 8-bit) to save memory
  - `-fa on` — flash attention enabled
  - `--load-mode mmap` — memory-mapped file loading (lazy page-in)
  - `--lazy-mode on` — defer weight loading until first token
  - `-ot per_layer_token_embd=<redacted>` — offload token embedding to CPU
  - `--spec-type draft-mtp --spec-draft-n-max 2` — speculative decoding with a multi-token prediction draft head (2 draft tokens per step)
  - `--parallel 1 --slots --metrics` — single-slot with metrics endpoint
- **Systemd unit:** Same structure as above; overwrites `llama-server.service` and triggers a handler restart.

---

### `deploy-orin-rag.yml` — Qdrant + FastEmbed RAG API

**What it does:** Deploys a vector database and semantic search sidecar so Raphael can retrieve relevant documents before answering.

**Under the hood:**

- **Qdrant:** Runs as a Docker container (`raphael-qdrant`) with NVMe-backed storage at `/opt/raphael-rag/qdrant_storage`, exposed on port `6333`.
- **RAG API:** A FastAPI server (port `8002`) using `fastembed` with the `BAAI/bge-small-en-v1.5` model (384-dim, cosine distance). Collection: `homelab_knowledge`.
- **Endpoints:**
  - `POST /index` — accepts documents (with source, path, text, metadata) and deleted paths; supports `reset: true` to wipe the collection.
  - `POST /search` — semantic query with optional filters (`source`, `status`, `project`, `target_hw`).
- **Recent changes:** Incremental sync now sends deleted document paths; OtterWiki is included in `sync_rag`; Qdrant syncs on every commit.

---

### `deploy-orin-kokoro.yml` — Kokoro-82M TTS Sidecar

**What it does:** Deploys a text-to-speech server using the Kokoro-82M ONNX model with custom DSP (digital signal processing) for a distinctive voice.

**Under the hood:**

- **Model:** Downloads `kokoro-v1.0.onnx` and `voices-v1.0.bin` from GitHub releases to `/opt/raphael-multimodal/tts/kokoro/`.
- **DSP:** Writes `raphael_dsp.json` with mathematically fitted parameters (pitch lift 1.08, pre-emphasis 0.085, three-tap delay with specific gains, stereo width 6.8 ms, MSE loss 0.201).
- **Server:** FastAPI app on port `8880` — loads Kokoro ONNX model, applies DSP post-processing, returns WAV audio.
- **Dependencies:** Installed in `/opt/raphael-multimodal/venv` via pip (`kokoro-onnx`, `soundfile`).

---

## Data Flow Summary

```
User Query → raphael-web (ai-master)
  → raphael-router (orin-nano)
    → RAG search (agx-orin:8002) → Qdrant (agx-orin:6333)

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 03:53 PM EST.*
