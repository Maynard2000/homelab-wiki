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

Serves text-to-speech using **Kokoro-82M** (ONNX format) with a custom DSP layer. The DSP parameters (`raphael_dsp.json`) apply pitch lift (1.08×), pre-emphasis, multi-tap reverb, and stereo widening to give the voice a distinctive character. Model weights and voice bundles are pre-staged from `ai-master`.

### RAG Sidecar (`raphael-rag`)

A retrieval-augmented generation API on port `8002`, backed by a **Qdrant** vector store on port `6333`. It indexes homelab documentation and wiki pages so downstream LLM calls can ground answers in current infrastructure state.

---

## 3. How It Is Deployed & Wired Together

### Playbook Execution Flow

| Playbook | Target Host(s) | Purpose |
|----------|---------------|---------|
| `appliance.yml` | `appliance` | Install packages, configure sudo, enable OpenRC services |
| `deploy_tier0_router.yml` | `agx-orin` → `orin-nano` | Package ARM64 binaries from AGX Orin, deploy router on Orin Nano |
| `migrate-tier0-to-orin-nano.yml` | `orin-nano` → `agx-orin` | Stand up STT/TTS/RAG on Orin Nano, then decommission from AGX Orin |

### Router Deployment Detail (`deploy_tier0_router.yml`)

1. **Binary staging:** Archives `/opt/llama.cpp/build/bin` on `agx-orin`, fetches the tarball to the control plane, then unarchives it on `orin-nano` at `/opt/llama.cpp/build/`.
2. **Model download:** Pulls the GGUF file from `huggingface.co` into `/opt/models/` (300 s timeout).
3. **Systemd unit:** Writes `/etc/systemd/system/raphael-router.service` with `User=maynard`, `WorkingDirectory=/opt/llama.cpp/build/bin`, sets `LD_LIBRARY_PATH` to include CUDA libs, and launches `llama-server` with flags `--host 0.0.0.0 --port 8085 --ctx-size 8192 --n-gpu-layers 99`. `Restart=always` with a 5-second backoff ensures resilience.
4. **Enable & start:** `daemon_reload: true`, `enabled: true`, `state: started`.

### Sidecar Migration Detail (`migrate-tier0-to-orin-nano.yml`)

1. **System deps:** Installs `python3-venv`, `ffmpeg`, `libsndfile1`, `curl` via `apt`.
2. **Directory tree:** Creates `/opt/raphael-multimodal/` (STT, TTS, Kokoro) and `/opt/raphael-rag/` (Qdrant storage, cache) on NVMe.
3. **Python venv:** Isolated at `/opt/raphael-multimodal/venv` with `fastapi`, `uvicorn`, `faster-whisper`, `kokoro-onnx`, `onnxruntime`, `soundfile`, `numpy`.
4. **Model assets:** Copies Kokoro ONNX model + voice bundle from `/tmp/kokoro-stage/` on the control plane.
5. **Service enablement:** Enables and starts `raphael-stt`, `raphael-tts`, `raphael-rag` via systemd.
6. **Health verification:** Polls `http://localhost:{port}/health` on each service (10 retries, 2 s delay).
7. **Decommission:** Stops and disables the same three services on `agx-orin` (`failed_when: false` for idempotency).

### Data Flow Summary

```
User Request
    │
    ▼
raphael-router (orin-nano:8085)  ──intent classification──▶  downstream handler
    │
    ├── audio in ──▶ raphael-stt (orin-nano:8001) ──text──▶ router/LLM
    ├── text out ──▶ raphael-tts (orin-nano:8880) ──audio──▶ user
    └── context lookup ──▶ raphael-rag (orin-nano:8002) ──▶ Qdrant (orin-nano:6333)
```

### Hardware-Agnostic Design

Per the Flux-Resilient Hardware & Playbook Rule, playbooks never hardcode mutable hardware state (block device paths, interface names, RAM specs). Live hardware facts live in `~/homelab-iac/hardware/<node>.yaml`, generated by `hardware_inventory` and `discover_nodes`. The appliance node's `appliance.yaml` inventory file records its NICs (`eth0` at 1000 Mb/s, `wlan0` down, `usb0` down) and CPU topology without baking those into playbooks.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 01:06 AM EST.*
