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
| Qdrant | `6333` | Vector database for RAG retrieval |
| `raphael-rag` | `8002` | RAG API server (retrieval-augmented generation) |

---

## 2. What Each Service Does (Plain English)

### Appliance Node

The Raspberry Pi 4 acts as a **network edge utility**. It runs `dnsmasq` for lightweight DNS/DHCP, `iptables` for firewall rules, and standard system services. It is the homelab's "always-on" low-power node for network tasks that don't need GPU horsepower.

### Tier-0 Router LLM (`raphael-router`)

This is the **front-door classifier**. Every user request hits this 3B-parameter model first. It reads the prompt, classifies intent (code, ops, chat, vision, etc.), and routes the request to the appropriate Tier-1 or Tier-2 backend. Because it's small and fully GPU-offloaded, it responds in sub-second time — fast enough to feel instant.

### STT Sidecar (`raphael-stt`)

Accepts audio uploads via `/v1/audio/transcriptions` and returns text using **faster-whisper** (`small.en` model, int8 quantization). Includes a homelab vocabulary prompt so it recognizes terms like "SeaweedFS," "Proxmox," and node names correctly.

### TTS Sidecar (`raphael-tts`)

Generates speech from text using **Kokoro-82M** (ONNX format). Includes custom DSP parameters (`raphael_dsp.json`) for pitch, pre-emphasis, and stereo width — tuned to sound natural for the "Great Sage" voice persona.

### Qdrant + RAG API

Qdrant stores vector embeddings for document retrieval. The `raphael-rag` API (port `8002`) handles the retrieval-augmented generation pipeline: embed a query, search Qdrant, return relevant context chunks to the LLM.

---

## 3. How It's Deployed & Wired Together

### Playbooks & Deployment Flow

| Playbook | Target | Purpose |
|----------|--------|---------|
| `appliance.yml` | `appliance` | Baseline Alpine config |
| `deploy_tier0_router.yml` | `agx-orin` → `orin-nano` | Package & deploy router |
| `migrate-tier0-to-orin-nano.yml` | `orin-nano` | Sidecar migration |

### Router Deployment Pipeline

1. **Package binaries** from `agx-orin` (`/opt/llama.cpp/build/bin` → tar.gz → fetch to control plane)
2. **Unarchive** on `orin-nano` into `/opt/llama.cpp/build/`
3. **Download model** from Hugging Face (`Qwen2.5-3B-Instruct-GGUF`) to `/opt/models/`
4. **Install systemd unit** at `/etc/systemd/system/raphael-router.service`
5. **Enable & start** — auto-restarts on failure (`Restart=always`, 5s delay)

### Key Ports & Data Flow

- **`8085`** — Router LLM (OpenAI-compatible API via `llama-server`)
- **`8001`** — STT (FastAPI + Uvicorn)
- **`8880`** — TTS (FastAPI + Uvicorn)
- **`6333`** — Qdrant vector DB
- **`8002`** — RAG API

All sidecars run inside a shared Python venv at `/opt/raphael-multimodal/venv`. The RAG stack lives at `/opt/raphael-rag/` with Qdrant storage in `qdrant_storage/`.

### Systemd Unit Details (`raphael-router.service`)

- **User:** `maynard`
- **WorkingDirectory:** `/opt/llama.cpp/build/bin`
- **Environment:** `LD_LIBRARY_PATH` includes CUDA libs
- **ExecStart:** `llama-server -m /opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf --host 0.0.0.0 --port 8085 --ctx-size 8192 --n-gpu-layers 99`
- **Restart policy:** Always, 5-second delay

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **GGUF** | GPT-Generated Unified Format | Quantized model format for `llama.cpp`; enables efficient CPU/GPU inference |
| **STT** | Speech-to-Text | Converts voice input to text for the Raphael pipeline |
| **TTS** | Text-to-Speech | Generates audio responses from LLM output |
| **RAG** | Retrieval-Augmented Generation | Injects relevant documents into LLM context for grounded answers |
| **ONNX** | Open Neural Network Exchange | Portable model format; lets Kokoro TTS run without PyTorch |
| **NVMe** | Non-Volatile Memory Express | Fast SSD interface on Orin Nano; critical for model loading speed |
| **NIC** | Network Interface Card | Physical network port; `eth0` at 1 Gb/s on the appliance |
| **DH

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 08:24 PM EST.*
