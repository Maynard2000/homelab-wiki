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

The Raspberry Pi 4 acts as a **network edge appliance**. It runs `dnsmasq` for lightweight DNS/DHCP, `iptables` for firewall rules, and standard system services. It's the first machine on the network — a minimal, hardened foothold. The `usb0` and `wlan0` interfaces are present but down; only wired `eth0` is active.

### Tier-0 Router LLM (`raphael-router`)

This is the **fast triage brain**. When a request arrives, the router model (Qwen2.5-3B) classifies intent in under a second — deciding whether the request needs a Tier-1 fast tactician, a Tier-2 deep strategist, or can be answered directly. It uses a 3B-parameter model quantized to 4-bit (Q4_K_M) for speed, with all layers offloaded to the Orin Nano's GPU.

### STT Sidecar (`raphael-stt`)

Transcribes voice input using **faster-whisper** (`small.en` model, int8 quantization). It includes a homelab vocabulary prompt so it correctly recognizes terms like "Raphael," "SeaweedFS," "Orin Nano," and "Proxmox." Exposes an OpenAI-compatible `/v1/audio/transcriptions` endpoint.

### TTS Sidecar (`raphael-tts`)

Generates speech using **Kokoro-82M** (ONNX format). Includes custom DSP parameters (pitch lift, pre-emphasis, multi-tap reverb) tuned for the "Great Sage" voice character. Runs via FastAPI/Uvicorn.

### Qdrant + RAG API (`raphael-rag`)

**Qdrant** is the vector database storing embeddings for retrieval-augmented generation. The **RAG API** (port 8002) provides the search interface — when the router or higher tiers need factual context, they query this service.

---

## 3. How It's Deployed & Wired Together

### Deployment Flow

1. **Appliance provisioning** (`appliance.yml`): Ansible playbook targets `hosts: appliance`, installs packages via `community.general.apk`, configures passwordless sudo for `maynard`, and enables OpenRC services (`sshd`, `acpid`, `syslog`).

2. **Router binary staging** (`deploy_tier0_router.yml`, play 1): Archives `/opt/llama.cpp/build/bin` from `agx-orin`, fetches the tarball to the control plane (`ai-master`).

3. **Router deployment** (`deploy_tier0_router.yml`, play 2): Unarchives ARM64 SM87 binaries onto `orin-nano`, downloads the Qwen2.5-3B GGUF model from Hugging Face, installs `raphael-router.service` as a systemd unit, and starts it.

4. **Sidecar migration** (`migrate-tier0-to-orin-nano.yml`): Creates directory structure under `/opt/raphael-multimodal` and `/opt/raphael-rag`, sets up a Python venv, installs `faster-whisper`, `kokoro-onnx`, and FastAPI dependencies, copies pre-staged Kokoro models, and writes server scripts.

### Port Map & Data Flow

| Service | Port | Protocol |
|---------|------|----------|
| `raphael-router` | `8085` | HTTP (OpenAI-compat) |
| `raphael-stt` | `8001` | HTTP (multipart) |
| `raphael-rag` | `8002` | HTTP (JSON) |
| `raphael-tts` | `8880` | HTTP |
| `qdrant` | `6333` | HTTP/gRPC |

**Request flow:** User input → STT (8001) transcribes → Router (8085) classifies intent → RAG (8002) retrieves context if needed → TTS (8880) speaks response.

### Key Paths on Orin Nano

- `/opt/llama.cpp/build/bin/` — llama-server binaries
- `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` — router model
- `/opt/raphael-multimodal/venv/` — Python venv for STT/TTS
- `/opt/raphael-multimodal/stt/server.py` — STT FastAPI app
- `/opt/raphael-multimodal/tts/kokoro/` — Kokoro ONNX model + voices
- `/opt/raphael-rag/qdrant_storage/` — Qdrant vector data

### Systemd Unit Details (`raphael-router.service`)

- **User:** `maynard`
- **WorkingDirectory:** `/opt/llama.cpp/build/bin`
- **Environment:** `LD_LIBRARY_PATH` includes CUDA libs
- **ExecStart:** `llama-server -m <model> --host 0.0.0.0 --port 8085 --ctx-size 8192 --n-gpu-layers 99`
- **Restart policy:** `always`,

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 01:31 AM EST.*
