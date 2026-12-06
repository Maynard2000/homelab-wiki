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

**Installed packages:** `bash`, `curl`, `dnsmasq`, `dosfstools`, `e2fsprogs`, `git`, `iptables`, `openssh`, `openssl`, `py3-pip`, `py3-virtualenv`, `python3`, `sudo`.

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

This is the **fast triage brain**. Every incoming user request hits this 3B-parameter Qwen model first. It classifies intent, routes to the correct downstream handler, and can answer simple queries directly — all in under a second thanks to full GPU offload on the Orin Nano's SM87 architecture. It speaks the standard llama.cpp OpenAI-compatible API on port `8085`.

### STT Sidecar (`raphael-stt`)

A FastAPI server wrapping **faster-whisper** (`small.en` model, int8 quantization). It accepts audio uploads at `/v1/audio/transcriptions` and returns text. A built-in homelab vocabulary prompt biases recognition toward domain terms like "SeaweedFS," "Proxmox," and "Tailscale."

### TTS Sidecar (`raphael-tts`)

Runs **Kokoro-82M** via ONNX Runtime with a custom DSP post-processing chain (pitch lift, pre-emphasis, multi-tap reverb). The DSP parameters are mathematically fitted (`mse_loss: 0.20101`) to give Raphael its characteristic voice timbre.

### RAG Sidecar (`raphael-rag`)

A FastAPI service that queries a **Qdrant** vector database (port `6333`) for retrieval-augmented generation. Storage lives on the Orin Nano's NVMe at `/opt/raphael-rag/qdrant_storage`.

---

## 3. How It Is Deployed & Wired Together

### Deployment Flow

```
┌─────────────┐   fetch tarball    ┌────────────┐   unarchive + download model   ┌───────────┐
│  agx-orin   │ ──────────────────▶│ Control    │ ──────────────────────────────▶│ orin-nano │
│ (build bin) │                    │  Plane     │                                │           │
└─────────────┘                    └────────────┘                                └───────────┘
```

1. **`deploy_tier0_router.yml` — Phase 1:** Archives `/opt/llama.cpp/build/bin` on `agx-orin` into `/tmp/llama-bin-orin.tar.gz`, then fetches it to the control plane.
2. **Phase 2:** On `orin-nano`, creates directories (`/opt/llama.cpp/build`, `/opt/models`), unarchives the ARM64 binaries, and downloads the Qwen2.5-3B GGUF from Hugging Face.
3. **Phase 3:** Writes the systemd unit, enables it, and starts `raphael-router.service`.

### Systemd Unit Details (`raphael-router.service`)

```ini
[Unit]
Description=Raphael Tier-0 Fast Triage Router (Qwen2.5-3B)
After=network.target

[Service]
Type=simple
User=maynard
WorkingDirectory=/opt/llama.cpp/build/bin
Environment="LD_LIBRARY_PATH=/opt/llama.cpp/build/bin:/usr/local/cuda/lib64"
ExecStart=/opt/llama.cpp/build/bin/llama-server \
  -m /opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf \
  --host 0.0.0.0 --port 8085 --ctx-size 8192 --n-gpu-layers 99
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

Key points: `LD_LIBRARY_PATH` includes CUDA libs for GPU inference; `Restart=always` ensures the router self-heals; the handler triggers a restart on any unit-file change.

### Migration Playbook (`migrate-tier0-to-orin-nano.yml`)

This playbook performs a **hot swap** of sidecar services:

| Step | Host | Action |
|------|------|--------|
| 1 | `orin-nano` | Install system deps (`ffmpeg`, `libsndfile1`), create venv, pip-install `faster-whisper`, `kokoro-onnx`, `onnxruntime`, `FastAPI`, `uvicorn` |
| 2 | `orin-nano` | Copy Kokoro ONNX model + voices from staging, write DSP config, write STT/TTS/RAG server scripts |
| 3 | `orin-nano` | Enable and start `raphael-stt`, `raphael-tts`, `raphael-rag` via systemd |
| 4 | `orin-nano` | Health-check all three endpoints (`/health`) with 10 retries, 2s delay |
| 5 | `agx-orin` | Stop and disable the same three services (decommission) |

### Data Flow Summary

```
User Request
    │
    ▼
raphael-router (:8085)  ── simple query? ──▶ direct answer
    │
    ├─ voice input? ──▶ raphael-stt (:8001) ──▶ text ──▶ router
    ├─ voice output? ─▶ raphael-tts (:8880) ◀── text
    └─ needs context? ▶ raphael-rag (:8002) ◀──▶ Qdrant (:6333)
```

### Appliance Playbook (`appliance.yml`)

The appliance is configured idempotently: packages are installed via `community.general.apk`, sudoers is locked down with `visudo` validation, and OpenRC services (`sshd`, `acpid`, `syslog`) are enabled. The `usb0` interface (gadget mode) and `wlan0` are present but down by default — the Pi communicates over `eth0` at 1 Gb/s.

### Hardware-Agnostic Design

Per the Flux-Resilient Hardware rule, no playbooks hardcode block-device paths, interface names, or RAM specs. Live hardware facts live exclusively in `~/homelab-iac/hardware/<node>.yaml`, generated by `hardware_inventory`. Playbooks reference roles and services declaratively, making them portable across node replacements.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 11:35 UTC.*
