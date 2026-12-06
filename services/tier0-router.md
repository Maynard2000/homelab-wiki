# Tier-0 Router Service

## Overview

The Tier-0 Router is the fast-triage LLM service running on the **Orin Nano** node. It provides low-latency, lightweight language-model inference using a quantized Qwen2.5-3B model served via `llama-server` from the llama.cpp project. Its role in the homelab architecture is to act as a quick-response "router" — the first brain that triages incoming requests before they are escalated to larger models or specialized sidecars.

---

## 1. What Is Installed and Configured

| Component | Detail |
|-----------|--------|
| **Host** | `orin-nano` (ARM64, NVIDIA Jetson Orin Nano) |
| **Model** | `Qwen2.5-3B-Instruct-Q4_K_M.gguf` |
| **Model Source** | Hugging Face (`Qwen/Qwen2.5-3B-Instruct-GGUF`) |
| **Inference Engine** | `llama-server` (precompiled ARM64 SM87 binaries) |
| **Binary Origin** | Built on `agx-orin`, archived, fetched to control plane, then deployed |
| **Listen Port** | `8085` (all interfaces, `0.0.0.0`) |
| **Context Window** | 8192 tokens |
| **GPU Layers** | 99 (full offload to GPU) |
| **Systemd Unit** | `raphael-router.service` |
| **User** | `maynard` |
| **Binary Path** | `/opt/llama.cpp/build/bin/llama-server` |
| **Model Path** | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` |
| **Library Path** | `LD_LIBRARY_PATH` includes `/opt/llama.cpp/build/bin` and `/usr/local/cuda/lib64` |

---

## 2. What Each Component Does in Plain English

### The Router LLM (Qwen2.5-3B)

This is a 3-billion-parameter instruction-tuned language model, quantized to 4-bit (Q4_K_M) to fit comfortably in the Orin Nano's memory budget while still delivering useful reasoning. It answers the question: *"What should we do with this request?"* — routing tasks to the appropriate downstream service (voice, RAG, or a larger model) without the latency cost of a heavyweight model.

### llama-server

The HTTP inference server from the llama.cpp project. It loads the GGUF model file, exposes an OpenAI-compatible API on port 8085, and handles token generation with full GPU acceleration (`--n-gpu-layers 99`). It restarts automatically on failure with a 5-second backoff.

### Precompiled Binary Pipeline

Rather than compiling llama.cpp on the Orin Nano (slow, error-prone), the playbook builds binaries on the more powerful **AGX Orin**, archives them into `/tmp/llama-bin-orin.tar.gz`, fetches the archive to the Ansible control plane, then pushes and unpacks it on the Orin Nano. This guarantees the ARM64 SM87 instruction set is correctly targeted and avoids redundant compilation.

---

## 3. How It Is Deployed and Wired Together

### Deployment Playbook: `deploy_tier0_router.yml`

The playbook runs in two logical stages:

**Stage 1 — Package from AGX Orin:**

| Step | Action |
|------|--------|
| Archive | Compresses `/opt/llama.cpp/build/bin` on `agx-orin` into `/tmp/llama-bin-orin.tar.gz` |
| Fetch | Pulls the archive to the Ansible control plane at `/tmp/llama-bin-orin.tar.gz` |

**Stage 2 — Deploy to Orin Nano:**

| Step | Action |
|------|--------|
| Directories | Creates `/opt/llama.cpp/build` and `/opt/models` (owner: `maynard`, mode `0755`) |
| Unarchive | Extracts precompiled binaries into `/opt/llama.cpp/build/` |
| Model Download | Fetches `Qwen2.5-3B-Instruct-Q4_K_M.gguf` from Hugging Face to `/opt/models/` (300s timeout) |
| Systemd Unit | Writes `/etc/systemd/system/raphael-router.service` |
| Enable & Start | Reloads daemon, enables at boot, starts immediately |

### Systemd Unit Details

```ini
[Unit]
Description=Raphael Tier-0 Fast Triage Router (Qwen2.5-3B)
After=network.target

[Service]
Type=simple
User=maynard
WorkingDirectory=/opt/llama.cpp/build/bin
Environment="LD_LIBRARY_PATH=/opt/llama.cpp/build/bin:/usr/local/cuda/lib64"
ExecStart=/opt/llama.cpp/build/bin/llama-server \
  -m /opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf \
  --host 0.0.0.0 --port 8085 \
  --ctx-size 8192 --n-gpu-layers 99
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

Key flags:
- `--host 0.0.0.0` — listens on all interfaces (reachable via Tailscale or LAN)
- `--port 8085` — the canonical router endpoint
- `--ctx-size 8192` — 8K token context window
- `--n-gpu-layers 99` — offloads all layers to the Jetson GPU (CUDA)
- `Restart=always` / `RestartSec=5` — self-healing on crash

### Data Flow

```
Client Request
      │
      ▼
raphael-router (port 8085)  ◄── Qwen2.5-3B triage decision
      │
      ├──► raphael-stt   (port 8001) — speech-to-text
      ├──► raphael-tts   (port 8880) — text-to-speech (Kokoro)
      └──► raphael-rag   (port 8002) — retrieval-augmented generation
```

The router sits at the top of the Tier-0 stack. The companion playbook `migrate-tier0-to-orin-nano.yml` deploys the three sidecar services (STT, TTS, RAG) on the same Orin Nano node, each with its own systemd unit and health endpoint. After confirming those services are healthy, the playbook decommissions the old sidecar instances from the AGX Orin.

### Port Map (Orin Nano Tier-0 Services)

| Service | Port | Systemd Unit |
|---------|------|--------------|
| Router LLM | 8085 | `raphael-router.service` |
| STT (Whisper) | 8001 | `raphael-stt` |
| TTS (Kokoro) | 8880 | `raphael-tts` |
| RAG API | 8002 | `raphael-rag` |
| Qdrant (vector DB) | 6333 | *(internal)* |

All services run as user `maynard`, are enabled at boot, and expose `/health` endpoints for verification.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 22:07 UTC.*
