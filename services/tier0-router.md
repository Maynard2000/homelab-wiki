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

Rather than compiling llama.cpp on the Orin Nano (slow, error-prone), the playbook builds binaries on the more powerful **AGX Orin**, archives them into `/tmp/llama-bin-orin.tar.gz`, fetches the archive to the Ansible control plane, then pushes and unpacks it on the Orin Nano. This guarantees the ARM64 SM87 instruction set is correctly targeted without requiring a native build on the constrained device.

### Co-located Tier-0 Sidecars

The Orin Nano also hosts three companion services deployed by `migrate-tier0-to-orin-nano.yml`:

| Service | Port | Role |
|---------|------|------|
| `raphael-stt` | 8001 | Speech-to-text via faster-whisper (`small.en`, int8) |
| `raphael-tts` | 8880 | Text-to-speech via Kokoro-82M ONNX |
| `raphael-rag` | 8002 | Retrieval-augmented generation with Qdrant (port 6333) |

These sidecars share the same Python venv at `/opt/raphael-multimodal/venv` and are all managed as systemd units alongside the router.

---

## 3. How It Is Deployed and Wired Together

### Deployment Flow (deploy_tier0_router.yml)

The playbook executes in two host-targeted plays:

1. **Play 1 — `agx-orin`:** Archives `/opt/llama.cpp/build/bin` into `/tmp/llama-bin-orin.tar.gz`, then fetches it to the Ansible control plane (`/tmp/llama-bin-orin.tar.gz`).
2. **Play 2 — `orin-nano`:** Ensures directories exist, unarchives the binary tarball into `/opt/llama.cpp/build/`, downloads the GGUF model from Hugging Face (300-second timeout), writes the systemd unit file, and enables/starts the service.

### Systemd Unit (`raphael-router.service`)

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

Key points: `Restart=always` with a 5-second delay ensures resilience; `LD_LIBRARY_PATH` exposes both the llama.cpp shared libraries and CUDA runtime so the binary can offload to the Jetson GPU.

### Data Flow

```
Client Request
      │
      ▼
┌─────────────────────┐
│  raphael-router     │  :8085  (Qwen2.5-3B triage)
│  llama-server       │
└────────┬────────────┘
         │ routes to…
         ├──────────────► raphael-stt   :8001  (speech → text)
         ├──────────────► raphael-tts   :8880  (text → speech)
         └──────────────► raphael-rag   :8002  (knowledge retrieval)
                              │
                              ▼
                         Qdrant :6333
```

All services bind to `0.0.0.0` on the Orin Nano, making them reachable across the Tailscale mesh. The migration playbook (`migrate-tier0-to-orin-nano.yml`) also decommissions the old STT/TTS/RAG instances from the AGX Orin, stopping and disabling those systemd units to avoid duplicate listeners.

### Health Verification

After deployment, the playbook polls each sidecar's `/health` endpoint (up to 10 retries, 2-second delay) to confirm the service is live before declaring success. The router itself is validated implicitly by systemd reaching the `started` state.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 12:37 PM EST.*
