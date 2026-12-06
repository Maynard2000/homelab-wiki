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

This is the **fast triage brain**. Every incoming user request hits this 3B-parameter Qwen model first. It classifies intent, routes to the correct downstream handler, and can answer simple queries directly — all in under one second. The model runs via `llama-server` with full GPU offload (`--n-gpu-layers 99`), ensuring inference stays on the Orin Nano's CUDA-capable GPU. The systemd unit sets `Restart=always` with a 5-second backoff, so the router self-heals if it crashes.

### STT Sidecar (`raphael-stt`)

A FastAPI server wrapping **faster-whisper** (`small.en` model, int8 quantization). It accepts audio uploads at `/v1/audio/transcriptions` and returns transcribed text. A built-in homelab vocabulary prompt primes the model for domain-specific terms like "SeaweedFS," "Qdrant," and "Proxmox."

### TTS Sidecar (`raphael-tts`)

Serves **Kokoro-82M** (ONNX format) for text-to-speech. A custom DSP layer (`raphael_dsp.json`) applies pitch lift, pre-emphasis, and multi-tap reverb to give the voice a distinct character. The DSP parameters were mathematically fitted (MSE loss: 0.201).

### RAG Sidecar (`raphael-rag`)

A retrieval-augmented generation API on port `8002`, backed by a **Qdrant** vector database on port `6333`. It stores embeddings of wiki pages and documentation, enabling semantic search before heavier models generate answers.

---

## 3. How It Is Deployed & Wired Together

### Playbook: `appliance.yml`

Targets `hosts: appliance` with `become: true`. Uses `community.general.apk` to install packages, writes a sudoers drop-in granting `maynard` and `%wheel` passwordless sudo, then enables `sshd`, `acpid`, and `syslog` via OpenRC.

### Playbook: `deploy_tier0_router.yml`

Two plays execute sequentially:

1. **Package binaries from AGX Orin** — archives `/opt/llama.cpp/build/bin` into `/tmp/llama-bin-orin.tar.gz`, fetches it to the control plane.
2. **Deploy on Orin Nano** — creates `/opt/llama.cpp/build` and `/opt/models`, unarchives the ARM64 SM87 binaries, downloads the Qwen2.5-3B GGUF from Hugging Face (`huggingface.co/Qwen/Qwen2.5-3B-Instruct-GGUF`), then writes and enables `raphael-router.service`.

The systemd unit sets `LD_LIBRARY_PATH` to include both the llama build directory and `/usr/local/cuda/lib64`, ensuring CUDA runtime libraries are found.

### Playbook: `migrate-tier0-to-orin-nano.yml`

Three phases:

| Phase | Host | Action |
|-------|------|--------|
| 1 | `orin-nano` | Installs system deps (`ffmpeg`, `libsndfile1`), creates directory tree under `/opt/raphael-multimodal` and `/opt/raphael-rag`, builds a Python venv, installs `faster-whisper`, `kokoro-onnx`, `onnxruntime`, `FastAPI`, `uvicorn`, copies Kokoro model files, writes DSP config and STT/TTS server scripts, enables and starts `raphael-stt`, `raphael-tts`, `raphael-rag` via systemd, then health-checks each on its port with 10 retries. |
| 2 | `agx-orin` | Stops and disables the same three services (`failed_when: false` for idempotency). |
| 3 | (implicit) | Control plane remains stateless — `offload-thread-state.yml` migrates `chat_threads.json` to Orin Nano NVMe and removes local copies from `ai-master`. |

### Port & Data Flow Summary

```
User Request
    │
    ▼
raphael-router (orin-nano:8085)  ──►  simple answer OR escalate
    │                                        │
    ▼                                        ▼
raphael-stt (:8001)              heavier model (Tier-1/2)
raphael-tts (:8880)
raphael-rag (:8002) ──► Qdrant (:6333)
```

All Tier-0 services run as systemd units under user `maynard` on the Orin Nano, with `daemon_reload: true` ensuring unit files are picked up immediately after deployment. The appliance node remains isolated at the network edge, providing DNS/DHCP/firewall without any AI dependency.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 11:43 UTC.*
