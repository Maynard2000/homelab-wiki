# Tier-0 Router Service

## Overview

The Tier-0 Router is the fast-triage LLM service running on the **Orin Nano** node. It provides low-latency, lightweight language-model inference using a quantized Qwen2.5-3B model served via `llama-server` from the llama.cpp project. Its role is to act as a quick-response "router" — the first brain that triages incoming requests before they are escalated to larger models or specialized sidecars.

---

## 1. What Is Installed and Configured

| Component | Detail |
|-----------|--------|
| **Host** | `orin-nano` (ARM64, NVIDIA Jetson Orin Nano) |
| **Model** | `Qwen2.5-3B-Instruct-Q4_K_M.gguf` |
| **Model Source** | Hugging Face (`Qwen/Qwen2.5-3B-Instruct-GGUF`) |
| **Inference Engine** | `llama-server` (precompiled ARM64 SM87 binaries) |
| **Listen Port** | `8085` (all interfaces, `0.0.0.0`) |
| **Context Window** | 8192 tokens |
| **GPU Layers** | 99 (full offload to GPU) |
| **Systemd Unit** | `raphael-router.service` |
| **User** | `maynard` |
| **Binary Path** | `/opt/llama.cpp/build/bin/llama-server` |
| **Model Path** | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` |

---

## 2. What Each Component Does in Plain English

### The Router LLM (Qwen2.5-3B)

A 3-billion-parameter instruction-tuned language model, quantized to 4-bit (Q4_K_M) to fit comfortably in the Orin Nano's memory budget while still delivering useful reasoning. It answers: *"What should we do with this request?"* — routing tasks to the appropriate downstream service (voice, RAG, or a larger model) without the latency cost of a 32B-parameter model.

### llama-server

The HTTP inference server from llama.cpp. It loads the GGUF model into GPU VRAM (all 99 layers offloaded), exposes an OpenAI-compatible API on port `8085`, and handles token generation with an 8192-token context window.

### raphael-router.service

A systemd unit that ensures the router is always running. It sets `LD_LIBRARY_PATH` to include both the llama.cpp build directory and CUDA libraries, runs as user `maynard`, and auto-restarts on failure with a 5-second delay.

---

## 3. How It Is Deployed and Wired Together

### Deployment Pipeline (Two-Playbook Architecture)

The deployment uses a **build-once, deploy-many** pattern split across two Ansible playbooks:

**Playbook 1 — Package from `agx-orin` (`192.168.1.117`):**

- Archives `/opt/llama.cpp/build/bin` into `/tmp/llama-bin-orin.tar.gz` on the AGX Orin (which has the same ARM64 SM87 architecture)
- Fetches the archive to the control plane at `/tmp/llama-bin-orin.tar.gz`

**Playbook 2 — Deploy to `orin-nano` (`deploy_tier0_router.yml`):**

1. Creates directories `/opt/llama.cpp/build` and `/opt/models` (owned by `maynard`)
2. Unarchives the precompiled ARM64 binaries into `/opt/llama.cpp/build/`
3. Downloads the Qwen2.5-3B Q4_K_M GGUF model from Hugging Face (300s timeout)
4. Writes the `raphael-router.service` systemd unit file
5. Enables and starts the service with `daemon_reload`

### Systemd Unit Details

```ini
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
```

### Data Flow

```
Incoming request → orin-nano:8085 (llama-server)
  → Qwen2.5-3B triages intent
  → Routes to downstream service:
      • agx-orin:8080  (Qwen2.5-32B deep reasoning)
      • agx-orin:8082  (Qwen2.5-VL-7B vision)
      • orin-nano:8001 (STT sidecar)
      • orin-nano:8880 (TTS sidecar)
      • orin-nano:8002 (RAG API)
```

### Key Ports on the Orin Nano Ecosystem

| Service | Port | Unit / Process |
|---------|------|----------------|
| Tier-0 Router | `8085` | `raphael-router.service` |
| STT (Whisper) | `8001` | FastAPI/uvicorn |
| TTS (Kokoro) | `8880` | FastAPI/uvicorn |
| RAG API | `8002` | FastAPI/uvicorn |
| Qdrant Vector DB | `6333` | Qdrant server |

The Tier-0 Router is the **entry point** for all LLM-driven triage. It runs persistently via systemd, auto-restarts on crash, and serves as the low-latency front door before requests are escalated to heavier compute on `agx-orin` or specialized sidecars on the same Orin Nano node.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 06:28 AM EST.*
