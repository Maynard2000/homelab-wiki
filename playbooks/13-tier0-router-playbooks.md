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

This is the **fast triage brain**. Every incoming user request hits this 3B-parameter Qwen model first. It classifies intent, routes to the correct downstream handler, and can answer simple queries directly without waking a larger model. Running on the Orin Nano with full GPU offload (`--n-gpu-layers 99`), it achieves sub-second latency. The model file (`Qwen2.5-3B-Instruct-Q4_K_M.gguf`) is downloaded from Hugging Face and served via `llama-server` on port `8085`.

### STT Sidecar (`raphael-stt`)

A FastAPI server wrapping **faster-whisper** (`small.en` model, int8 quantization). It accepts audio uploads at `/v1/audio/transcriptions` and returns transcribed text. A built-in homelab vocabulary prompt primes the model for domain-specific terms like "Raphael," "SeaweedFS," "Qdrant," and "Proxmox." Health is exposed at `/health`.

### TTS Sidecar (`raphael-tts`)

Serves **Kokoro-82M** (ONNX format) with a custom DSP layer. The DSP parameters — pitch lift, pre-emphasis, multi-tap reverb, stereo width — are mathematically fitted (MSE loss 0.201) to produce the "Great Sage" voice character. Runs on port `8880`.

### RAG Sidecar (`raphael-rag`)

A retrieval-augmented generation API on port `8002`, backed by a **Qdrant** vector store on port `6333`. Storage lives at `/opt/raphael-rag/qdrant_storage` on the Orin Nano's NVMe. This is the same Qdrant instance that powers wiki re-indexing operations.

---

## 3. How It Is Deployed & Wired Together

### Playbook: `appliance.yml`

Targets `hosts: appliance`. Uses `community.general.apk` to install packages, writes sudoers rules granting `maynard` and `%wheel` passwordless sudo, then enables `sshd`, `acpid`, and `syslog` via OpenRC.

### Playbook: `deploy_tier0_router.yml`

A two-phase deployment:

1. **Package phase** (on `agx-orin`): Archives `/opt/llama.cpp/build/bin` into `/tmp/llama-bin-orin.tar.gz`, then fetches it to the control plane.
2. **Deploy phase** (on `orin-nano`):
   - Creates `/opt/llama.cpp/build` and `/opt/models` directories.
   - Unarchives the precompiled ARM64 SM87 binaries.
   - Downloads the GGUF model from `huggingface.co` (300s timeout).
   - Writes `raphael-router.service` to `/etc/systemd/system/` with `ExecStart` pointing to `llama-server` with flags `--host 0.0.0.0 --port 8085 --ctx-size 8192 --n-gpu-layers 99`.
   - Sets `LD_LIBRARY_PATH` to include both the llama build directory and `/usr/local/cuda/lib64`.
   - Enables and starts the unit; a handler restarts it on config change.

### Playbook: `migrate-tier0-to-orin-nano.yml`

Two host plays:

| Phase | Host | Actions |
|-------|------|---------|
| **Deploy** | `orin-nano` | Installs system deps (`ffmpeg`, `libsndfile1`), creates directory tree under `/opt/raphael-multimodal` and `/opt/raphael-rag`, builds a Python venv, installs `faster-whisper`, `kokoro-onnx`, `onnxruntime`, `fastapi`, `uvicorn`, copies Kokoro model files, writes DSP config and STT server code, enables `raphael-stt`, `raphael-tts`, `raphael-rag` systemd units, then **verifies health** by hitting `http://localhost:{port}/health` with 10 retries at 2s intervals. |
| **Decommission** | `agx-orin` | Stops and disables the same three services (`raphael-stt`, `raphael-tts`, `raphael-rag`) with `failed_when: false` to tolerate already-removed units. |

### Data Flow Summary

```
User Request
    │
    ▼
raphael-router (port 8085, Orin Nano)
    │  intent classification
    ├──► Simple answer → respond directly
    ├──► Voice input → raphael-stt (8001) → text → router
    ├──► Voice output → raphael-tts (8880) → audio
    └──► Knowledge query → raphael-rag (8002) → Qdrant (6333)
```

All sidecars and the router share the Orin Nano's NVMe storage and GPU. The AGX Orin is freed from these duties post-migration. The appliance Pi 4 remains isolated at the network edge, handling DNS/DHCP/firewall without any AI dependency.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 03:12 AM EST.*
