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

The Pi 4 acts as a **lightweight edge appliance**. It runs `dnsmasq` for local DNS/DHCP, `iptables` for basic firewall rules, and standard system utilities. It is the first node to come up on the network and provides baseline infrastructure services without heavy compute overhead.

### Tier-0 Router LLM (`raphael-router`)

A **fast intent classifier**. When a request arrives, the router uses a small 3B-parameter model to determine what kind of task it is (code, conversation, image, etc.) in under one second. This avoids sending simple requests to larger, slower models. It exposes an OpenAI-compatible API on port `8085`.

### STT Sidecar (`raphael-stt`)

Accepts audio uploads via `POST /v1/audio/transcriptions` and returns text using **faster-whisper** (`small.en` model, int8 quantization). Includes a homelab vocabulary prompt so it correctly transcribes terms like "SeaweedFS," "Proxmox," and "Tailscale."

### TTS Sidecar (`raphael-tts`)

Generates speech from text using **Kokoro-82M** (ONNX format). Includes custom DSP parameters (`raphael_dsp.json`) with pitch lift, pre-emphasis, and multi-tap reverb to produce a distinctive voice profile.

### Qdrant (`qdrant`)

A **vector similarity database** that stores embeddings for RAG (Retrieval-Augmented Generation). The Orin Nano's NVMe storage at `/opt/raphael-rag/qdrant_storage` holds the persistent index.

### RAG API (`rag-api`)

The orchestration layer that combines retrieval from Qdrant with LLM generation, exposing a unified API on port `8002`.

---

## 3. How It's Deployed & Wired Together

### Playbooks

| Playbook | Target | Purpose |
|----------|--------|---------|
| `appliance.yml` | `appliance` | Provision Alpine packages, sudo, OpenRC services |
| `deploy_tier0_router.yml` | `agx-orin` → `orin-nano` | Package binaries, deploy router LLM |
| `migrate-tier0-to-orin-nano.yml` | `orin-nano` | Deploy STT, TTS, Qdrant, RAG sidecars |

### Deployment Flow

1. **`appliance.yml`** uses `community.general.apk` to install packages, writes sudoers rules for `maynard`, and enables `sshd`, `acpid`, `syslog` via OpenRC.

2. **`deploy_tier0_router.yml`** is a two-play sequence:
   - **Play 1 (on `agx-orin`):** Archives `/opt/llama.cpp/build/bin` into `/tmp/llama-bin-orin.tar.gz` and fetches it to the control plane.
   - **Play 2 (on `orin-nano`):** Unarchives the ARM64 SM87 binaries, downloads the Qwen2.5-3B GGUF model from Hugging Face, writes the `raphael-router.service` systemd unit, and enables it.

3. **`migrate-tier0-to-orin-nano.yml`** creates the directory tree under `/opt/raphael-multimodal` and `/opt/raphael-rag`, sets up a Python venv, installs `faster-whisper`, `kokoro-onnx`, and FastAPI dependencies, copies the Kokoro model bundle, and writes the STT server script with the homelab vocabulary prompt.

### Data Flow

```
User Request
    │
    ▼
raphael-router (:8085) ──intent──▶ heavier model (escalation)
    │
    ├── audio in ──▶ raphael-stt (:8001) ──text──▶ router
    ├── text out ──▶ raphael-tts (:8880) ◀──text── router
    └── context ──▶ rag-api (:8002) ◀──▶ qdrant (:6333)
```

### Key Paths on Orin Nano

- `/opt/llama.cpp/build/bin/` — llama-server binaries
- `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` — router model
- `/opt/raphael-multimodal/venv/` — Python venv for STT/TTS
- `/opt/raphael-multimodal/stt/server.py` — STT FastAPI app
- `/opt/raphael-multimodal/tts/kokoro/` — Kokoro ONNX model + DSP config
- `/opt/raphael-rag/qdrant_storage/` — persistent vector index

### Systemd Unit: `raphael-router.service`

- **User:** `maynard`
- **ExecStart:** `llama-server -m <model> --host 0.0.0.0 --port 8085 --ctx-size 8192 --n-gpu-layers 99`
- **Restart:** always, 5s delay
- **Environment

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 02:17 PM EST.*
