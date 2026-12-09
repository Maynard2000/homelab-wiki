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
| Qdrant | `6333` | Vector store for RAG |
| RAG API | `8002` | Retrieval-augmented generation endpoint |

---

## 2. What Each Service Does (Plain English)

### Appliance Node

The Pi 4 acts as a **network utility box**. `dnsmasq` provides lightweight DNS/DHCP. `iptables` handles firewall rules. The node is intentionally minimal—no heavy workloads—serving as an always-on, low-power edge device for network tasks.

### Tier-0 Router LLM (`raphael-router.service`)

This is the **first brain** in the request pipeline. When a user query arrives, the 3B-parameter Qwen2.5 model classifies intent in under a second. Simple queries get answered directly; complex ones are escalated to larger models on the AGX Orin. It runs on port `8085` with full GPU offload for maximum throughput.

### STT Sidecar (`raphael-stt`, port `8001`)

A FastAPI server running **faster-whisper** (`small.en` model, int8 quantization). It accepts audio uploads at `/v1/audio/transcriptions` and returns text. A homelab vocabulary prompt primes the model for domain-specific terms (Raphael, SeaweedFS, Proxmox, etc.).

### TTS Sidecar (`raphael-tts`, port `8880`)

Runs **Kokoro-82M** via ONNX Runtime for low-latency speech synthesis. Includes custom DSP parameters (`raphael_dsp.json`) with pitch lift, pre-emphasis, and multi-tap reverb for a polished voice output.

### Qdrant + RAG API (ports `6333` / `8002`)

Qdrant stores document embeddings for retrieval. The RAG API on port `8002` queries Qdrant, assembles relevant context, and feeds it to the LLM for grounded answers.

---

## 3. How It's Deployed & Wired Together

### Playbook Architecture

| Playbook | Target | Purpose |
|----------|--------|---------|
| `appliance.yml` | `appliance` | Baseline Alpine config |
| `deploy_tier0_router.yml` | `orin-nano` | Router LLM deploy |
| `migrate-tier0-to-orin-nano.yml` | `orin-nano` | Sidecar migration |

### Deployment Flow

**Appliance (`appliance.yml`):**
1. Installs packages via `community.general.apk`
2. Configures passwordless sudo for `maynard` and `wheel` group
3. Enables OpenRC services: `sshd`, `acpid`, `syslog`

**Tier-0 Router (`deploy_tier0_router.yml`):**
1. Archives precompiled ARM64 SM87 `llama-server` binaries from `agx-orin`
2. Fetches tarball to control plane, then deploys to `orin-nano`
3. Downloads Qwen2.5-3B-Instruct Q4_K_M GGUF from HuggingFace
4. Installs `raphael-router.service` systemd unit with `LD_LIBRARY_PATH` pointing to CUDA libs
5. Enables and starts the service

**Sidecar Migration (`migrate-tier0-to-orin-nano.yml`):**
1. Installs system audio deps (`ffmpeg`, `libsndfile1`)
2. Creates directory structure under `/opt/raphael-multimodal` and `/opt/raphael-rag`
3. Builds isolated Python venv with `faster-whisper`, `kokoro-onnx`, `onnxruntime`, FastAPI
4. Copies pre-staged Kokoro-82M ONNX model and voices bundle
5. Writes DSP parameters and STT server code with homelab vocabulary prompt

### Data Flow

```
User Query → raphael-router (8085) → Intent Classification
                                          ↓
                    [Simple] → Direct Response
                    [Complex] → Escalate to AGX Orin
                    [Voice]   → raphael-stt (8001) → Router
                    [RAG]     → rag-api (8002) → Qdrant (6333)
```

### Key Paths on Orin Nano

- `/opt/llama.cpp/build/bin/` — llama-server binaries
- `/opt/models/` — GGUF model files
- `/opt/raphael-multimodal/` — STT/TTS sidecars + venv
- `/opt/raphael-rag/` — Qdrant storage + cache

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 06:03 PM EST.*
