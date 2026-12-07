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

This is the **fast triage brain**. Every incoming user request hits this 3B-parameter Qwen model first. It classifies intent, routes to the correct downstream handler, and can answer simple queries directly without waking heavier models. The model is quantised to Q4_K_M to keep latency low and fit comfortably in the Orin Nano's memory. All transformer layers are offloaded to GPU (`--n-gpu-layers 99`) for maximum throughput.

### STT Sidecar (`raphael-stt`)

A FastAPI server wrapping **faster-whisper** (`small.en` model, int8 quantisation). It accepts audio uploads at `/v1/audio/transcriptions` and returns transcribed text. A built-in homelab vocabulary prompt primes the model to correctly recognise domain-specific terms like "Raphael", "SeaweedFS", "Qdrant", and "Proxmox".

### TTS Sidecar (`raphael-tts`)

A FastAPI server using **Kokoro-82M** (ONNX runtime) for text-to-speech synthesis. It applies a custom DSP profile (`raphael_dsp.json`) with pitch lift, pre-emphasis, and multi-tap reverb to give the voice a distinctive character. The model and voice bundle are pre-staged and copied from `ai-master`.

### RAG Sidecar (`raphael-rag`)

A FastAPI-based retrieval-augmented generation API on port `8002`, backed by a **Qdrant** vector database on port `6333`. It stores embeddings in `/opt/raphael-rag/qdrant_storage` on the Orin Nano's NVMe. The RAG index is re-indexed whenever wiki content changes, keeping the knowledge base current.

---

## 3. How It Is Deployed & Wired Together

### Playbook Execution Flow

| Playbook | Target Host | Purpose |
|----------|-------------|---------|
| `appliance.yml` | `appliance` | Installs packages, configures sudo, enables OpenRC services |
| `deploy_tier0_router.yml` | `agx-orin` → `orin-nano` | Packages binaries from AGX Orin, deploys router to Orin Nano |
| `migrate-tier0-to-orin-nano.yml` | `orin-nano` + `agx-orin` | Deploys sidecars on Orin Nano, decommissions from AGX Orin |

### Router Deployment Details

The `deploy_tier0_router.yml` playbook runs in two stages:

1. **Stage 1 (agx-orin):** Archives `/opt/llama.cpp/build/bin` into `/tmp/llama-bin-orin.tar.gz`, then fetches it to the control plane.
2. **Stage 2 (orin-nano):** Creates directories (`/opt/llama.cpp/build`, `/opt/models`), unarchives the ARM64 SM87 binaries, downloads the Qwen2.5-3B-Instruct Q4_K_M GGUF from Hugging Face, and writes the systemd unit.

The **systemd unit** (`raphael-router.service`) runs as user `maynard`, sets `LD_LIBRARY_PATH` to include both the llama build directory and `/usr/local/cuda/lib64`, and launches `llama-server` with:

```
llama-server -m /opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf \
  --host 0.0.0.0 --port 8085 --ctx-size 8192 --n-gpu-layers 99
```

It is configured with `Restart=always` and `RestartSec=5` for resilience.

### Sidecar Migration Details

The `migrate-tier0-to-orin-nano.yml` playbook:

1. Installs system dependencies (`ffmpeg`, `libsndfile1`, `python3-venv`).
2. Creates the directory tree under `/opt/raphael-multimodal` and `/opt/raphael-rag`.
3. Builds an isolated Python venv and installs `faster-whisper`, `kokoro-onnx`, `onnxruntime`, `fastapi`, `uvicorn`, and friends.
4. Copies the Kokoro-82M ONNX model and voice bundle from `/tmp/kokoro-stage/`.
5. Writes the DSP parameter file and STT server script.
6. Enables and starts `raphael-stt`, `raphael-tts`, and `raphael-rag` as systemd services.
7. **Health-checks** each service via `http://localhost:<port>/health` with 10 retries at 2-second intervals.
8. **Decommissions** the same services on `agx-orin` by stopping and disabling them.

### Port Map (Orin Nano)

| Port | Service | Protocol |
|------|---------|----------|
| `8085` | Raphael Router (llama-server) | HTTP |
| `8001` | STT (faster-whisper) | HTTP |
| `8880` | TTS (Kokoro-82M) | HTTP |
| `8002` | RAG API | HTTP |
| `6333` | Qdrant vector DB | HTTP/gRPC |

### Data Flow

```
User Request → Raphael Router (:8085) → Intent Classification
  ├─ Simple query → Direct answer (no escalation)
  ├─ Voice input → STT (:8001) → Text → Router
  ├─ Knowledge lookup → RAG API (:8002) → Qdrant (:6333)
  └─ Complex query → Escalate to heavier model (Tier-1)
```

All state files (`chat_threads.json`, `chat_history.json`) are migrated to Orin Nano NVMe per the `offload-thread-state.yml` playbook, keeping the control plane (`ai-master`) stateless.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 05:20 AM EST.*
