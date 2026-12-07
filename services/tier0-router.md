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

Rather than compiling llama.cpp on the Orin Nano (slow, error-prone), the playbook builds binaries on the more powerful **AGX Orin**, archives them into `/tmp/llama-bin-orin.tar.gz`, fetches the archive to the Ansible control plane, then pushes and unpacks it on the Orin Nano. This guarantees the ARM64 SM87 instruction set is correctly targeted without risking a broken build on the resource-constrained edge device.

---

## 3. How It Is Deployed and Wired Together

### Deployment Playbook: `deploy_tier0_router.yml`

The playbook runs in two stages across two hosts:

**Stage 1 — Package from AGX Orin:**
1. Archive `/opt/llama.cpp/build/bin` on `agx-orin` into `/tmp/llama-bin-orin.tar.gz` (gzipped).
2. Fetch the archive to the Ansible control plane at `/tmp/llama-bin-orin.tar.gz`.

**Stage 2 — Deploy to Orin Nano:**
1. Create directories `/opt/llama.cpp/build` and `/opt/models` (owned by `maynard`, mode `0755`).
2. Unarchive the precompiled binaries into `/opt/llama.cpp/build/`.
3. Download the Qwen2.5-3B Q4_K_M GGUF model from Hugging Face (300-second timeout).
4. Write the `raphael-router.service` systemd unit to `/etc/systemd/system/`.
5. Enable and start the service. A handler restarts it if the unit file changes.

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

Key points:
- **`--host 0.0.0.0 --port 8085`** — listens on all interfaces so other nodes on the network can reach it.
- **`--n-gpu-layers 99`** — offloads all transformer layers to the Jetson's GPU (CUDA).
- **`--ctx-size 8192`** — 8K token context window.
- **`Restart=always` / `RestartSec=5`** — self-healing; if the process crashes, systemd restarts it after 5 seconds.

### Data Flow

```
User Request
    │
    ▼
raphael-router (port 8085, Orin Nano)
    │  Triage: "What does this need?"
    │
    ├─► raphael-stt   (port 8001) — speech-to-text
    ├─► raphael-tts   (port 8880) — text-to-speech
    ├─► raphael-rag   (port 8002) — retrieval-augmented generation
    └─► Larger model on another node (escalation)
```

The router sits at the entry point. The companion sidecars (STT, TTS, RAG) are deployed on the same Orin Nano via the `migrate-tier0-to-orin-nano.yml` playbook, which also creates their directory structures, Python venvs, and systemd units (`raphael-stt`, `raphael-tts`, `raphael-rag`). All four services coexist on the Orin Nano, each on a distinct port, forming a self-contained Tier-0 edge stack.

### Port Map (Orin Nano)

| Service | Port | Protocol |
|---------|------|----------|
| raphael-router (LLM) | 8085 | HTTP (OpenAI-compatible) |
| raphael-stt (Whisper) | 8001 | HTTP (multipart audio) |
| raphael-tts (Kokoro) | 8880 | HTTP |
| raphael-rag (Qdrant + API) | 8002 | HTTP |

All services run as user `maynard`, are enabled at boot via `multi-user.target`, and are health-checked by the Ansible playbook after deployment (10 retries, 2-second delay on `/health` endpoints).

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 10:30 AM EST.*
