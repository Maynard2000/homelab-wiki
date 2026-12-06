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

This is the **fast triage brain**. Every incoming user request hits this 3B-parameter Qwen model first. It classifies intent, routes to the correct downstream handler, and can answer simple queries directly without waking a larger model. Running on the Orin Nano's GPU with all layers offloaded (`--n-gpu-layers 99`), it achieves sub-second latency. The model file (`Qwen2.5-3B-Instruct-Q4_K_M.gguf`) is downloaded from Hugging Face and stored at `/opt/models/`. The `llama-server` binary is not compiled on-device — it is cross-packaged from the AGX Orin's pre-built ARM64 SM87 binaries, archived, fetched to the control plane, then unarchived on the Orin Nano.

### STT Sidecar (`raphael-stt`)

A FastAPI server wrapping **faster-whisper** (`small.en` model, int8 quantization). It accepts audio uploads at `/v1/audio/transcriptions` and returns transcribed text. A built-in homelab vocabulary prompt primes the model for domain-specific terms like "SeaweedFS," "Proxmox," and "Qdrant."

### TTS Sidecar (`raphael-tts`)

A FastAPI server using **Kokoro-82M** (ONNX format) for text-to-speech synthesis. It applies a custom DSP profile (`raphael_dsp.json`) with pitch lift, pre-emphasis, and multi-tap reverb to shape the voice character. Model weights and voice bundles are pre-staged from `ai-master`.

### RAG Sidecar (`raphael-rag`)

A retrieval-augmented generation API on port `8002`, backed by a **Qdrant** vector database on port `6333`. It stores embeddings of wiki pages and documentation, enabling semantic search before heavier models generate answers.

---

## 3. How It Is Deployed & Wired Together

### Playbook Execution Flow

| Playbook | Target Host | Purpose |
|----------|-------------|---------|
| `appliance.yml` | `appliance` | Install packages, configure sudo, enable OpenRC services |
| `deploy_tier0_router.yml` | `agx-orin` → `orin-nano` | Package binaries from AGX, deploy router on Orin Nano |
| `migrate-tier0-to-orin-nano.yml` | `orin-nano` then `agx-orin` | Stand up sidecars on Orin Nano, tear down from AGX |

### Router Deployment Detail (`deploy_tier0_router.yml`)

1. **Binary packaging** — On `agx-orin`, `/opt/llama.cpp/build/bin` is archived to `/tmp/llama-bin-orin.tar.gz` and fetched to the control plane.
2. **Directory setup** — On `orin-nano`, `/opt/llama.cpp/build` and `/opt/models` are created (owned by `maynard`).
3. **Binary deployment** — The tarball is unarchived into `/opt/llama.cpp/build/`.
4. **Model download** — `Qwen2.5-3B-Instruct-Q4_K_M.gguf` is pulled from `huggingface.co` into `/opt/models/`.
5. **Systemd unit** — `/etc/systemd/system/raphael-router.service` is written with `ExecStart` pointing to `llama-server` with flags `--host 0.0.0.0 --port 8085 --ctx-size 8192 --n-gpu-layers 99`. The unit runs as `maynard`, sets `LD_LIBRARY_PATH` to include CUDA libs, and restarts on failure after 5 seconds.
6. **Enable & start** — `daemon_reload`, `enabled: true`, `state: started`.

### Sidecar Migration Detail (`migrate-tier0-to-orin-nano.yml`)

1. **System deps** — `python3-venv`, `ffmpeg`, `libsndfile1`, `curl` installed via `apt`.
2. **Directory tree** — `/opt/raphael-multimodal/{stt,tts,tts/kokoro}` and `/opt/raphael-rag/{qdrant_storage,cache}` created on NVMe.
3. **Python venv** — Isolated venv at `/opt/raphael-multimodal/venv` with `fastapi`, `uvicorn`, `faster-whisper`, `kokoro-onnx`, `onnxruntime`, `soundfile`, `numpy`.
4. **Model staging** — Kokoro ONNX weights and voice bundle copied from `/tmp/kokoro-stage/` on the control plane.
5. **DSP config** — `raphael_dsp.json` written with fitted parameters (pitch lift 1.08, three-tap reverb, MSE loss 0.201).
6. **Service enablement** — `raphael-stt`, `raphael-tts`, `raphael-rag` systemd units enabled and started.
7. **Health verification** — HTTP GET to `localhost:{port}/health` with 10 retries (2s delay) to confirm readiness.
8. **Decommission AGX** — Same three services stopped and disabled on `agx-orin` (`failed_when: false` for idempotency).

### Port Map (Orin Nano)

| Port | Service | Protocol |
|------|---------|----------|
| `8085` | `raphael-router` (llama-server) | HTTP |
| `8001` | `raphael-stt` | HTTP |
| `8880` | `raphael-tts` | HTTP |
| `8002` | `raphael-rag` | HTTP |
| `6333` | Qdrant (vector DB) | HTTP/gRPC |

### Data Flow Summary

```
User Request → raphael-router (:8085)
                    │
        ┌───────────┼───────────┐
        ▼           ▼           ▼
   raphael-stt   raphael-rag   (escalate to
    (:8001)       (:8002)      heavier model)
        │           │
        ▼           ▼
   audio in    Qdrant (:6333)
        │           │
        ▼           ▼
   raphael-tts
    (:8880)
        │
        ▼
   audio out
```

The appliance node sits outside this AI data flow entirely, providing only DNS, DHCP, and firewall services at the network perimeter.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 13:32 UTC.*
