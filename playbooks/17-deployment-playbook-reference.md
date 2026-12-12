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

1. **Swap headroom** — Creates a 16 GB NVMe swapfile at `/swapfile` (mode `0600`), formats it, and adds it to `/etc/fstab`. This prevents OOM kills when the 32B model's KV-cache exceeds physical RAM during long-context inference.
2. **Build dependencies** — Installs `git`, `cmake`, `build-essential`, `libcurl4-openssl-dev`, and `curl` via `apt`.
3. **Clone & compile** — Clones `llama.cpp` master into `/opt/llama.cpp`, then runs CMake with `-DGGML_CUDA=ON -DCMAKE_CUDA_ARCHITECTURES=87` to target the Orin's Ampere GPU. Builds only the `llama-server` target using all available vCPUs.
4. **Model download** — Fetches the Q4_K_M quantized GGUF from Hugging Face into `/opt/models/` (1-hour timeout).
5. **Systemd unit** — Writes `/etc/systemd/system/llama-server.service` running as `maynard`, bound to `0.0.0.0:8080`, with `Restart=always` and `RestartSec=5`. Depends on `network-online.target` and `jetson-clocks.service`.

**Key flags:** `-ngl 99` (offload all layers to GPU), `-c 24576` (24K context window), `-ctk q8_0 -ctv q8_0` (quantized KV-cache to save memory), `-fa on` (flash attention), `--load-mode mmap` (memory-mapped model loading).

---

### `deploy-agx-llamacpp-qwen4.yml` — Deploy Qwen4-35B-A3B

**What it does:** Deploys the newer Qwen4-35B-A3B model (a Mixture-of-Experts variant) using a pre-existing `llama.cpp` build. This playbook skips compilation and focuses on systemd configuration.

**Step-by-step:**

1. **Ownership** — Ensures `/opt/models` is owned by `maynard` recursively.
2. **Systemd unit** — Writes a new `llama-server.service` pointing to the multi-part GGUF at `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`.
3. **Enable & start** — Reloads systemd daemon, enables the service at boot, starts it immediately.

**Key flags:** `-c 32768` (32K context), `--spec-type draft-mtp --spec-draft-n-max 2` (speculative decoding with Multi-Token Prediction drafts), `--parallel 1 --slots --metrics` (single-slot with metrics endpoint), `-ot per_layer_token_embd=<redacted>` (offload token embedding to CPU).

**Handler:** A `Restart llama-server` handler triggers on unit file change, performing `daemon_reload` + `state: restarted`.

---

### `deploy-orin-rag.yml` — Qdrant + FastEmbed RAG API

**What it does:** Deploys a vector database and semantic search sidecar on the AGX Orin's NVMe storage.

**Step-by-step:**

1. **Directories** — Creates `/opt/raphael-rag/`, `qdrant_storage/`, and `cache/` owned by `maynard`.
2. **Qdrant container** — Runs `qdrant/qdrant:latest` in Docker with `--restart unless-stopped`, mapping port `6333` and bind-mounting NVMe storage. Idempotent: checks if container exists before creating.
3. **Python venv** — Creates a virtualenv at `/opt/raphael-rag/venv`, installs `fastapi`, `uvicorn[standard]`, `qdrant-client`, and `fastembed`.
4. **RAG server** — Writes `server.py` implementing:
   - **Collection:** `homelab_knowledge` with 384-dim cosine vectors (BAAI/bge-small-en-v1.5 model).
   - **Index endpoint:** Accepts documents with source, path, text, and metadata. Supports incremental sync with deleted document paths (per recent commit `dfe0085`).
   - **Search endpoint:** Semantic search with optional filters on `source`, `status`, `project`, `target_hw`.
   - **Reset:** Full collection wipe via `reset: true` flag.

**Data flow:** Documents are chunked, embedded locally via FastEmbed (no external API), and stored in Qdrant. The `sync_rag` process (recently updated to include OtterWiki per commit `aafa184`) pushes wiki content here on every commit.

---

### `deploy-orin-kokoro.yml` — Kokoro-82M TTS Sidecar

**What it does:** Deploys a text-to-speech service using the Kokoro-82M ONNX model with custom DSP (digital signal processing) parameters tuned for the "Great Sage Crystalline" voice profile.

**Step-by-step:**

1. **Directories** — Creates `/opt/raphael-multimodal/tts/kokoro/

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 04:37 AM EST.*
