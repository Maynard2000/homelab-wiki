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

This is the **fast triage brain**. Every incoming user request hits this 3B-parameter Qwen model first. It classifies intent, routes to the correct downstream handler, and can answer simple queries directly without waking heavier models. Running on the Orin Nano with full GPU offload (`--n-gpu-layers 99`), it achieves sub-second latency. The model is served via `llama-server`, which exposes an OpenAI-compatible API on port `8085`.

### STT Sidecar (`raphael-stt`)

A FastAPI server wrapping **faster-whisper** (`small.en` model, int8 quantization). It accepts audio uploads at `/v1/audio/transcriptions` and returns transcribed text. A built-in homelab vocabulary prompt primes the model for domain-specific terms like "SeaweedFS," "Qdrant," and "Proxmox." Health is exposed at `/health`.

### TTS Sidecar (`raphael-tts`)

A FastAPI server using **Kokoro-82M** (ONNX format) for text-to-speech synthesis. It applies a custom DSP profile (`raphael_dsp.json`) with pitch lift, pre-emphasis, and multi-tap reverb to give the voice a distinct character. The Kokoro model and voice bundle are pre-staged from `ai-master` and stored under `/opt/raphael-multimodal/tts/kokoro/`.

### RAG Sidecar (`raphael-rag`)

A retrieval-augmented generation API on port `8002`, backed by a **Qdrant** vector database on port `6333`. It stores embeddings of wiki pages and documentation, enabling semantic search before heavier LLM inference. Storage lives at `/opt/raphael-rag/qdrant_storage/`.

---

## 3. How It Is Deployed & Wired Together

### Playbook Execution Flow

| Playbook | Target Host | Purpose |
|----------|-------------|---------|
| `appliance.yml` | `appliance` | Install packages, configure sudo, enable OpenRC services |
| `deploy_tier0_router.yml` | `agx-orin` → `orin-nano` | Package binaries from AGX Orin, deploy router on Orin Nano |
| `migrate-tier0-to-orin-nano.yml` | `orin-nano` + `agx-orin` | Stand up sidecars on Orin Nano, tear down from AGX Orin |
| `offload-thread-state.yml` | `ai-master` → `orin-nano` | Move chat state to NVMe, keep control plane stateless |

### Router Deployment Detail (`deploy_tier0_router.yml`)

1. **Binary transfer:** The playbook first archives `/opt/llama.cpp/build/bin` on the AGX Orin, fetches it to the control plane, then unarchives it on the Orin Nano at `/opt/llama.cpp/build/`. This avoids recompiling ARM64 SM87 binaries on-device.
2. **Model download:** The Qwen2.5-3B-Instruct Q4_K_M GGUF file is pulled from Hugging Face (`huggingface.co`) into `/opt/models/` with a 300-second timeout.
3. **Systemd unit:** A `raphael-router.service` unit is written to `/etc/systemd/system/`. It runs as user `maynard`, sets `LD_LIBRARY_PATH` to include both the llama build directory and `/usr/local/cuda/lib64`, and launches `llama-server` with flags `--host 0.0.0.0 --port 8085 --ctx-size 8192 --n-gpu-layers 99`. The unit has `Restart=always` with a 5-second backoff.
4. **Enable & start:** The unit is daemon-reloaded, enabled, and started immediately.

### Sidecar Migration Detail (`migrate-tier0-to-orin-nano.yml`)

1. **System dependencies:** `ffmpeg`, `libsndfile1`, `python3-venv`, `python3-pip`, and `curl` are installed via `apt`.
2. **Directory structure:** `/opt/raphael-multimodal/` (with `stt/`, `tts/`, `kokoro/` subdirs) and `/opt/raphael-rag/` (with `qdrant_storage/`, `cache/`) are created on NVMe.
3. **Python venv:** An isolated virtualenv at `/opt/raphael-multimodal/venv` is created, then populated with `fastapi`, `uvicorn`, `faster-whisper`, `kokoro-onnx`, `onnxruntime`, `soundfile`, and `numpy`.
4. **Model staging:** Kokoro ONNX model and voice bundle are copied from `/tmp/kokoro-stage/` (pre-staged from `ai-master`).
5. **Service enablement:** `raphael-stt`, `raphael-tts`, and `raphael-rag` systemd units are daemon-reloaded, enabled, and started.
6. **Health verification:** Each service's `/health` endpoint is polled with up to 10 retries at 2-second intervals.
7. **Decommission:** On the AGX Orin, the same three services are stopped and disabled (`failed_when: false` to tolerate already-absent units).

### Port Map (Orin Nano)

| Port | Service | Protocol |
|------|---------|----------|
| `8085` | `raphael-router` (llama-server) | HTTP (OpenAI-compatible) |
| `8001` | `raphael-stt` (faster-whisper) | HTTP (multipart audio) |
| `8880` | `raphael-tts` (Kokoro) | HTTP |
| `8002` | `raphael-rag` (RAG API) | HTTP |
| `6333` | Qdrant (vector DB) | HTTP/gRPC |

### Data Flow Summary

```
User Request
    │
    ▼
raphael-router (:8085)  ── intent classification ──►  downstream handler
    │
    ├── Audio in?  ──►  raphael-stt (:8001)  ──►  text
    ├── Needs search?  ──►  raphael-rag (:8002)  ──►  context
    └── Needs voice out?  ──►  raphael-tts (:8880)  ──►  audio
```

All Tier-0 services run under systemd on the Orin Nano, owned by user `maynard`, with state persisted on NVMe. The appliance node remains a pure network utility with no AI dependencies.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 10:43 PM EST.*
