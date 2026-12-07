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

Rather than compiling llama.cpp on the Orin Nano (slow, error-prone), the playbook builds binaries on the more powerful **AGX Orin**, archives them into `/tmp/llama-bin-orin.tar.gz`, fetches the archive to the Ansible control plane, then pushes and unpacks it on the Orin Nano. This guarantees the ARM64 SM87 instruction set is correctly targeted without requiring a native build toolchain on the smaller device.

---

## 3. How It Is Deployed and Wired Together

### Deployment Playbook: `deploy_tier0_router.yml`

The playbook runs in two phases across two hosts:

**Phase 1 — Package from AGX Orin (`hosts: agx-orin`)**

1. **Archive** `/opt/llama.cpp/build/bin` into `/tmp/llama-bin-orin.tar.gz` (gzip format).
2. **Fetch** the archive to the Ansible control plane at `/tmp/llama-bin-orin.tar.gz` (flat copy).

**Phase 2 — Deploy to Orin Nano (`hosts: orin-nano`, `become: true`)**

| Step | Task | Detail |
|------|------|--------|
| 1 | Create directories | `/opt/llama.cpp/build` and `/opt/models` owned by `maynard` |
| 2 | Unarchive binaries | `/tmp/llama-bin-orin.tar.gz` → `/opt/llama.cpp/build/` |
| 3 | Download model | `https://huggingface.co/Qwen/Qwen2.5-3B-Instruct-GGUF/resolve/main/qwen2.5-3b-instruct-q4_k_m.gguf` → `/opt/models/` (300s timeout) |
| 4 | Install systemd unit | Writes `/etc/systemd/system/raphael-router.service` |
| 5 | Enable & start | `daemon_reload: true`, `enabled: true`, `state: started` |

A **handler** (`Restart raphael-router`) triggers a service restart if the unit file changes.

### Systemd Unit: `raphael-router.service`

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
- `--host 0.0.0.0 --port 8085` — listens on all interfaces, reachable cluster-wide.
- `--ctx-size 8192` — 8K token context window.
- `--n-gpu-layers 99` — offloads all layers to GPU (CUDA).
- `Restart=always / RestartSec=5` — self-healing with a 5-second cooldown.

### Data Flow

```
Client Request
      │
      ▼
┌─────────────────────────────────────────────┐
│  orin-nano :8085  (llama-server)            │
│  Qwen2.5-3B-Instruct-Q4_K_M                │
│  Full GPU offload, 8K context              │
│  → Triage decision / fast response         │
└─────────────────────────────────────────────┘
      │  (escalation if needed)
      ▼
  Downstream sidecars (STT :8001, TTS :8880, RAG :8002)
```

The router sits at the front of the Tier-0 stack on the Orin Nano. The companion playbooks (`migrate-tier0-to-orin-nano.yml`) deploy the STT, TTS, and RAG sidecars alongside it on the same node, each with its own systemd unit and port. The router's output determines which sidecar (if any) handles the request next.

### Port Map on Orin Nano

| Service | Port | Systemd Unit |
|---------|------|--------------|
| Router LLM | 8085 | `raphael-router` |
| STT (Whisper) | 8001 | `raphael-stt` |
| TTS (Kokoro) | 8880 | `raphael-tts` |
| RAG API | 8002 | `raphael-rag` |
| Qdrant (vector DB) | 6333 | (internal) |

All services run as user `maynard`, are enabled at boot, and expose `/health` endpoints for verification.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 03:57 AM EST.*
