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

The `llama-server` binary from the llama.cpp project exposes an OpenAI-compatible HTTP API. It loads the GGUF model file, offloads all layers to the GPU (`--n-gpu-layers 99`), and listens on port `8085` for inference requests. It handles tokenization, context management (8192 tokens), and response generation.

### raphael-router.service

A systemd unit that ensures the router is always running. It starts on boot (`WantedBy=multi-user.target`), runs as user `maynard`, and automatically restarts after 5 seconds if it crashes (`Restart=always`, `RestartSec=5`).

---

## 3. How It Is Deployed and Wired Together

### Deployment Pipeline (deploy_tier0_router.yml)

The Ansible playbook uses a **two-host build-and-deploy pattern**:

1. **Build on `agx-orin`** — The playbook first archives the precompiled `/opt/llama.cpp/build/bin` directory on the AGX Orin (which has a full CUDA toolchain) into `/tmp/llama-bin-orin.tar.gz`, then fetches it to the control plane.

2. **Deploy on `orin-nano`** — The tarball is unarchived into `/opt/llama.cpp/build/` on the Orin Nano. The Qwen2.5-3B GGUF model is downloaded from Hugging Face to `/opt/models/`. The systemd unit file is written to `/etc/systemd/system/raphael-router.service`, then enabled and started.

### Data Flow

```
Client Request → orin-nano:8085 (llama-server)
                    ↓
              Qwen2.5-3B triage decision
                    ↓
         Route to downstream service
         (STT :8001, TTS :8880, RAG :8002, or AGX Orin :8080)
```

### Co-located Services on Orin Nano

The Orin Nano also hosts Tier-0 sidecars deployed via `migrate-tier0-to-orin-nano.yml`:

| Service | Port | Role |
|---------|------|------|
| STT (faster-whisper) | `8001` | Speech-to-text transcription |
| TTS (Kokoro-82M) | `8880` | Text-to-speech synthesis |
| Qdrant | `6333` | Vector store for RAG |
| RAG API | `8002` | Retrieval-augmented generation |

These sidecars run in a shared Python venv at `/opt/raphael-multimodal/venv` and are orchestrated alongside the router to form the complete Tier-0 sensory and response stack on the edge device.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 03:22 AM EST.*
