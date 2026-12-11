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
| `qdrant` | `6333` | Vector database for RAG retrieval |
| `raphael-rag` | `8002` | RAG API server (retrieval-augmented generation) |

---

## 2. What Each Service Does (Plain English)

### Appliance Node

The Raspberry Pi 4 acts as a **network edge appliance**. It runs `dnsmasq` for lightweight DNS/DHCP, `iptables` for firewall rules, and `openssh` for remote access. It is intentionally minimal—no GPU, no LLM—just a reliable always-on box for network plumbing and system-level tasks.

### Tier-0 Router (`raphael-router`)

This is the **first brain** in the request pipeline. When a user or system sends a prompt, the Tier-0 router (Qwen2.5-3B) classifies intent in under a second: is this a quick lookup, a code task, a deep reasoning problem, or a voice interaction? Based on that classification, the request is routed to the appropriate Tier-1 (fast tactician) or Tier-2 (deep strategist) backend. It runs on port `8085` with full GPU offload so inference is fast even on the Orin Nano's modest hardware.

### STT Sidecar (`raphael-stt`)

Accepts audio uploads via `POST /v1/audio/transcriptions` and returns text using **faster-whisper** (`small.en` model, int8 quantization). It includes a homelab vocabulary prompt so domain-specific terms like "SeaweedFS," "Proxmox," and "Tailscale" are transcribed correctly rather than mangled.

### TTS Sidecar (`raphael-tts`)

Converts text responses into speech using **Kokoro-82M** (ONNX format). A custom DSP parameter file (`raphael_dsp.json`) applies pitch lift, pre-emphasis, and multi-tap reverb to give Raphael's voice a distinctive, warm character. Runs on port `8880`.

### Qdrant (`6333`) & RAG API (`8002`)

**Qdrant** is the vector database that stores embeddings of all homelab documentation, wiki pages, and lessons. The **RAG API** on port `8002` sits in front of Qdrant, providing a semantic search endpoint that the control plane queries before generating answers—ensuring responses are grounded in actual infrastructure state rather than hallucinated.

---

## 3. How It's Deployed & Wired Together

### Deployment Flow

1. **Appliance provisioning** (`appliance.yml`): Ansible targets the `appliance` host, installs packages via `community.general.apk`, configures passwordless sudo for `maynard` and the `wheel` group, and enables `sshd`, `acpid`, and `syslog` via OpenRC.

2. **Router deployment** (`deploy_tier0_router.yml`): A two-play playbook first archives precompiled ARM64 SM87 `llama-server` binaries from `agx-orin`, fetches them to the control plane, then deploys to `orin-nano`. It downloads the Qwen2.5-3B GGUF model from Hugging Face, writes the `raphael-router.service` systemd unit, and enables it.

3. **Sidecar migration** (`migrate-tier0-to-orin-nano.yml`): Installs system audio dependencies (`ffmpeg`, `libsndfile1`), creates a Python venv at `/opt/raphael-multimodal/venv`, installs `faster-whisper`, `kokoro-onnx`, and `FastAPI`/`uvicorn`, copies the Kokoro model bundle, and writes the STT server script with homelab vocabulary.

### Port Map (Orin Nano)

| Port | Service | Protocol |
|------|---------|----------|
| `8085` | `raphael-router` | HTTP (OpenAI-compat) |
| `8001` | `raphael-stt` | HTTP (multipart) |
| `8880` | `raphael-tts` | HTTP |
| `6333` | `qdrant` | HTTP/gRPC |
| `8002` | `raphael-rag` | HTTP |

### Data Flow

```
User → raphael-router (8085) → intent classification
  ├─ Quick task → Tier-1 (maynard-Z170N)
  ├─ Deep reasoning → Tier-2 (agx-orin)
  └─ Voice input → raphael-stt (8001) → router → response → raphael-tts (8880)
```

The RAG pipeline: control plane queries `raphael-rag` (`8002`) → Qdrant (`6333`) returns relevant chunks → chunks injected into the LLM prompt as context → grounded answer generated.

### Key Paths on Orin Nano

- `/opt/llama.cpp/build/bin/` — llama-server binaries
- `/opt/models/` — GGUF model files
- `/opt/raphael-multimodal/` — STT/TTS venv and models
- `/opt/raphael-rag/` — RAG API + Qdrant storage

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 05:16 AM EST.*
