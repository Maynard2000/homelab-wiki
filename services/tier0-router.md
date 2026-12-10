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

A systemd unit that ensures the router is always running. It sets `LD_LIBRARY_PATH` to include the llama.cpp build directory and CUDA libraries, runs as user `maynard`, and restarts automatically after 5 seconds on failure (`Restart=always`).

---

## 3. How It Is Deployed and Wired Together

### Deployment Pipeline

The service is provisioned by the Ansible playbook **`deploy_tier0_router.yml`**, which executes in two plays:

1. **Play 1 — Package binaries from `agx-orin` (`192.168.1.117`)**
   - Archives `/opt/llama.cpp/build/bin` into `/tmp/llama-bin-orin.tar.gz` on the AGX Orin (which has the same ARM64 SM87 architecture).
   - Fetches the archive to the Ansible control plane via `ansible.builtin.fetch`.

2. **Play 2 — Deploy to `orin-nano`**
   - Creates `/opt/llama.cpp/build` and `/opt/models` directories (owned by `maynard`).
   - Unarchives the precompiled ARM64 SM87 binaries into the build directory.
   - Downloads the Qwen2.5-3B Q4_K_M GGUF model from Hugging Face (`huggingface.co/Qwen/Qwen2.5-3B-Instruct-GGUF`) with a 300-second timeout.
   - Writes the `raphael-router.service` systemd unit file to `/etc/systemd/system/`.
   - Enables and starts the service with `daemon_reload: true`.

### Data Flow

```
Client Request
      │
      ▼
orin-nano:8085 (llama-server / Qwen2.5-3B)
      │
      ├──► Triage decision returned
      │
      └──► Escalation to:
            • agx-orin:8080 (Qwen2.5-32B, deep-strategist)
            • agx-orin:8082 (Qwen2.5-VL-7B, vision)
            • orin-nano:8001 (STT sidecar)
            • orin-nano:8880 (TTS sidecar)
            • orin-nano:8002 (RAG API)
```

### Key Ports on the Orin Nano Node

| Service | Port | Unit / Process |
|---------|------|----------------|
| Tier-0 Router (Qwen2.5-3B) | `8085` | `raphael-router.service` |
| STT (faster-whisper) | `8001` | FastAPI/Uvicorn |
| TTS (Kokoro-82M) | `8880` | FastAPI/Uvicorn |
| RAG API | `8002` | FastAPI/Uvicorn |
| Qdrant (vector DB) | `6333` | Qdrant server |

The Tier-0 Router is the **entry point** for all LLM requests hitting the Orin Nano. It triages and either responds directly or forwards to the heavier models on `agx-orin` or the specialized sidecars co-located on the same node.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 10:44 PM EST.*
