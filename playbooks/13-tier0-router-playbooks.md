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

A FastAPI server wrapping **faster-whisper** (`small.en` model, int8 quantization). It accepts audio uploads at `/v1/audio/transcriptions` and returns transcribed text. A built-in homelab vocabulary prompt primes the model for domain-specific terms like "SeaweedFS," "Qdrant," and "Proxmox." Health is exposed at `/health`.

### TTS Sidecar (`raphael-tts`)

A FastAPI server using **Kokoro-82M** (ONNX runtime) for speech synthesis. It applies a custom DSP profile (`raphael_dsp.json`) with pitch lift, pre-emphasis, multi-tap delay, and stereo widening — mathematically fitted parameters that give Raphael its characteristic voice. The model and voice bundle are pre-staged from `ai-master`.

### RAG Sidecar (`raphael-rag`)

A retrieval-augmented generation API on port `8002`, backed by a **Qdrant** vector database on port `6333`. It stores embeddings of wiki pages, documentation, and homelab state. When the router escalates a query that needs factual grounding, the RAG sidecar supplies relevant context chunks.

---

## 3. How It Is Deployed & Wired Together

### Playbook Execution Flow

| Playbook | Target Host(s) | Purpose |
|----------|---------------|---------|
| `appliance.yml` | `appliance` | Install packages, configure sudo, enable OpenRC services |
| `deploy_tier0_router.yml` | `agx-orin` → `orin-nano` | Package binaries from AGX Orin, deploy router on Orin Nano |
| `migrate-tier0-to-orin-nano.yml` | `orin-nano` → `agx-orin` | Stand up sidecars on Orin Nano, tear down from AGX Orin |

### Router Deployment Details (`deploy_tier0_router.yml`)

1. **Binary packaging:** Archives `/opt/llama.cpp/build/bin` from `agx-orin` into `/tmp/llama-bin-orin.tar.gz`, fetches it to the control plane.
2. **Unarchive on Orin Nano:** Extracts ARM64 SM87 binaries into `/opt/llama.cpp/build/`.
3. **Model download:** Pulls `Qwen2.5-3B-Instruct-Q4_K_M.gguf` from `huggingface.co` into `/opt/models/`.
4. **Systemd unit installed** at `/etc/systemd/system/raphael-router.service`:
   - `User=maynard`, `WorkingDirectory=/opt/llama.cpp/build/bin`
   - `LD_LIBRARY_PATH` includes CUDA libs
   - `ExecStart` runs `llama-server` with `--host 0.0.0.0 --port 8085 --ctx-size 8192 --n-gpu-layers 99`
   - `Restart=always`, `RestartSec=5`
5. **Enable & start** via `systemd` module with `daemon_reload: true`.

### Sidecar Migration Details (`migrate-tier0-to-orin-nano.yml`)

1. **System dependencies** installed via `apt` (ffmpeg, libsndfile1, python3-venv).
2. **Directory structure** created on NVMe: `/opt/raphael-multimodal/{stt,tts}`, `/opt/raphael-rag/{qdrant_storage,cache}`.
3. **Python venv** at `/opt/raphael-multimodal/venv` with `faster-whisper`, `kokoro-onnx`, `onnxruntime`, `fastapi`, `uvicorn`.
4. **Kokoro model** (`kokoro-v1.0.onnx`, `voices-v1.0.bin`) copied from staging.
5. **DSP parameters** written to `raphael_dsp.json`.
6. **STT server** (`server.py`) deployed with homelab vocabulary prompt.
7. **Health verification:** Playbook hits `/health` on ports `8001`, `8880`, `8002` with 10 retries (2s delay).
8. **Decommission from AGX Orin:** Stops and disables `raphael-stt`, `raphael-tts`, `raphael-rag` on `agx-orin` (`failed_when: false` for idempotency).

### Network & Data Flow

```
User Request
    │
    ▼
raphael-router (orin-nano:8085)
    │
    ├─ Simple query → direct answer
    │
    ├─ Needs voice input → raphael-stt (orin-nano:8001)
    ├─ Needs voice output → raphael-tts (orin-nano:8880)
    └─ Needs knowledge → raphael-rag (orin-nano:8002) → Qdrant (orin-nano:6333)
```

All Tier-0 services co-reside on the Orin Nano, sharing GPU memory and NVMe storage. The appliance node remains isolated at the network edge, handling DNS/DHCP/firewall without AI dependencies. The `offload-thread-state.yml` playbook further ensures the control plane stays stateless by migrating `chat_threads.json` to Orin Nano NVMe and removing local state files from `ai-master`.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 17:19 UTC.*
