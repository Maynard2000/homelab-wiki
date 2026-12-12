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

## 2. What Each Service Does in Plain English

### Appliance Node

The Raspberry Pi 4 acts as a **network utility box**. It runs `dnsmasq` for lightweight DNS/DHCP, `iptables` for firewall rules, and standard system services (`sshd` for remote access, `acpid` for power-button events, `syslog` for logging). It is intentionally minimal—no GPU, no LLM—just reliable edge networking.

### Tier-0 Router (`raphael-router`)

This is the **front-door classifier** for the entire homelab AI stack. When a user or automation sends a request, the router LLM (Qwen2.5-3B) inspects the prompt in under a second and decides which Tier-1 or Tier-2 model should handle it. It uses a 3B-parameter quantized model with full GPU offload to keep latency low. The `llama-server` binary exposes an OpenAI-compatible API on port `8085`.

### STT Sidecar (`raphael-stt`)

Converts spoken audio into text using **faster-whisper** (a CTranslate2-optimized Whisper implementation). The `small.en` model runs at int8 quantization for speed. A custom homelab vocabulary prompt ensures technical terms like "SeaweedFS," "Proxmox," and "Tailscale" are transcribed correctly rather than phonetically mangled.

### TTS Sidecar (`raphael-tts`)

Generates speech from text using **Kokoro-82M**, a compact ONNX-based TTS model. A custom DSP parameter file (`raphael_dsp.json`) applies pitch lifting, pre-emphasis, and multi-tap reverb to give Raphael's voice a distinctive character.

### Qdrant + RAG API (`raphael-rag`)

Qdrant is the **vector database** that stores document embeddings for retrieval-augmented generation. The RAG API on port `8002` handles embedding queries, searching Qdrant for relevant chunks, and assembling context for the LLM. This is the knowledge backbone that lets Raphael answer questions about your infrastructure.

---

## 3. How It Is Deployed & Wired Together

### Playbook Architecture

Three Ansible playbooks manage Tier-0:

| Playbook | Target | Purpose |
|----------|--------|---------|
| `appliance.yml` | `appliance` | Baseline Alpine config |
| `deploy_tier0_router.yml` | `agx-orin` → `orin-nano` | Router LLM deployment |
| `migrate-tier0-to-orin-nano.yml` | `orin-nano` | Sidecar migration |

### Router Deployment Flow

1. **Package binaries** from `agx-orin`: The playbook archives `/opt/llama.cpp/build/bin` (precompiled ARM64 SM87 binaries) and fetches them to the control plane.
2. **Deploy to Orin Nano**: Unarchives binaries to `/opt/llama.cpp/build/`, downloads the Qwen2.5-3B GGUF model from Hugging Face to `/opt/models/`.
3. **Systemd unit**: Creates `raphael-router.service` with `LD_LIBRARY_PATH` pointing to the build directory and CUDA libraries. The service runs as `maynard`, restarts on failure with a 5-second delay.

### Sidecar Migration Flow

1. **System dependencies**: Installs `ffmpeg`, `libsndfile1`, Python venv tooling via `apt`.
2. **Directory structure**: Creates `/opt/raphael-multimodal/` (STT/TTS) and `/opt/raphael-rag/` (Qdrant storage + cache) on NVMe.
3. **Python environment**: Creates an isolated venv, installs `faster-whisper`, `kokoro-onnx`, `onnxruntime`, `fastapi`, `uvicorn`.
4. **Model staging**: Copies Kokoro-82M ONNX model and voice bundle from `ai-master` (`/tmp/kokoro-stage/`).
5. **Server scripts**: Writes FastAPI server code with health endpoints and transcription/synthesis routes.

### Data Flow

```
User Request → raphael-router (:8085) → Intent Classification
                                          ↓
                    ┌─────────────────────┼─────────────────────┐
                    ↓                     ↓                     ↓
              Tier-1 (z170n)      Tier-2 (agx-orin)    raphael-rag (:8002)
              Fast code/ops       Deep reasoning        + Qdrant (:6333)
```

Voice input flows: `raphael-stt` (:8001) → text → router → response → `raphael-tts` (:8880) → audio output.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **GGUF** | GPT-Generated Unified Format | The quantized model file format used by `llama-server`; enables efficient CPU/GPU inference of Qwen2.5-3B |
| **STT** | Speech-to-Text | Converts

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 11:33 AM EST.*
