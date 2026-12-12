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

The Raspberry Pi 4 acts as a **network utility box**. It runs `dnsmasq` for lightweight DNS/DHCP, `iptables` for firewall rules, and standard system services. It is the homelab's "always-on" low-power node for edge tasks like wake-on-LAN, DNS caching, or packet filtering. The `maynard` user has full passwordless sudo for automated Ansible management.

### Raphael Router (`raphael-router`)

The router is a **fast intent classifier**. It receives every incoming user request, classifies its complexity and domain, then decides whether to handle it locally or escalate to Tier-1 (Z170N) or Tier-2 (AGX Orin). Running Qwen2.5-3B quantized to 4-bit, it achieves sub-second inference on the Orin Nano's GPU. The 8192-token context window is sufficient for routing prompts without bloating KV-cache memory.

### STT Sidecar (`raphael-stt`)

Converts spoken audio into text using **faster-whisper** with the `small.en` model at int8 precision. It includes a homelab vocabulary prompt so that proper nouns like "SeaweedFS," "Proxmox," and "Tailscale" are transcribed correctly rather than phonetically mangled. Exposes an OpenAI-compatible `/v1/audio/transcriptions` endpoint.

### TTS Sidecar (`raphael-tts`)

Generates speech from text using **Kokoro-82M** (ONNX format). A custom DSP profile (`raphael_dsp.json`) applies pitch lift, pre-emphasis, and multi-tap reverb to give Raphael's voice a distinct character. Runs via FastAPI/Uvicorn on port 8880.

### Qdrant + Raphael RAG API

**Qdrant** is the vector database storing embeddings of all homelab documentation, code, and lessons. The **RAG API** (port 8002) provides retrieval-augmented generation endpoints—embedding queries, searching Qdrant, and returning relevant context chunks for downstream LLM consumption.

---

## 3. How It's Deployed & Wired Together

### Playbook Architecture

| Playbook | Target | Purpose |
|----------|--------|---------|
| `appliance.yml` | `appliance` | Baseline Alpine config |
| `deploy_tier0_router.yml` | `agx-orin` → `orin-nano` | Router LLM deployment |
| `migrate-tier0-to-orin-nano.yml` | `orin-nano` | Sidecar consolidation |

### Router Deployment Flow

1. **Binary transfer:** `deploy_tier0_router.yml` first archives precompiled ARM64 SM87 `llama-server` binaries from `agx-orin` (`/opt/llama.cpp/build/bin`), fetches them to the control plane (`ai-master`), then pushes to `orin-nano`.
2. **Model download:** The playbook pulls `Qwen2.5-3B-Instruct-Q4_K_M.gguf` from Hugging Face directly onto the Orin Nano's NVMe (`/opt/models/`).
3. **Systemd unit:** A `raphael-router.service` unit is written to `/etc/systemd/system/`, configured with `Restart=always`, `RestartSec=5`, and full GPU offload. It binds `0.0.0.0:8085`.
4. **Environment:** `LD_LIBRARY_PATH` includes both the llama build directory and `/usr/local/cuda/lib64` for CUDA runtime access.

### Sidecar Migration Flow

The `migrate-tier0-to-orin-nano.yml` playbook:

1. Installs system audio dependencies (`ffmpeg`, `libsndfile1`) and Python tooling.
2. Creates the directory tree under `/opt/raphael-multimodal/` (STT, TTS, Kokoro) and `/opt/raphael-rag/` (Qdrant storage, cache).
3. Builds an isolated Python venv at `/opt/raphael-multimodal/venv` with `faster-whisper`, `kokoro-onnx`, `onnxruntime`, `fastapi`, and `uvicorn`.
4. Copies the Kokoro-82M ONNX model and voice bundle from `ai-master` staging.
5. Writes the STT server script with homelab vocabulary biasing and the TTS DSP configuration.

### Data Flow Summary

```
User Audio → STT (8001) → Text → Router (8085) → Intent Classification
                                                      ↓
                                          Tier-1 (Z170N) or Tier-2 (AGX)
                                                      ↓
                                          Response → TTS (8880) → Audio Out
```

RAG retrieval (Qdrant `6333` + API `8002`) feeds context to any tier that needs documentation-grounded answers.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA | Full Name | Why It Matters Here |
|-----|-----------|---------------------|
| **GGUF** | GPT-Generated Unified Format

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 07:48 AM EST.*
