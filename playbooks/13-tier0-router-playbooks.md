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
| `qdrant` | `6333` | Vector store for RAG retrieval |
| `rag-api` | `8002` | RAG orchestration API |

---

## 2. What Each Service Does (Plain English)

### Appliance Node

The Pi 4 runs as a minimal edge appliance. `dnsmasq` provides lightweight DNS/DHCP on the local segment. `iptables` handles basic packet filtering. The node serves as a low-power always-on utility box—no heavy workloads, just network plumbing and system housekeeping.

### Tier-0 Router LLM (`raphael-router`)

A 3-billion-parameter quantized model that acts as the **first-pass intent classifier**. Every incoming user request hits this model first. It determines whether the request needs a heavier model, a tool call, or can be answered directly. Because it runs fully GPU-offloaded on the Orin Nano's Ampere GPU with only 8K context, it responds in sub-second latency—fast enough to sit in the critical path without adding perceptible delay.

### STT Sidecar (`raphael-stt`)

A FastAPI server wrapping **faster-whisper** (`small.en` model, int8 quantization). It accepts audio uploads at `/v1/audio/transcriptions` and returns text. A built-in homelab vocabulary prompt biases recognition toward domain terms like "Raphael," "SeaweedFS," "Proxmox," and "Qdrant."

### TTS Sidecar (`raphael-tts`)

Runs **Kokoro-82M** via ONNX Runtime for low-latency speech synthesis. A custom DSP profile (`raphael_dsp.json`) applies pitch lift, pre-emphasis, and multi-tap reverb to give the voice a distinct character. The model and voice bundle are pre-staged from `ai-master` and copied to `/opt/raphael-multimodal/tts/kokoro`.

### RAG Stack (`qdrant` + `rag-api`)

**Qdrant** stores document embeddings for retrieval-augmented generation. The **RAG API** (port `8002`) orchestrates the retrieval pipeline—embedding incoming queries, searching Qdrant, and assembling context for downstream LLM calls.

---

## 3. How It's Deployed & Wired Together

### Deployment Mechanism

All Tier-0 deployments are driven by **Ansible playbooks** in `homelab-iac`, verified with `--check --diff` before any apply (per DIR-007).

| Playbook | Target | Purpose |
|----------|--------|---------|
| `appliance.yml` | `appliance` | Baseline Alpine setup |
| `deploy_tier0_router.yml` | `agx-orin` → `orin-nano` | Package & deploy router LLM |
| `migrate-tier0-to-orin-nano.yml` | `orin-nano` | Sidecar migration |

### Router Deployment Flow

1. **Package binaries** from `agx-orin`: archives `/opt/llama.cpp/build/bin` into a tarball, fetches it to the control plane.
2. **Deploy to `orin-nano`**: unarchives binaries to `/opt/llama.cpp/build/`, downloads the Qwen2.5-3B GGUF model from Hugging Face to `/opt/models/`.
3. **Install systemd unit** `raphael-router.service`: runs as user `maynard`, sets `LD_LIBRARY_PATH` to include CUDA libs, starts `llama-server` on `0.0.0.0:8085` with full GPU offload.
4. **Enable & start** the service with `daemon_reload`.

### Sidecar Migration Flow

1. Installs system audio deps (`ffmpeg`, `libsndfile1`) and Python tooling.
2. Creates directory tree under `/opt/raphael-multimodal` and `/opt/raphael-rag` on NVMe.
3. Builds an isolated Python venv, installs `faster-whisper`, `kokoro-onnx`, `onnxruntime`, `fastapi`, `uvicorn`.
4. Copies pre-staged Kokoro ONNX model + voices from `ai-master`.
5. Writes DSP parameters and STT server code with homelab vocabulary bias.

### Network & Data Flow

```
User Request
    │
    ▼
raphael-router (:8085)  ──►  Intent Classification
    │                              │
    │         ┌────────────────────┘
    │         ▼
    │   Escalate to heavier model / tool call
    │
    ├── Audio in ──► raphael-stt (:8001) ──► Text
    ├── Text out ──► raphael-tts (:8880) ──► Audio
    └── Context lookup ──► rag-api (:8002) ──► qdrant (:6333)
```

All services bind `0.0.0.0` on the Orin Nano, reachable at Layer 2 from any flat-network node (VLAN toggle on the Goalake core switch stays OFF per DIR-004). No hardcoded IPs—everything resolves through inventory variables (DIR-006).

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 03:03 AM EST.*
