# Tier-0 Router & Appliance Playbooks

## Overview

The Tier-0 layer is the fast-triage and edge-compute stratum of the homelab. It comprises two distinct deployments: a **lightweight Alpine appliance node** (Raspberry Pi 4) that handles baseline network and system duties, and a **Tier-0 router LLM** running on the Orin Nano that provides sub-second intent classification before requests are escalated to heavier models. A companion migration playbook (`migrate-tier0-to-orin-nano.yml`) consolidates sensory, voice, and RAG sidecars onto the Orin Nano's NVMe storage, decommissioning them from the AGX Orin.

---

## 1. What Is Installed & Configured

### Appliance Node (Raspberry Pi 4)

| Attribute | Detail |
|-----------|--------|
| **Hostname** | `appliance` |
| **IP** | `192.168.1.167` |
| **Hardware** | Raspberry Pi 4 Model B Rev 1.5, 4 cores @ 1.5 GHz |
| **OS** | Alpine Linux (uses `apk`, OpenRC init) |
| **User** | `maynard` (passwordless sudo) |

**Installed packages:** `bash`, `curl`, `dnsmasq`, `dosfstools`, `e2fsprogs`, `git`, `iptables`, `openssh`, `openssh-client`, `openssl`, `py3-pip`, `py3-virtualenv`, `python3`, `sudo`.

**Enabled OpenRC services:** `sshd`, `acpid`, `syslog`.

### Tier-0 Router (Orin Nano)

| Attribute | Detail |
|-----------|--------|
| **Target host** | `orin-nano` |
| **Model** | Qwen2.5-3B-Instruct Q4_K_M (GGUF) |
| **Inference engine** | `llama-server` (precompiled ARM64 SM87 binaries) |
| **Port** | `8085` |
| **Context window** | 8192 tokens |
| **GPU offload** | All layers (`--n-gpu-layers 99`) |
| **Systemd unit** | `raphael-router.service` |

### Tier-0 Sidecars (Orin Nano — migrated from AGX Orin)

| Service | Port | Function |
|---------|------|----------|
| `raphael-stt` | `8001` | Speech-to-text (faster-whisper `small.en`, int8) |
| `raphael-tts` | `8880` | Text-to-speech (Kokoro-82M ONNX + custom DSP) |
| `raphael-rag` | `8002` | RAG API backed by Qdrant (`6333`) |

---

## 2. What Each Service Does in Plain English

### Appliance Node

The Raspberry Pi 4 acts as a **network utility box**. It runs `dnsmasq` for DNS/DHCP, `iptables` for firewall rules, and exposes SSH for management. It carries no AI workload — its role is infrastructure plumbing at the network edge.

### Raphael Router (`raphael-router.service`)

This is the **fast triage brain**. Every incoming user request hits this 3B-parameter Qwen model first. It classifies intent, routes to the correct downstream handler, and can answer simple queries directly without waking heavier models. Running on the Orin Nano with full GPU offload (`--n-gpu-layers 99`), it achieves sub-second latency. The model is served via `llama-server`, which exposes an OpenAI-compatible HTTP API on port `8085`.

### STT Sidecar (`raphael-stt`)

A FastAPI server wrapping **faster-whisper** (`small.en` model, int8 quantization). It accepts audio uploads at `/v1/audio/transcriptions` and returns transcribed text. A built-in homelab vocabulary prompt primes Whisper to correctly recognize domain-specific terms like "Raphael," "SeaweedFS," "Qdrant," and "Proxmox." Health is checkable at `/health`.

### TTS Sidecar (`raphael-tts`)

A FastAPI server using **Kokoro-82M** (ONNX format) for text-to-speech synthesis. It applies a custom DSP profile (`raphael_dsp.json`) with mathematically fitted parameters — pitch lift, pre-emphasis, multi-tap delay, and stereo widening — to give the voice a distinctive character. Health is checkable at `/health`.

### RAG Sidecar (`raphael-rag`)

A retrieval-augmented generation API on port `8002`, backed by a **Qdrant** vector database on port `6333`. It stores and retrieves embeddings for the homelab's knowledge base, enabling the system to ground LLM responses in documented facts.

---

## 3. How It Is Deployed & Wired Together

### Playbook Execution Flow

```
deploy_tier0_router.yml
├── Play 1 (hosts: agx-orin)
│   ├── Archive /opt/llama.cpp/build/bin → /tmp/llama-bin-orin.tar.gz
│   └── Fetch tarball to control plane
│
└── Play 2 (hosts: orin-nano, become: true)
    ├── Create /opt/llama.cpp/build and /opt/models (owner: maynard)
    ├── Unarchive precompiled ARM64 SM87 binaries
    ├── Download Qwen2.5-3B-Instruct Q4_K_M GGUF from HuggingFace
    ├── Write /etc/systemd/system/raphael-router.service
    └── Enable + start raphael-router.service
```

### Systemd Unit Details (`raphael-router.service`)

| Field | Value |
|-------|-------|
| **User** | `maynard` |
| **WorkingDirectory** | `/opt/llama.cpp/build/bin` |
| **LD_LIBRARY_PATH** | `/opt/llama.cpp/build/bin:/usr/local/cuda/lib64` |
| **ExecStart** | `llama-server -m /opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf --host 0.0.0.0 --port 8085 --ctx-size 8192 --n-gpu-layers 99` |
| **Restart** | `always`, 5-second delay |
| **WantedBy** | `multi-user.target` |

### Migration Playbook (`migrate-tier0-to-orin-nano.yml`)

This playbook performs a **two-host migration**:

1. **On `orin-nano`:** Installs system dependencies (`ffmpeg`, `libsndfile1`, `python3-venv`), creates the directory tree under `/opt/raphael-multimodal` and `/opt/raphael-rag`, builds a Python venv, installs `faster-whisper`, `kokoro-onnx`, `onnxruntime`, and FastAPI packages, copies the Kokoro model bundle, writes DSP parameters and server scripts, then enables and starts all three systemd units (`raphael-stt`, `raphael-tts`, `raphael-rag`). Health endpoints are verified with 10 retries at 2-second intervals.

2. **On `agx-orin`:** Stops and disables the same three services (`raphael-stt`, `raphael-tts`, `raphael-rag`) to decommission them from the old host.

### Appliance Provisioning (`appliance.yml`)

The appliance playbook uses `community.general.apk` to install packages, configures passwordless sudo for `maynard` and the `wheel` group via `/etc/sudoers.d/wheel`, and enables the three essential OpenRC services (`sshd`, `acpid`, `syslog`).

### Port Map Summary

| Port | Service | Host |
|------|---------|------|
| `8085` | Raphael Router (llama-server) | orin-nano |
| `8001` | STT (faster-whisper) | orin-nano |
| `8880` | TTS (Kokoro-82M) | orin-nano |
| `8002` | RAG API | orin-nano |
| `6333` | Qdrant vector DB | orin-nano |

All Tier-0 AI services bind to `0.0.0.0` on the Orin Nano, making them reachable across the lab network. The appliance node handles only network-layer traffic (DNS, DHCP, firewall) and does not participate in the AI request pipeline.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 08:39 PM EST.*
