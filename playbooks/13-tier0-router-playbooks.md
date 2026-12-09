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

The Pi 4 acts as a **minimal edge appliance**. It runs `dnsmasq` for lightweight DNS/DHCP, `iptables` for basic firewall rules, and SSH for remote management. It is intentionally lean—no GPU, no LLM inference—serving as a network utility and jump host.

### Tier-0 Router LLM (`raphael-router`)

This is the **fast triage brain**. Every incoming user request hits this 3B-parameter model first. It classifies intent (e.g., "this is a coding task," "this needs vision," "this is chitchat") in under a second, then routes the request to the appropriate heavier model or tool pipeline. The 8192-token context window is sufficient for system prompts and short classification tasks.

### STT Sidecar (`raphael-stt`)

Accepts audio uploads via `/v1/audio/transcriptions` and returns text using **faster-whisper** (`small.en` model, int8 quantization). A homelab vocabulary prompt primes the model for domain-specific terms like "SeaweedFS," "Proxmox," and "Tailscale."

### TTS Sidecar (`raphael-tts`)

Generates speech from text using **Kokoro-82M** (ONNX format). A custom DSP parameter file (`raphael_dsp.json`) applies pitch lift, pre-emphasis, and multi-tap reverb to produce a distinctive voice profile.

### Qdrant + RAG API

**Qdrant** stores document embeddings for retrieval-augmented generation. The **RAG API** (port `8002`) orchestrates retrieval queries against Qdrant and feeds relevant context into downstream LLM calls.

---

## 3. How It Is Deployed & Wired Together

### Playbook Structure

| Playbook | Target Host | Purpose |
|----------|-------------|---------|
| `appliance.yml` | `appliance` | Baseline Alpine config |
| `deploy_tier0_router.yml` | `agx-orin` → `orin-nano` | Package & deploy router |
| `migrate-tier0-to-orin-nano.yml` | `orin-nano` | Sidecar migration |

### Deployment Flow

1. **Binary packaging** (`deploy_tier0_router.yml`, play 1): Archives `/opt/llama.cpp/build/bin` from the AGX Orin (which has a native ARM64 SM87 build) into a tarball, then fetches it to the Ansible control plane.

2. **Router deployment** (`deploy_tier0_router.yml`, play 2): Unarchives the binaries onto `orin-nano` at `/opt/llama.cpp/build/`, downloads the Qwen2.5-3B GGUF model from Hugging Face to `/opt/models/`, writes the `raphael-router.service` systemd unit, and enables it.

3. **Sidecar migration** (`migrate-tier0-to-orin-nano.yml`): Creates the directory tree under `/opt/raphael-multimodal` and `/opt/raphael-rag`, sets up a Python venv, installs `faster-whisper`, `kokoro-onnx`, and FastAPI dependencies, copies the Kokoro model bundle, and writes the STT/TTS server scripts.

### Data Flow

```
User Request
    │
    ▼
raphael-router (:8085) ──intent──▶ heavier model / tool
    │
    ├── audio in ──▶ raphael-stt (:8001) ──text──▶ router
    ├── text out ──▶ raphael-tts (:8880) ◀── response
    └── context lookup ──▶ rag-api (:8002) ──▶ qdrant (:6333)
```

### Key Ports on Orin Nano

- **8085** — Tier-0 router LLM (OpenAI-compatible API)
- **8001** — STT transcription endpoint
- **8880** — TTS synthesis endpoint
- **6333** — Qdrant vector store
- **8002** — RAG orchestration API

### Systemd & Init

- **Orin Nano:** `raphael-router.service` (systemd, `Restart=always`, `RestartSec=5`, runs as `maynard`)
- **Appliance (Pi 4):** OpenRC services `sshd`, `acpid`, `syslog` (no custom LLM services)

All services run under the `maynard` user with `LD_LIBRARY_PATH` pointing to the llama.cpp build directory and CUDA libraries for GPU-accelerated inference.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 02:54 PM EST.*
