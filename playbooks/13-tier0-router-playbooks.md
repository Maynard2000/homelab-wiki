# Tier-0 Router & Appliance Playbooks

## Overview

The Tier-0 layer is the fast-triage and edge-compute stratum of the homelab. It comprises two distinct deployments: a **lightweight Alpine appliance node** (Raspberry Pi 4) that handles baseline network and system duties, and a **Tier-0 router LLM** running on the Orin Nano that provides sub-second intent classification before requests are escalated to heavier models. A companion migration playbook (`migrate-tier0-to-orin-nano.yml`) consolidates sensory, voice, and RAG sidecars onto the Orin Nano's NVMe storage, decommissioning them from the AGX Orin.

---

## 1. What Is Installed & Configured

### Appliance Node (Raspberry Pi 4)

| Attribute | Detail |
|-----------|--------|
| **Hostname** | `appliance` |
| **IP** | `192.168.1.167` |
| **Hardware** | Raspberry Pi 4 Model B Rev 1.5, 4 cores @ 1.5 GHz |
| **OS** | Alpine Linux (uses `apk`, OpenRC init) |
| **User** | `maynard` (passwordless sudo) |

**Installed packages:** `bash`, `curl`, `dnsmasq`, `dosfstools`, `e2fsprogs`, `git`, `iptables`, `openssh`, `openssh-client`, `openssl`, `py3-pip`, `py3-virtualenv`, `python3`, `sudo`.

**Enabled OpenRC services:** `sshd`, `acpid`, `syslog`.

### Tier-0 Router (Orin Nano)

| Attribute | Detail |
|-----------|--------|
| **Target host** | `orin-nano` |
| **Model** | Qwen2.5-3B-Instruct Q4_K_M (GGUF) |
| **Inference engine** | `llama-server` (precompiled ARM64 SM87 binaries) |
| **Port** | `8085` |
| **Context window** | 8192 tokens |
| **GPU offload** | All layers (`--n-gpu-layers 99`) |
| **Systemd unit** | `raphael-router.service` |

### Tier-0 Sidecars (Orin Nano — migrated from AGX Orin)

| Service | Port | Function |
|---------|------|----------|
| `raphael-stt` | `8001` | Speech-to-text (faster-whisper `small.en`, int8) |
| `raphael-tts` | `8880` | Text-to-speech (Kokoro-82M ONNX + custom DSP) |
| `raphael-rag` | `8002` | RAG API backed by Qdrant (`6333`) |

---

## 2. What Each Service Does in Plain English

### Appliance Node

The Raspberry Pi 4 acts as a **network utility box**. It runs `dnsmasq` for DNS/DHCP, `iptables` for firewall rules, and exposes SSH for management. It carries no AI workload — its role is infrastructure plumbing at the network edge.

### Raphael Router (`raphael-router.service`)

This is the **fast triage brain**. Every incoming user request hits this 3B-parameter Qwen model first. It classifies intent, routes to the correct downstream handler, and can answer simple queries directly without waking a heavier model. Running on the Orin Nano with full GPU offload (`--n-gpu-layers 99`), it achieves sub-second latency. The model file (`Qwen2.5-3B-Instruct-Q4_K_M.gguf`) is downloaded from Hugging Face and stored at `/opt/models/`. The `llama-server` binary is compiled from ARM64 SM87 artifacts originally built on the AGX Orin, then shipped to the Orin Nano via the control plane.

### STT Sidecar (`raphael-stt`)

A FastAPI server wrapping **faster-whisper** (`small.en` model, int8 quantization). It accepts audio uploads at `/v1/audio/transcriptions` and returns transcribed text. A built-in homelab vocabulary prompt primes the model with domain-specific terms (Raphael, SeaweedFS, Qdrant, Proxmox, etc.) to improve recognition accuracy. Health is checked at `/health`.

### TTS Sidecar (`raphael-tts`)

