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

Rather than compiling llama.cpp on the Orin Nano (slow, error-prone), the playbook builds binaries on the more powerful **AGX Orin**, archives them into `/tmp/llama-bin-orin.tar.gz`, fetches the archive to the Ansible control plane, then pushes and unpacks it on the Orin Nano. This guarantees the ARM64 SM87 instruction set is correctly targeted.

---

## 3. How It Is Deployed and Wired Together

### Deployment Flow (Ansible Playbook: `deploy_tier0_router.yml`)

```
agx-orin ──archive──▶ /tmp/llama-bin-orin.tar.gz
         ──fetch───▶ control plane /tmp/llama-bin-orin.tar.gz
                          │
                          ▼
orin-nano ◀──unarchive── /opt/llama.cpp/build/
          ◀──get_url──── /opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf
          ◀──copy─────── /etc/systemd/system/raphael-router.service
                          │
                          ▼
                   systemd enable + start
```

**Step-by-step:**

1. **Package on AGX Orin** — The playbook first targets `agx-orin`, archiving `/opt/llama.cpp/build/bin` into `/tmp/llama-bin-orin.tar.gz`, then fetches it flat to the control plane.
2. **Create directories on Orin Nano** — Ensures `/opt/llama.cpp/build` and `/opt/models` exist, owned by `maynard`.
3. **Unarchive binaries** — Extracts the tarball into `/opt/llama.cpp/build/`.
4. **Download model** — Pulls the Q4_K_M GGUF from Hugging Face with a 300-second timeout.
5. **Install systemd unit** — Writes `raphael-router.service` to `/etc/systemd/system/`.
6. **Enable and start** — Reloads daemon, enables at boot, starts immediately. A handler restarts the service if the unit file changes.

### Systemd Unit Detail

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

Key flags: `--host 0.0.0.0` binds all interfaces; `--n-gpu-layers 99` forces full GPU offload; `--ctx-size 8192` sets the context window.

### Relationship to Other Tier-0 Services on Orin Nano

The Orin Nano also hosts three companion sidecars deployed via `migrate-tier0-to-orin-nano.yml`:

| Service | Port | Systemd Unit | Function |
|---------|------|--------------|----------|
| **Router (this page)** | 8085 | `raphael-router` | Fast LLM triage |
| **STT** | 8001 | `raphael-stt` | Speech-to-text (faster-whisper `small.en`) |
| **TTS** | 8880 | `raphael-tts` | Text-to-speech (Kokoro-82M ONNX) |
| **RAG** | 8002 | `raphael-rag` | Retrieval-augmented generation (Qdrant on port 6333) |

All four services run as `maynard` on the Orin Nano. The migration playbook also decommissions the STT, TTS, and RAG sidecars from `agx-orin` after confirming health on the Orin Nano, consolidating Tier-0 workloads onto a single edge node.

### Data Flow Summary

```
User Request
    │
    ▼
raphael-router (:8085)  ─── triage decision ───▶  raphael-stt (:8001)
    │                                              raphael-tts (:8880)
    │                                              raphael-rag (:8002)
    ▼                                              (Qdrant :6333)
Response / Escalation
```

The router receives all incoming requests first, determines the appropriate handler, and either responds directly or delegates to the correct sidecar based on request type.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 18:13 UTC.*
