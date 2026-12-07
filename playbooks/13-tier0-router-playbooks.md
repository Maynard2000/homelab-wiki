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

This is the **fast triage brain**. Every incoming user request hits this 3B-parameter Qwen model first. It classifies intent, routes to the correct downstream handler, and can answer simple queries directly without waking a larger model. The model file (`Qwen2.5-3B-Instruct-Q4_K_M.gguf`) is downloaded from Hugging Face at deploy time and served via `llama-server` with full GPU offload, keeping latency minimal.

### STT Sidecar (`raphael-stt`)

A FastAPI server wrapping **faster-whisper** (`small.en` model, int8 quantisation). It accepts audio uploads at `/v1/audio/transcriptions` and returns transcribed text. A built-in homelab vocabulary prompt primes Whisper to correctly recognise domain-specific terms like *SeaweedFS*, *Tailscale*, *Proxmox*, and *Qdrant*.

### TTS Sidecar (`raphael-tts`)

A FastAPI server using **Kokoro-82M** (ONNX runtime) for text-to-speech. It applies a custom DSP profile (`raphael_dsp.json`) with mathematically fitted parameters — pitch lift, pre-emphasis, multi-tap delay gains, and stereo offset — to give the voice a distinct character. The model and voice bundle are pre-staged from `ai-master` and copied to `/opt/raphael-multimodal/tts/kokoro/`.

### RAG Sidecar (`raphael-rag`)

A retrieval-augmented generation API on port `8002`, backed by a **Qdrant** vector database on port `6333`. It stores and retrieves embeddings for the homelab's knowledge base, enabling downstream models to ground answers in documented infrastructure state.

---

## 3. How It Is Deployed & Wired Together

### Playbook Execution Flow

| Playbook | Target Host(s) | Purpose |
|----------|----------------|---------|
| `appliance.yml` | `appliance` | Install packages, configure sudo, enable OpenRC services |
| `deploy_tier0_router.yml` | `agx-orin` → `orin-nano` | Package ARM64 binaries from AGX Orin, deploy router on Orin Nano |
| `migrate-tier0-to-orin-nano.yml` | `orin-nano`, then `agx-orin` | Stand up STT/TTS/RAG on Orin Nano, then stop & disable them on AGX Orin |

### Router Deployment Detail (`deploy_tier0_router.yml`)

1. **Binary transfer:** The playbook first archives `/opt/llama.cpp/build/bin` on the AGX Orin into `/tmp/llama-bin-orin.tar.gz`, fetches it to the control plane, then unarchives it on the Orin Nano under `/opt/llama.cpp/build/`.
2. **Model download:** `ansible.builtin.get_url` pulls the GGUF file from `huggingface.co` into `/opt/models/` (300 s timeout).
3. **Systemd unit:** A `raphael-router.service` unit is written to `/etc/systemd/system/`. It runs as user `maynard`, sets `LD_LIBRARY_PATH` to include CUDA libs, and launches:
   ```
   llama-server -m /opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf \
     --host 0.0.0.0 --port 8085 --ctx-size 8192 --n-gpu-layers 99
   ```
   `Restart=always` with a 5-second backoff ensures resilience.
4. **Enable & start:** The unit is daemon-reloaded, enabled, and started immediately.

### Sidecar Migration Detail (`migrate-tier0-to-orin-nano.yml`)

1. **System deps:** `apt` installs `python3-venv`, `ffmpeg`, `libsndfile1`, `curl`.
2. **Directory tree:** Creates `/opt/raphael-multimodal/` (with `stt/`, `tts/kokoro/`) and `/opt/raphael-rag/` (with `qdrant_storage/`, `cache/`).
3. **Python venv:** A virtualenv at `/opt/raphael-multimodal/venv` receives `fastapi`, `uvicorn`, `faster-whisper`, `kokoro-onnx`, `onnxruntime`, `soundfile`, `numpy`.
4. **Model staging:** Kokoro ONNX model and voice bundle are copied from `/tmp/kokoro-stage/` on the control plane.
5. **Health verification:** After enabling all three systemd units (`raphael-stt`, `raphael-tts`, `raphael-rag`), the playbook polls each `/health` endpoint up to 10 times with a 2-second delay.
6. **Decommission:** A second play targeting `agx-orin` stops and disables the same three services there (`failed_when: false` for idempotency).

### Port Map (Orin Nano)

| Port | Service | Protocol |
|------|---------|----------|
| `8085` | `raphael-router` (llama-server) | HTTP |
| `8001` | `raphael-stt` (faster-whisper) | HTTP |
| `8880` | `raphael-tts` (Kokoro) | HTTP |
| `8002` | `raphael-rag` (RAG API) | HTTP |
| `6333` | Qdrant (vector DB) | HTTP/gRPC |

### Data Flow Summary

```
User Request
    │
    ▼
raphael-router (:8085)  ── intent classification
    │
    ├── simple query → answer directly
    │
    ├── voice input → raphael-stt (:8001) → text → router re-evaluates
    │
    ├── knowledge lookup → raphael-rag (:8002) → Qdrant (:6333) → context
    │
    └── spoken reply → raphael-tts (:8880) → audio stream
```

All Tier-0 services run under systemd on the Orin Nano, owned by `maynard`, with state persisted on NVMe. The Raspberry Pi appliance remains stateless at the network edge, providing DNS, DHCP, and firewalling without any AI dependency.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 02:32 PM EST.*
