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

This is the **fast triage brain**. Every incoming user request hits this 3B-parameter Qwen model first. It classifies intent, routes to the correct downstream handler, and can answer simple queries directly without waking heavier models. The model runs via `llama-server` with full GPU offload (`--n-gpu-layers 99`), an 8192-token context window, and listens on port `8085`.

### STT Sidecar (`raphael-stt`)

A FastAPI server wrapping **faster-whisper** (`small.en` model, int8 quantization). It accepts audio uploads at `/v1/audio/transcriptions` and returns transcribed text. A built-in homelab vocabulary prompt primes the model for domain-specific terms like "SeaweedFS," "Orin Nano," and "Proxmox."

### TTS Sidecar (`raphael-tts`)

Runs **Kokoro-82M** via ONNX Runtime with a custom DSP layer (`raphael_dsp.json`) that applies pitch lift, pre-emphasis, and multi-tap reverb to shape the voice character. Serves on port `8880`.

### RAG Sidecar (`raphael-rag`)

A retrieval-augmented generation API on port `8002`, backed by a **Qdrant** vector store on port `6333`. Storage lives at `/opt/raphael-rag/qdrant_storage` on the Orin Nano's NVMe.

---

## 3. How It Is Deployed & Wired Together

### Playbook Execution Flow

| Playbook | Target Host | Purpose |
|----------|-------------|---------|
| `appliance.yml` | `appliance` | Installs packages via `apk`, configures sudoers, enables OpenRC services |
| `deploy_tier0_router.yml` | `agx-orin` → `orin-nano` | Packages ARM64 binaries from AGX Orin, deploys to Orin Nano |
| `migrate-tier0-to-orin-nano.yml` | `orin-nano` then `agx-orin` | Deploys sidecars on Orin Nano, then stops/disables them on AGX Orin |

### Router Deployment Detail (`deploy_tier0_router.yml`)

1. **Binary staging:** Archives `/opt/llama.cpp/build/bin` from the AGX Orin, fetches the tarball to the control plane, then unarchives it on the Orin Nano at `/opt/llama.cpp/build/`.
2. **Model download:** Pulls `Qwen2.5-3B-Instruct-Q4_K_M.gguf` from Hugging Face into `/opt/models/`.
3. **Systemd unit:** Writes `/etc/systemd/system/raphael-router.service` with `User=maynard`, `WorkingDirectory=/opt/llama.cpp/build/bin`, sets `LD_LIBRARY_PATH` to include CUDA libs, and starts `llama-server` with flags `--host 0.0.0.0 --port 8085 --ctx-size 8192 --n-gpu-layers 99`. Restarts on failure after 5 seconds.

### Sidecar Migration Detail (`migrate-tier0-to-orin-nano.yml`)

1. **System deps:** Installs `ffmpeg`, `libsndfile1`, `python3-venv`, `python3-pip` via `apt`.
2. **Directory structure:** Creates `/opt/raphael-multimodal/{stt,tts,tts/kokoro}` and `/opt/raphael-rag/{qdrant_storage,cache}`.
3. **Python venv:** Creates an isolated venv at `/opt/raphael-multimodal/venv` and installs `fastapi`, `uvicorn`, `faster-whisper`, `kokoro-onnx`, `onnxruntime`, `soundfile`, `numpy`.
4. **Model assets:** Copies pre-staged Kokoro ONNX model and voices bundle from `/tmp/kokoro-stage/` on the control plane.
5. **Service enablement:** Runs `systemctl enable --now` for `raphael-stt`, `raphael-tts`, `raphael-rag` with `daemon_reload: true`.
6. **Health verification:** Polls `http://localhost:{port}/health` on each service (10 retries, 2s delay).
7. **Decommission:** Stops and disables the same three services on `agx-orin` (with `failed_when: false` for idempotency).

### Data Flow Summary

```
User Request
    │
    ▼
raphael-router (:8085)  ──►  Simple query? Answer directly.
    │                              Complex? Escalate.
    ▼
raphael-stt (:8001)  ◄── Audio input
raphael-tts (:8880)  ──►  Voice output
raphael-rag (:8002)  ◄──►  Qdrant (:6333) for retrieval
```

All Tier-0 services run under user `maynard` on the Orin Nano, managed by systemd, and are reachable on the local network via `0.0.0.0` binding. The appliance node remains isolated at the network edge, handling DNS/DHCP/firewall duties without any AI dependency.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 07:27 AM EST.*
