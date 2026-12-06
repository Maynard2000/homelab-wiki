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

This is the **fast triage brain**. Every incoming user request hits this 3B-parameter Qwen model first. It classifies intent, routes to the correct downstream handler, and can answer simple queries directly without waking a larger model. Running on the Orin Nano with full GPU offload (`--n-gpu-layers 99`) and an 8192-token context window, it delivers sub-second latency. The model file (`Qwen2.5-3B-Instruct-Q4_K_M.gguf`) is downloaded from Hugging Face and served via `llama-server` on port `8085`.

### STT Sidecar (`raphael-stt`)

A FastAPI server wrapping **faster-whisper** (`small.en` model, int8 quantization). It accepts audio uploads at `/v1/audio/transcriptions` and returns transcribed text. A built-in homelab vocabulary prompt primes the model for domain-specific terms like "Raphael," "SeaweedFS," "Qdrant," and "Proxmox." Health is checked at `/health`.

### TTS Sidecar (`raphael-tts`)

A FastAPI server using **Kokoro-82M** (ONNX format) for text-to-speech synthesis. It applies a custom DSP profile (`raphael_dsp.json`) with mathematically fitted parameters — pitch lift, pre-emphasis, multi-tap delay, and stereo widening — to give the voice a distinct character. The ONNX model and voice bundle are pre-staged and copied from `ai-master`.

### RAG Sidecar (`raphael-rag`)

A retrieval-augmented generation API on port `8002`, backed by a **Qdrant** vector database on port `6333`. It provides semantic search over indexed documents, feeding context to heavier LLMs downstream.

---

## 3. How It Is Deployed & Wired Together

### Playbook Execution Flow

| Playbook | Target Host(s) | Purpose |
|----------|----------------|---------|
| `appliance.yml` | `appliance` | Installs packages via `apk`, configures sudoers, enables OpenRC services |
| `deploy_tier0_router.yml` | `agx-orin` → `orin-nano` | Packages ARM64 binaries from AGX Orin, deploys router on Orin Nano |
| `migrate-tier0-to-orin-nano.yml` | `orin-nano` → `agx-orin` | Deploys STT/TTS/RAG on Orin Nano, then stops them on AGX Orin |

### Router Deployment Details (`deploy_tier0_router.yml`)

1. **Binary staging:** Archives `/opt/llama.cpp/build/bin` from the AGX Orin into `/tmp/llama-bin-orin.tar.gz`, fetches it to the control plane, then unarchives it on the Orin Nano at `/opt/llama.cpp/build/`.
2. **Model download:** Pulls `Qwen2.5-3B-Instruct-Q4_K_M.gguf` from Hugging Face into `/opt/models/` (300-second timeout).
3. **Systemd unit:** Writes `/etc/systemd/system/raphael-router.service` with:
   - `User=maynard`, `WorkingDirectory=/opt/llama.cpp/build/bin`
   - `LD_LIBRARY_PATH` set to include CUDA libs
   - `ExecStart` invokes `llama-server` with `--host 0.0.0.0 --port 8085 --ctx-size 8192 --n-gpu-layers 99`
   - `Restart=always`, `RestartSec=5`
4. **Activation:** `daemon_reload`, `enabled: true`, `state: started`. A handler restarts the service if the unit file changes.

### Sidecar Migration Details (`migrate-tier0-to-orin-nano.yml`)

1. **System deps:** Installs `python3-venv`, `ffmpeg`, `libsndfile1`, `curl` via `apt`.
2. **Directory structure:** Creates `/opt/raphael-multimodal/` (with `stt/`, `tts/`, `kokoro/` subdirs) and `/opt/raphael-rag/` (with `qdrant_storage/`, `cache/`) on NVMe.
3. **Python venv:** Isolated at `/opt/raphael-multimodal/venv` with `fastapi`, `uvicorn`, `faster-whisper`, `kokoro-onnx`, `onnxruntime`, `soundfile`, `numpy`.
4. **Model assets:** Copies Kokoro ONNX model and voices from `/tmp/kokoro-stage/` on the control plane.
5. **Service activation:** Enables and starts `raphael-stt`, `raphael-tts`, `raphael-rag` via systemd, then polls `/health` on each port (10 retries, 2-second delay).
6. **Decommission:** Stops and disables the same three services on `agx-orin` (`failed_when: false` for idempotency).

### Data Flow Summary

```
User Request
    │
    ▼
raphael-router (:8085)  ──►  Intent Classification
    │                              │
    │  simple query?              │ complex?
    ▼                              ▼
  Direct Answer          Escalate to heavier LLM
                              │
                    ┌─────────┼─────────┐
                    ▼         ▼         ▼
              raphael-stt  raphael-tts  raphael-rag
               (:8001)      (:8880)      (:8002)
                                          │
                                          ▼
                                      Qdrant (:6333)
```

All Tier-0 services run under user `maynard` on the Orin Nano, bound to `0.0.0.0` for cluster-internal access. The appliance node remains isolated at the network edge, providing DNS/DHCP and firewall without any AI dependency.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 19:25 UTC.*
