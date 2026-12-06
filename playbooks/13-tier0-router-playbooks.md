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

This is the **fast triage brain**. Every incoming user request hits this 3B-parameter Qwen model first. It classifies intent, routes to the correct downstream handler, and can answer simple queries directly without waking a larger model. Running on the Orin Nano with full GPU offload, it achieves sub-second latency.

### STT Sidecar (`raphael-stt`)

A FastAPI server wrapping **faster-whisper** (`small.en` model, int8 quantization). It accepts audio uploads at `/v1/audio/transcriptions` and returns transcribed text. A built-in homelab vocabulary prompt primes the model for domain-specific terms like "SeaweedFS," "Tailscale," and "Proxmox."

### TTS Sidecar (`raphael-tts`)

Serves **Kokoro-82M** (ONNX format) for text-to-speech synthesis. A custom DSP layer (`raphael_dsp.json`) applies pitch lift, pre-emphasis, and multi-tap reverb to shape the voice character. The model and voice bundle are pre-staged from `ai-master` and stored under `/opt/raphael-multimodal/tts/kokoro`.

### RAG Sidecar (`raphael-rag`)

A retrieval-augmented generation API on port `8002`, backed by a **Qdrant** vector database on port `6333`. It stores embeddings of homelab documentation and code, enabling semantic search before heavier LLM reasoning.

---

## 3. How It Is Deployed & Wired Together

### Playbook Execution Flow

| Playbook | Target Host | Purpose |
|----------|-------------|---------|
| `appliance.yml` | `appliance` | Install packages, configure sudoers, enable OpenRC services |
| `deploy_tier0_router.yml` | `agx-orin` → `orin-nano` | Package binaries from AGX Orin, deploy router on Orin Nano |
| `migrate-tier0-to-orin-nano.yml` | `orin-nano` + `agx-orin` | Stand up sidecars on Orin Nano, tear down from AGX Orin |

### Router Deployment Detail (`deploy_tier0_router.yml`)

1. **Binary staging:** Archives `/opt/llama.cpp/build/bin` from `agx-orin`, fetches the tarball to the control plane, then unarchives it on `orin-nano` at `/opt/llama.cpp/build/`.
2. **Model download:** Pulls `Qwen2.5-3B-Instruct-Q4_K_M.gguf` from Hugging Face into `/opt/models/` (300 s timeout).
3. **Systemd unit:** Writes `/etc/systemd/system/raphael-router.service` with `ExecStart` pointing to `llama-server` with flags `--host 0.0.0.0 --port 8085 --ctx-size 8192 --n-gpu-layers 99`. Sets `LD_LIBRARY_PATH` to include CUDA libs. Restarts on failure after 5 s.
4. **Enable & start:** `daemon_reload: true`, `enabled: true`, `state: started`.

### Sidecar Migration Detail (`migrate-tier0-to-orin-nano.yml`)

1. **System deps:** Installs `ffmpeg`, `libsndfile1`, `python3-venv`, `python3-pip`, `curl` via `apt`.
2. **Directory tree:** Creates `/opt/raphael-multimodal/{stt,tts,tts/kokoro}` and `/opt/raphael-rag/{qdrant_storage,cache}` on NVMe.
3. **Python venv:** Isolated venv at `/opt/raphael-multimodal/venv` with `fastapi`, `uvicorn`, `faster-whisper`, `kokoro-onnx`, `onnxruntime`, `soundfile`, `numpy`.
4. **Model copy:** Kokoro ONNX model and voices bundle copied from `/tmp/kokoro-stage/` on the control plane.
5. **Health verification:** Polls `http://localhost:{port}/health` on ports `8001`, `8880`, `8002` with 10 retries at 2 s intervals.
6. **Decommission AGX Orin:** Stops and disables `raphael-stt`, `raphael-tts`, `raphael-rag` on `agx-orin` (`failed_when: false` for idempotency).

### Data Flow Summary

```
User Request
    │
    ▼
raphael-router (orin-nano:8085)  ← intent classification
    │
    ├─ Simple query → direct LLM answer
    │
    ├─ Voice input → raphael-stt (orin-nano:8001) → text → router
    │
    ├─ Knowledge lookup → raphael-rag (orin-nano:8002) → Qdrant (6333)
    │
    └─ Voice output → raphael-tts (orin-nano:8880) → audio stream
```

All Tier-0 services run under systemd on the Orin Nano, owned by user `maynard`, with state persisted on NVMe. The appliance node remains stateless infrastructure — no AI models, no persistent application data.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 15:21 UTC.*
