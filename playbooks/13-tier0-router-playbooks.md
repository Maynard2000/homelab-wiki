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

- **`raphael-router`** — The front-door classifier. Every inbound request hits this 3B-parameter model first. It determines intent (chat, command, voice, retrieval) in under a second, then routes to the appropriate backend. Running with full GPU offload on the Orin Nano's Ampere GPU keeps latency minimal.

- **`raphael-stt`** — Converts spoken audio into text using faster-whisper's `small.en` model at int8 quantization. Includes a homelab vocabulary prompt so domain-specific terms (Raphael, SeaweedFS, Proxmox, etc.) transcribe correctly.

- **`raphael-tts`** — Generates speech from text using Kokoro-82M ONNX. A custom DSP profile (`raphael_dsp.json`) applies pitch lift, pre-emphasis, and multi-tap reverb to produce the "Great Sage" voice character.

- **`qdrant`** — Persistent vector database storing embeddings for RAG retrieval. Data lives at `/opt/raphael-rag/qdrant_storage`.

- **`rag-api`** — Orchestrates retrieval-augmented generation: accepts queries, fetches relevant chunks from Qdrant, and assembles context for downstream LLM calls.

- **Appliance `dnsmasq`** — Lightweight DNS/DHCP for the local network segment.

---

## 3. How It's Deployed & Wired Together

### Playbooks & Execution Flow

| Playbook | Target | Purpose |
|----------|--------|---------|
| `appliance.yml` | `appliance` | Baseline Alpine setup |
| `deploy_tier0_router.yml` | `agx-orin` → `orin-nano` | Build & deploy router |
| `migrate-tier0-to-orin-nano.yml` | `orin-nano` | Sidecar migration |

### Deployment Details

**`appliance.yml`** uses `community.general.apk` to install packages, writes a sudoers drop-in for `maynard` and `%wheel`, and enables `sshd`, `acpid`, `syslog` via OpenRC.

**`deploy_tier0_router.yml`** is a two-play sequence:
1. Archives precompiled ARM64 SM87 `llama-server` binaries from `agx-orin` (`/opt/llama.cpp/build/bin`) and fetches them to the control plane.
2. Unarchives on `orin-nano`, downloads the Qwen2.5-3B GGUF from Hugging Face, installs the `raphael-router.service` systemd unit, and starts it.

**`migrate-tier0-to-orin-nano.yml`** provisions the full sidecar stack:
- Installs system audio deps (`ffmpeg`, `libsndfile1`) and Python packages (`faster-whisper`, `kokoro-onnx`, `onnxruntime`, `fastapi`, `uvicorn`).
- Creates an isolated venv at `/opt/raphael-multimodal/venv`.
- Copies pre-staged Kokoro ONNX model and voices from `ai-master`.
- Writes the STT server (`server.py`) with FastAPI endpoints at `/health` and `/v1/audio/transcriptions`.

### Data Flow

```
User Request → raphael-router (:8085)
                  ├─ Voice? → raphael-stt (:8001) → text → router re-classifies
                  ├─ Retrieval? → rag-api (:8002) → qdrant (:6333) → context
                  └─ Response? → raphael-tts (:8880) → audio out
```

### Key Paths on Orin Nano

- `/opt/llama.cpp/build/bin/` — llama-server binaries
- `/opt/models/` — GGUF model files
- `/opt/raphael-multimodal/` — STT/TTS venv and servers
- `/opt/raphael-rag/` — Qdrant storage and cache

All addressing resolves through inventory variables (no hardcoded IPs per DIR-006). Deployments are verified with `--check --diff` before apply (DIR-007).

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 08:29 PM EST.*
