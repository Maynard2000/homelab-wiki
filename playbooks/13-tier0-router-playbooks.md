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
| `raphael-rag` | `8002` | RAG API server (FastAPI) |

---

## 2. What Each Service Does in Plain English

### Appliance Node

The Raspberry Pi 4 acts as a **network edge utility**. It runs `dnsmasq` for lightweight DNS/DHCP, `iptables` for firewall rules, and standard system services (`sshd`, `acpid`, `syslog`). It is intentionally minimal—no GPU, no LLM—serving as a reliable always-on foothold for network tasks.

### Tier-0 Router (`raphael-router`)

This is the **front-door classifier**. When a user request arrives, the router LLM (Qwen2.5-3B) performs sub-second intent classification—deciding whether a request should be handled locally, escalated to Tier-1 (fast tactician), or routed to Tier-2 (deep strategist). Its small 3B parameter size and full GPU offload ensure latency stays under one second.

### STT Sidecar (`raphael-stt`)

A FastAPI server wrapping **faster-whisper** (`small.en` model, int8 quantization). It accepts audio uploads at `/v1/audio/transcriptions` and returns text. A built-in homelab vocabulary prompt primes the model to correctly transcribe domain-specific terms like "SeaweedFS," "Orin Nano," and "Proxmox."

### TTS Sidecar (`raphael-tts`)

Runs **Kokoro-82M** via ONNX Runtime for text-to-speech synthesis. Includes custom DSP parameters (`raphael_dsp.json`) with pitch lift, pre-emphasis, and multi-tap delay for a tuned voice profile.

### Qdrant + RAG API (`raphael-rag`)

Qdrant stores vector embeddings for retrieval-augmented generation. The RAG API (port `8002`) provides semantic search over the homelab's knowledge base, feeding relevant context to downstream LLM calls.

---

## 3. How It Is Deployed & Wired Together

### Playbook: `appliance.yml`

Targets `hosts: appliance`. Uses `community.general.apk` to install packages, configures passwordless sudo for `maynard` and `wheel`, and enables OpenRC services (`sshd`, `acpid`, `syslog`).

### Playbook: `deploy_tier0_router.yml`

Two plays:

1. **On `agx-orin`:** Archives `/opt/llama.cpp/build/bin` into `/tmp/llama-bin-orin.tar.gz` and fetches it to the control plane (`ai-master`).
2. **On `orin-nano`:** Unarchives the ARM64 SM87 binaries into `/opt/llama.cpp/build/`, downloads the Qwen2.5-3B GGUF model from Hugging Face, writes the `raphael-router.service` systemd unit, and enables/starts it.

**Data flow:** User request → `raphael-router` (`:8085`) → intent classification → escalation to Tier-1 or Tier-2.

### Playbook: `migrate-tier0-to-orin-nano.yml`

Targets `hosts: orin-nano`. Installs system audio dependencies (`ffmpeg`, `libsndfile1`), creates a Python venv at `/opt/raphael-multimodal/venv`, installs `faster-whisper`, `kokoro-onnx`, `onnxruntime`, and FastAPI. Copies the Kokoro-82M ONNX model and voices bundle from `ai-master`, writes DSP parameters, and deploys the STT server script.

**Directory layout on Orin Nano:**

- `/opt/raphael-multimodal/stt/` — STT server
- `/opt/raphael-multimodal/tts/kokoro/` — TTS model + DSP
- `/opt/raphael-rag/qdrant_storage/` — Vector DB data
- `/opt/raphael-rag/cache/` — RAG cache

**Port map on Orin Nano:**

- `8085` — Router LLM
- `8001` — STT
- `8880` — TTS
- `6333` — Qdrant
- `8002` — RAG API

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **GGUF** | GPT-Generated Unified Format | Quantized model format used by llama.cpp; enables efficient CPU/GPU inference on ARM |
| **STT** | Speech-to-Text | Converts voice input to text for the homelab's voice interface |
| **TTS** | Text-to-Speech | Synthesizes spoken responses from LLM output |
| **RAG** | Retrieval-Augmented Generation | Feeds relevant documents into LLM context for grounded answers |
| **ONNX** | Open Neural Network Exchange | Portable model format allowing Kokoro TTS to run efficiently on ARM |
| **DSP** | Digital Signal Processing | Post-processing (pitch, reverb) applied to TTS output for voice tuning |
| **NIC** | Network Interface Card | The Pi 4's `eth0` at 1 Gb/s provides its network connectivity |
| **DHCP** |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 04:03 AM EST.*
