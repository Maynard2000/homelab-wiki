# Deployment Playbook Reference

This page documents every Ansible playbook in the `homelab-iac` repository, what each installs, how the service works in plain English, and how the pieces are wired together on the Jetson AGX Orin node.

---

## Node Inventory

| Node (`hostname` / IP) | Role | Key Services |
|---|---|---|
| `ai-master` (`${INVENTORY.ai-master.ip}`) | Control Plane | `raphael-web`, Ansible controller |
| `orin-nano` (`${INVENTORY.orin-nano.ip}`) | Sensory & RAG Hub | `raphael-router`, STT/TTS, Qdrant, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` (`${INVENTORY.maynard-Z170N-Gaming-5.ip}`) | Tier-1 Fast Tactician | `llama-server` (bare-metal GPU) |
| `agx-orin` (`${INVENTORY.agx-orin.ip}`) | Tier-2 Deep Strategist | `llama-server`, Qdrant, RAG API, Kokoro TTS |
| `pihole` (`${INVENTORY.pihole.ip}`) | Infra / DNS / PXE | `pihole-FTL`, `caddy`, `cloudflared` |
| `sandbox` (`${INVENTORY.sandbox.ip}`) | CI / Staging | Ansible `--check --diff` |
| `appliance` (`${INVENTORY.appliance.ip}`) | Diskless PXE Worker | Alpine Linux, `distcc` |
| `worker-01` (`${INVENTORY.worker-01.ip}`) | Diskless PXE Worker | Alpine Linux, `distcc` |

**Hardware (agx-orin):** NVIDIA Jetson AGX Orin Developer Kit · aarch64 · 32 GB RAM · NVMe storage · Ubuntu 26.04.1 LTS · Docker enabled.

All services run as user `maynard`. All playbooks use `become: true` for privileged operations.

---

## Playbook Catalog

| Playbook | Target | Purpose |
|---|---|---|
| `deploy-orin-llm.yml` | agx-orin | Build llama.cpp, deploy Qwen2.5-32B |
| `deploy-agx-llamacpp-qwen4.yml` | agx-orin | Deploy Qwen4-35B-A3B with CUDA opts |
| `deploy-orin-rag.yml` | agx-orin | Qdrant container + FastEmbed RAG API |
| `deploy-orin-kokoro.yml` | agx-orin | Kokoro-82M ONNX TTS + DSP |
| `migrate-tier0-to-orin-nano.yml` | orin-nano | Tier-0 sensory, voice, RAG sidecars |

---

## LLM Inference — llama-server

### `deploy-orin-llm.yml` — Qwen2.5-32B

**What gets installed:**

- Clones `llama.cpp` from GitHub, compiles with CUDA targeting Orin's SM 87 architecture (`-DCMAKE_CUDA_ARCHITECTURES=87`).
- Downloads **Qwen2.5-32B-Instruct Q4_K_M** GGUF model (~19.8 GB) from Hugging Face into `/opt/models/`.
- Creates a 16 GB NVMe swapfile at `/swapfile` for unified memory headroom.
- Writes a `llama-server.service` systemd unit listening on port **8080** with a context size of **24576** tokens.

**How it works:** The playbook is idempotent — it checks whether the swapfile and git repo already exist before acting. Compilation only triggers on `git_llama.changed`. The systemd unit runs as `maynard`, depends on `network-online.target` and `jetson-clocks.service`, and auto-restarts on failure (`Restart=always`, `RestartSec=5`).

### `deploy-agx-llamacpp-qwen4.yml` — Qwen4-35B-A3B

**What gets installed:**

- Deploys **Qwen4-35B-A3B** (UD-IQ4_XS quantization, split across two GGUF shards) from `/opt/models/UD-IQ4_XS/`.
- Same port **8080**, context size **32768**.

**Key CUDA optimizations:**

- `-ngl 99` — offload all layers to GPU
- `-ctk q8_0` / `-ctv q8_0` — quantized key/value cache tensors (saves memory)
- `-fa on` — flash attention enabled
- `--spec-type draft-mtp` — speculative decoding with multi-token prediction
- `--spec-draft-n-max 2` — up to 2 draft tokens per step
- `--load-mode mmap` / `--lazy-mode on` — memory-mapped lazy loading
- `--parallel 1` / `--slots` / `--metrics` — single-slot with metrics endpoint

---

## RAG Knowledge Base — Qdrant + FastEmbed

### `deploy-orin-rag.yml`

**What gets installed:**

- **Qdrant** vector database runs as a Docker container (`raphael-qdrant`) on port **6333**, with persistent storage mounted at `/opt/raphael-rag/qdrant_storage`.
- A Python venv at `/opt/raphael-rag/venv` with FastAPI, Uvicorn, `qdrant-client`, and `fastembed`.
- A RAG server (`server.py`) on port **8002** using the **BAAI/bge-small-en-v1.5** embedding model (384-dim vectors, cosine distance).

**How it works:** The server auto-creates a `homelab_knowledge` collection on startup. It exposes endpoints for indexing documents (with incremental sync and deletion support), semantic search with optional filters (`source`, `status`, `project`, `target_hw`), and collection reset. Recent commits added deleted-document path handling during incremental sync and OtterWiki inclusion.

---

## Text-to-Speech — Kokoro-82M

### `deploy-orin-kokoro.yml`

**What gets installed:**

- **Kokoro-82M** ONNX model + voices bundle downloaded into `/opt/raphael-multimodal/tts/kokoro/`.
- `kokoro-onnx` and `soundfile` Python packages in the multimodal venv.
- A FastAPI TTS server on port **8880** with mathematically fitted "Great Sage Crystalline DSP" parameters (pitch lift, pre-emphasis, multi-tap reverb, stereo widening).

**How it works:** The server lazily loads the Kokoro model on first request, applies DSP post-processing via NumPy, and returns WAV audio. DSP parameters are stored in `raphael_dsp.json` with an MSE loss of 0.20101.

---

## Service Port Summary

| Service | Port | Protocol |
|---|---|---|
| `llama-server` | 8080 | HTTP (OpenAI-compat) |
| Qdrant | 6333 | HTTP/gRPC |
| RAG API | 8002 | HTTP |
| Kokoro TTS | 8880 | HTTP |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **GGUF** | GPT-Generated Unified Format | The quantized model file format used by llama.cpp; enables running large LLMs on constrained hardware. |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's GPU computing platform; all inference and embedding models here are GPU-accelerated. |
| **SM 87** | Streaming Multiprocessor 8.7 | The compute capability of the Jetson AGX Orin GPU; compilation must target this architecture

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 09:34 AM EST.*
