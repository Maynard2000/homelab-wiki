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

The Raspberry Pi 4 acts as a **baseline network utility box**. It runs `dnsmasq` for lightweight DNS/DHCP, `iptables` for firewall rules, and `openssh` for remote access. The `acpid` service handles power-button events, and `syslog` collects system logs. This node is intentionally minimal—no GPU, no LLM—just reliable edge networking.

### Tier-0 Router (`raphael-router`)

The router is the **front-door classifier** for the entire homelab. When a user or automation sends a request, it hits the Orin Nano's `llama-server` on port `8085`. The Qwen2.5-3B model performs a fast intent classification (e.g., "this is a code task," "this needs deep reasoning," "this is a voice query") in under one second. Based on the classification, the request is routed to the appropriate Tier-1 (fast tactician on `maynard-Z170N-Gaming-5`) or Tier-2 (deep strategist on `agx-orin`) backend. The 8192-token context window is sufficient for classification prompts but not for heavy generation.

### STT Sidecar (`raphael-stt`)

A FastAPI server running **faster-whisper** with the `small.en` model at int8 quantization. It accepts audio uploads via `POST /v1/audio/transcriptions` and returns transcribed text. A built-in homelab vocabulary prompt ensures domain-specific terms (SeaweedFS, Tailscale, Proxmox, etc.) are transcribed accurately.

### TTS Sidecar (`raphael-tts`)

Runs **Kokoro-82M** via ONNX Runtime for low-latency text-to-speech. A custom DSP parameter file (`raphael_dsp.json`) applies pitch lift, pre-emphasis, and multi-tap reverb to produce a distinctive "Great Sage" voice profile. The model and voice bundle are pre-staged from `ai-master`.

### Qdrant + RAG API (`raphael-rag`)

Qdrant provides the **vector database** for retrieval-augmented generation. The RAG API on port `8002` handles embedding, indexing, and semantic search over the homelab's documentation and codebase. Storage lives on the Orin Nano's NVMe at `/opt/raphael-rag/qdrant_storage`.

---

## 3. How It Is Deployed & Wired Together

### Playbook Architecture

Three Ansible playbooks manage the Tier-0 layer:

| Playbook | Target | Purpose |
|----------|--------|---------|
| `appliance.yml` | `appliance` | Baseline Alpine setup |
| `deploy_tier0_router.yml` | `agx-orin` → `orin-nano` | Router LLM deploy |
| `migrate-tier0-to-orin-nano.yml` | `orin-nano` | Sidecar migration |

### Deployment Flow

**Appliance (`appliance.yml`):**
1. Installs packages via `community.general.apk`
2. Configures passwordless sudo for `maynard` and `wheel` group
3. Enables `sshd`, `acpid`, `syslog` via OpenRC

**Tier-0 Router (`deploy_tier0_router.yml`):**
1. Archives precompiled ARM64 SM87 `llama-server` binaries from `agx-orin` (`/opt/llama.cpp/build/bin`)
2. Fetches the tarball to the control plane (`ai-master`)
3. Unarchives binaries on `orin-nano` at `/opt/llama.cpp/build/`
4. Downloads Qwen2.5-3B-Instruct Q4_K_M GGUF from Hugging Face to `/opt/models/`
5. Writes `raphael-router.service` systemd unit with `LD_LIBRARY_PATH` pointing to CUDA libs
6. Enables and starts the service

**Sidecar Migration (`migrate-tier0-to-orin-nano.yml`):**
1. Installs system audio deps (`ffmpeg`, `libsndfile1`) and Python venv
2. Creates directory structure under `/opt/raphael-multimodal` and `/opt/raphael-rag`
3. Installs `faster-whisper`, `kokoro-onnx`, `onnxruntime`, `FastAPI`, `uvicorn` into isolated venv
4. Copies pre-staged Kokoro-82M ONNX model and voices from `ai-master`
5. Writes DSP parameters and STT/TTS server scripts

### Data Flow

```
User Request → raphael-router (:8085) → Intent Classification
                                          ├─→ Tier-1 (z170n) for fast tasks
                                          ├─→ Tier-2 (agx-orin) for deep reasoning
                                          └─→ STT (:8001) / TTS (:8880) for voice
                                               RAG (:8002) → Qdrant (:6333)
```

### Key Ports Summary

- **8085** — Tier-0 router (llama-server)
- **8001** — ST

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 04:34 PM EST.*
