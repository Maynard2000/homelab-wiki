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

A systemd unit that ensures `llama-server` starts on boot, runs as user `maynard`, sets `LD_LIBRARY_PATH` to include the llama.cpp build directory and CUDA libraries, and auto-restarts on failure (5-second cooldown).

---

## 3. How It Is Deployed and Wired Together

### Deployment Pipeline (Ansible)

The service is deployed via the **`deploy_tier0_router.yml`** playbook in two phases:

1. **Binary packaging** — A first play targets `agx-orin` (`192.168.1.117`), archives `/opt/llama.cpp/build/bin` into a tarball, and fetches it to the control plane. This captures the precompiled ARM64 SM87 binaries built on the AGX Orin.

2. **Orin Nano deployment** — A second play targets `orin-nano` and:
   - Creates `/opt/llama.cpp/build` and `/opt/models` directories (owned by `maynard`).
   - Unarchives the precompiled binaries into the build directory.
   - Downloads `Qwen2.5-3B-Instruct-Q4_K_M.gguf` from Hugging Face.
   - Writes the `raphael-router.service` systemd unit file.
   - Enables and starts the service with `daemon_reload`.

### Systemd Unit Details

```ini
ExecStart=/opt/llama.cpp/build/bin/llama-server \
  -m /opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf \
  --host 0.0.0.0 --port 8085 \
  --ctx-size 8192 --n-gpu-layers 99
```

- **Restart policy:** `always` with 5-second delay.
- **Environment:** `LD_LIBRARY_PATH` includes `/opt/llama.cpp/build/bin` and `/usr/local/cuda/lib64`.

### Data Flow

```
Client Request → orin-nano:8085 (llama-server)
                    ↓
         Triage decision (route/answer)
                    ↓
    ┌───────────────┼───────────────┐
    ↓               ↓               ↓
  agx-orin:8080  orin-nano:8001  orin-nano:8002
  (32B deep      (STT sidecar)   (RAG API)
   strategist)
```

The router sits at the front of the request pipeline. Simple queries are answered directly; complex tasks are forwarded to the 32B model on `agx-orin`, voice transcription on port `8001`, or RAG retrieval on port `8002` — all co-located on the Orin Nano or AGX Orin per the `migrate-tier0-to-orin-nano.yml` playbook.

### Related Tier-0 Services on Orin Nano

| Service | Port | Unit / Process |
|---------|------|----------------|
| Router LLM | `8085` | `raphael-router.service` |
| STT (Whisper) | `8001` | FastAPI/Uvicorn |
| TTS (Kokoro) | `8880` | FastAPI/Uvicorn |
| RAG API | `8002` | FastAPI/Uvicorn |
| Qdrant (vector DB) | `6333` | Qdrant server |

All sidecars share a single Python venv at `/opt/raphael-multimodal/venv` and are deployed by the `migrate-tier0-to-orin-nano.yml` playbook alongside the router.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 09:35 AM EST.*