A FastAPI server using **Kokoro-82M** (ONNX format) for text-to-speech synthesis. It applies a custom DSP profile (`raphael_dsp.json`) with mathematically fitted parameters — pitch lift, pre-emphasis, multi-tap delay, and stereo width — to give the voice a distinct character. The ONNX model and voice bundle are pre-staged and copied from `ai-master`.

### RAG Sidecar (`raphael-rag`)

A retrieval-augmented generation API on port `8002`, backed by a **Qdrant** vector database on port `6333`. It stores and retrieves document embeddings so the router or heavier models can ground answers in homelab-specific knowledge. Its storage lives at `/opt/raphael-rag/qdrant_storage` on the Orin Nano's NVMe.

---

## 3. How It Is Deployed & Wired Together

### Playbook Execution Flow

| Playbook | Target Host(s) | Purpose |
|----------|----------------|---------|
| `appliance.yml` | `appliance` | Install packages, configure sudo, enable OpenRC services |
| `deploy_tier0_router.yml` | `agx-orin` → `orin-nano` | Build/ship binaries, download model, install systemd unit |
| `migrate-tier0-to-orin-nano.yml` | `orin-nano` → `agx-orin` | Deploy sidecars on Orin Nano, decommission from AGX Orin |

### Router Deployment Detail (`deploy_tier0_router.yml`)

1. **Package binaries:** The playbook first archives `/opt/llama.cpp/build/bin` on the AGX Orin into `/tmp/llama-bin-orin.tar.gz`, then fetches it to the control plane.
2. **Unarchive on Orin Nano:** The tarball is extracted into `/opt/llama.cpp/build/` on the Orin Nano.
3. **Download model:** `Qwen2.5-3B-Instruct-Q4_K_M.gguf` is pulled from Hugging Face into `/opt/models/`.
4. **Install systemd unit:** A `raphael-router.service` unit is written to `/etc/systemd/system/`. It runs as user `maynard`, sets `LD_LIBRARY_PATH` to include the build directory and CUDA libraries, and launches `llama-server` with `--host 0.0.0.0 --port 8085 --ctx-size 8192 --n-gpu-layers 99`. The unit is set to `Restart=always` with a 5-second restart delay.
5. **Enable & start:** The service is enabled and started via `systemd`.

### Sidecar Migration Detail (`migrate-tier0-to-orin-nano.yml`)

1. **Install dependencies:** System packages (`ffmpeg`, `libsndfile1`, `python3-venv`) and Python packages (`faster-whisper`, `kokoro-onnx`, `onnxruntime`, `fastapi`, `uvicorn`) are installed into an isolated venv at `/opt/raphael-multimodal/venv`.
2. **Copy models:** Kokoro-82M ONNX model and voice bundle are copied from pre-staged files on `ai-master`.
3. **Write server code:** STT and TTS FastAPI servers are deployed with their respective configurations.
4. **Enable services:** `raphael-stt`, `raphael-tts`, and `raphael-rag` are enabled and started on the Orin Nano.
5. **Health verification:** Each service's `/health` endpoint is polled (up to 10 retries, 2-second delay) to confirm readiness.
6. **Decommission old copies:** The same three services are stopped and disabled on the AGX Orin (`failed_when: false` to tolerate absence).

### Port & Data Flow Summary

```
User Request
    │
    ▼
raphael-router (:8085)  ──►  Classifies intent
    │
    ├──► raphael-stt (:8001)   ── audio in → text out
    ├──► raphael-tts (:8880)   ── text in → audio out
    ├──► raphael-rag (:8002)   ── retrieval queries → Qdrant (:6333)
    └──► Escalate to heavier model (Tier-1)
```

All Tier-0 services run on the Orin Nano under systemd, owned by user `maynard`, with data persisted on NVMe. The appliance node remains isolated at the network edge, providing DNS/DHCP and firewall services without any AI dependency.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 23:19 UTC.*
