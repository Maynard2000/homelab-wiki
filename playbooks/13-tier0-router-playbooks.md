# Tier-0 Router & Appliance Playbooks

## Overview

The Tier-0 layer is the fast-triage and edge-compute stratum of the homelab. It comprises two distinct deployments: a **lightweight Alpine appliance node** (Raspberry Pi 4) handling baseline network and system duties, and a **Tier-0 router LLM** running on the Orin Nano that provides sub-second intent classification before requests escalate to heavier models. A companion migration playbook (`migrate-tier0-to-orin-nano.yml`) consolidates sensory, voice, and RAG sidecars onto the Orin Nano's NVMe storage, decommissioning them from the AGX Orin.

---

## 1. What Is Installed & Configured

### Node Inventory

| Node | Role |
|------|------|
| `appliance` (`192.168.1.167`) | Alpine edge appliance (Pi 4) |
| `orin-nano` | Tier-0 router LLM + sidecars |

### Appliance Node (Raspberry Pi 4)

- **Hardware:** Raspberry Pi 4 Model B Rev 1.5, 4 cores @ 1.5 GHz
- **OS:** Alpine Linux (`apk`, OpenRC init)
- **User:** `maynard` (passwordless sudo)
- **NIC:** `eth0` up at 1000 Mb/s (`bcmgenet` driver)

**Installed packages:** `bash`, `curl`, `dnsmasq`, `dosfstools`, `e2fsprogs`, `git`, `iptables`, `openssh`, `openssh-client`, `openssl`, `py3-pip`, `py3-virtualenv`, `python3`, `sudo`.

**Enabled OpenRC services:** `sshd`, `acpid`, `syslog`.

### Tier-0 Router (Orin Nano)

- **Model:** Qwen2.5-3B-Instruct Q4_K_M (GGUF)
- **Inference engine:** `llama-server` (precompiled ARM64 SM87 binaries)
- **Port:** `8085`
- **Context window:** 8192 tokens
- **GPU offload:** All layers (`--n-gpu-layers 99`)
- **Systemd unit:** `raphael-router.service`

### Tier-0 Sidecars (Orin Nano — migrated from AGX Orin)

| Service | Port | Function |
|---------|------|----------|
| `raphael-stt` | `8001` | Speech-to-text (faster-whisper `small.en`, int8) |
| `raphael-tts` | `8880` | Text-to-speech (Kokoro-82M ONNX) |
| `qdrant` | `6333` | Vector store for RAG retrieval |
| `rag-api` | `8002` | RAG orchestration API |

---

## 2. What Each Service Does (Plain English)

### Appliance Node

The Pi 4 acts as a **minimal edge appliance**. It runs `dnsmasq` for lightweight DNS/DHCP, `iptables` for basic firewall rules, and `openssh` for remote management. It is not a compute node—it's a network utility box that keeps baseline infrastructure running with near-zero resource overhead.

### Tier-0 Router LLM (`raphael-router`)

This is the **first brain in the request pipeline**. When a user or system sends a request, the Tier-0 router (Qwen2.5-3B) classifies intent in under a second. Simple queries get answered directly; complex ones are escalated to larger models on the AGX Orin or cloud. It runs as a persistent `llama-server` process with full GPU offload, listening on port `8085`.

### STT Sidecar (`raphael-stt`)

A FastAPI server wrapping **faster-whisper** (`small.en` model, int8 quantization). It accepts audio uploads at `/v1/audio/transcriptions` and returns text. A built-in homelab vocabulary prompt ensures domain terms (Raphael, SeaweedFS, Proxmox, etc.) are transcribed correctly.

### TTS Sidecar (`raphael-tts`)

Runs **Kokoro-82M** via ONNX Runtime for low-latency speech synthesis. A custom DSP parameter file (`raphael_dsp.json`) applies pitch lift, pre-emphasis, and multi-tap reverb to produce a polished voice output.

### Qdrant + RAG API

**Qdrant** (`port 6333`) stores document embeddings for retrieval-augmented generation. The **RAG API** (`port 8002`) orchestrates retrieval queries against Qdrant and feeds context to downstream LLM inference.

---

## 3. How It's Deployed & Wired Together

### Playbooks & Deployment Flow

| Playbook | Target | Purpose |
|----------|--------|---------|
| `appliance.yml` | `appliance` | Package install, sudo, OpenRC services |
| `deploy_tier0_router.yml` | `agx-orin` → `orin-nano` | Build artifacts + router deploy |
| `migrate-tier0-to-orin-nano.yml` | `orin-nano` | Sidecar migration & setup |

### Router Deployment Pipeline

1. **Artifact staging:** `deploy_tier0_router.yml` first archives `/opt/llama.cpp/build/bin` from the AGX Orin (which has the ARM64 SM87-compiled binaries), fetches the tarball to the control plane.
2. **Deploy to Orin Nano:** Unarchives binaries to `/opt/llama.cpp/build/`, downloads the Qwen2.5-3B GGUF model from HuggingFace to `/opt/models/`.
3. **Systemd unit:** Installs `raphael-router.service` with `Restart=always`, `RestartSec=5`, running as user `maynard` with `LD_LIBRARY_PATH` pointing to CUDA libs.

### Sidecar Migration Pipeline

1. **System deps:** Installs `ffmpeg`, `libsndfile1`, `python3-venv`, `python3-pip`.
2. **Directory structure:** Creates `/opt/raphael-multimodal/` (STT, TTS) and `/opt/raphael-rag/` (Qdrant storage, cache) on NVMe.
3. **Python venv:** Isolated virtualenv at `/opt/raphael-multimodal/venv` with `faster-whisper`, `kokoro-onnx`, `onnxruntime`, `fastapi`, `uvicorn`.
4. **Model staging:** Copies Kokoro-82M ONNX model and voice bundle from ai-master; writes custom DSP parameters.
5. **Server scripts:** Deploys FastAPI server code for STT with homelab-aware transcription prompts.

### Data Flow

```
User Request → orin-nano:8085 (Tier-0 Router)
                  ├─ Simple → Direct response
                  └─ Complex → Escalate to heavier model
Audio Input → orin-nano:8001 (STT) → Text → Router
Text Output → Router → orin-nano:8880 (TTS) → Audio
RAG Query → orin-nano:8002 (RAG API) → Qdrant:6333 → Context
```

All Orin Nano services run under systemd, bound to `0.0.0.0` on their respective ports, accessible within the `192.168.1.0/24` lab network. The appliance node remains isolated as a network utility—no LLM or AI workloads touch it.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 11:48 AM EST.*
