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

The HTTP inference server from llama.cpp. It loads the GGUF model into GPU VRAM (all 99 layers offloaded), exposes an OpenAI-compatible API on port `8085`, and handles token generation with an 8192-token context window. It binds to `0.0.0.0` so any node on the LAN can reach it.

### raphael-router.service

A systemd unit that ensures `llama-server` starts on boot, runs as user `maynard`, sets `LD_LIBRARY_PATH` to include both the llama.cpp build directory and `/usr/local/cuda/lib64` (for CUDA runtime access on the Jetson), and auto-restarts with a 5-second backoff on failure.

---

## 3. How It Is Deployed and Wired Together

### Deployment Pipeline (Ansible)

The service is deployed via the **`deploy_tier0_router.yml`** playbook, which runs in two phases:

1. **Package binaries from `agx-orin`** — The playbook first archives `/opt/llama.cpp/build/bin` on the AGX Orin (which has the precompiled ARM64 SM87 binaries), fetches the tarball to the control plane, then ships it to `orin-nano`.

2. **Deploy on `orin-nano`** — On the target node it:
   - Creates `/opt/llama.cpp/build` and `/opt/models` directories (owned by `maynard`)
   - Unarchives the precompiled binaries into the build directory
   - Downloads the Qwen2.5-3B Q4_K_M GGUF from Hugging Face
   - Writes the `raphael-router.service` systemd unit file
   - Enables and starts the service

### Data Flow

```
Client Request
  → orin-nano:8085 (llama-server / Qwen2.5-3B)
    → Triage decision
      → agx-orin:8080 (Qwen2.5-32B, deep reasoning)
      → orin-nano:8001 (STT sidecar)
      → orin-nano:8880 (TTS sidecar)
      → orin-nano:8002 (RAG API)
```

The router sits at the front of the request pipeline. It classifies intent and forwards to the appropriate backend. The AGX Orin (`agx-orin`, `192.168.1.117`) hosts the heavier 32B model on port `8080` for tasks requiring deep strategic reasoning.

### Key Ports on orin-nano

| Service | Port | Unit |
|---------|------|------|
| Tier-0 Router (Qwen2.5-3B) | `8085` | `raphael-router.service` |
| STT (faster-whisper) | `8001` | — |
| TTS (Kokoro) | `8880` | — |
| RAG API | `8002` | — |
| Qdrant (vector DB) | `6333` | — |

### Environment & Library Path

The systemd unit sets:

```
LD_LIBRARY_PATH=/opt/llama.cpp/build/bin:/usr/local/cuda/lib64
```

This ensures the Jetson's CUDA runtime libraries are found at startup — critical for GPU-accelerated inference on ARM64.

### Restart Policy

- `Restart=always` with `RestartSec=5` — if the process crashes or is OOM-killed, systemd waits 5 seconds and relaunches it automatically.
- `After=network.target` — the service won't start until networking is up, preventing bind failures on boot.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 03:47 PM EST.*
