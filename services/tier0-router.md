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

### Systemd Unit (`raphael-router.service`)

A simple service unit that runs `llama-server` as user `maynard`, sets the correct `LD_LIBRARY_PATH` for CUDA and llama.cpp shared libraries, and ensures the process starts after network is available. It is enabled at boot (`WantedBy=multi-user.target`) and configured with `Restart=always` / `RestartSec=5` for resilience.

---

## 3. How It Is Deployed and Wired Together

### Deployment Flow (Two-Playbook Architecture)

The Tier-0 stack is deployed via two Ansible playbooks that work in concert:

| Playbook | Target Host | Purpose |
|----------|-------------|---------|
| `deploy_tier0_router.yml` | `agx-orin` → `orin-nano` | Package binaries, deploy router LLM |
| `migrate-tier0-to-orin-nano.yml` | `orin-nano` | Deploy STT, TTS, and RAG sidecars alongside the router |

**Step-by-step for the router specifically:**

1. **Archive on AGX Orin** — The playbook archives `/opt/llama.cpp/build/bin` into `/tmp/llama-bin-orin.tar.gz` (gzipped tar).
2. **Fetch to Control Plane** — `ansible.builtin.fetch` pulls the archive to the Ansible control node at `/tmp/llama-bin-orin.tar.gz`.
3. **Create directories on Orin Nano** — `/opt/llama.cpp/build` and `/opt/models` are created with owner `maynard`, mode `0755`.
4. **Unarchive binaries** — The tarball is extracted into `/opt/llama.cpp/build/` on the Orin Nano.
5. **Download model** — The Qwen2.5-3B Q4_K_M GGUF file is fetched from Hugging Face (`https://huggingface.co/Qwen/Qwen2.5-3B-Instruct-GGUF/resolve/main/qwen2.5-3b-instruct-q4_k_m.gguf`) to `/opt/models/` with a 300-second timeout.
6. **Install systemd unit** — The `raphael-router.service` file is written to `/etc/systemd/system/`.
7. **Enable and start** — `daemon_reload`, `enabled: true`, `state: started`.

### Port Map (All Tier-0 Services on Orin Nano)

| Service | Port | Protocol | Systemd Unit |
|---------|------|----------|--------------|
| Router LLM (llama-server) | `8085` | HTTP | `raphael-router.service` |
| STT (faster-whisper) | `8001` | HTTP | `raphael-stt` |
| TTS (Kokoro) | `8880` | HTTP | `raphael-tts` |
| RAG API | `8002` | HTTP | `raphael-rag` |
| Qdrant (vector DB) | `6333` | HTTP/gRPC | (managed within RAG) |

### Data Flow

```
User Request
    │
    ▼
Tier-0 Router (port 8085)  ─── triages intent
    │
    ├──► STT Sidecar (port 8001)     — speech-to-text via faster-whisper
    ├──► TTS Sidecar (port 8880)     — text-to-speech via Kokoro-82M ONNX
    └──► RAG Sidecar (port 8002)     — retrieval-augmented generation via Qdrant
```

The router receives all incoming requests first. Based on its classification, it forwards work to the appropriate sidecar. The STT sidecar uses a `small.en` Whisper model with `int8` compute and a custom homelab vocabulary prompt (covering terms like "Raphael", "SeaweedFS", "Proxmox", etc.) to improve transcription accuracy for domain-specific language. The TTS sidecar runs Kokoro-82M with custom DSP parameters (pitch lift, pre-emphasis, multi-tap reverb) written to `raphael_dsp.json`. The RAG sidecar maintains its own Qdrant vector store at `/opt/raphael-rag/qdrant_storage`.

### Migration from AGX Orin

The `migrate-tier0-to-orin-nano.yml` playbook also includes a **decommission** play targeting `agx-orin` that stops and disables the `raphael-stt`, `raphael-tts`, and `raphael-rag` services on the AGX Orin (with `failed_when: false` for idempotency). This cleanly moves the entire Tier-0 workload from the AGX Orin to the Orin Nano, consolidating edge inference on a single compact device.

### Health Verification

After deployment, the playbook polls each sidecar's `/health` endpoint (up to 10 retries with 2-second delays) to confirm all services are responsive before declaring success. The router itself is verified implicitly by systemd reaching the `started` state.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 03:16 PM EST.*
