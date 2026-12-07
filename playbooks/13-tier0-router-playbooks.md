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

This is the **fast triage brain**. Every incoming user request hits this 3B-parameter Qwen model first. It classifies intent, routes to the correct downstream handler, and can answer simple queries directly without waking heavier models. Running on the Orin Nano's GPU with all layers offloaded, it delivers sub-second latency.

### STT Sidecar (`raphael-stt`)

A FastAPI server wrapping **faster-whisper** (`small.en` model, int8 quantization). It accepts audio uploads at `/v1/audio/transcriptions` and returns text. A built-in homelab vocabulary prompt primes the model for domain-specific terms like "Raphael," "SeaweedFS," "Qdrant," and "Proxmox."

### TTS Sidecar (`raphael-tts`)

Serves **Kokoro-82M** (ONNX format) with a custom DSP layer. The DSP parameters — pitch lift, pre-emphasis, multi-tap reverb, stereo width — are mathematically fitted to give the voice a distinct character. Runs on port `8880`.

### RAG Sidecar (`raphael-rag`)

A retrieval-augmented generation API on port `8002`, backed by a **Qdrant** vector database on port `6333`. Stores embeddings in `/opt/raphael-rag/qdrant_storage` on the Orin Nano's NVMe.

---

## 3. How It Is Deployed & Wired Together

### Playbook: `appliance.yml`

Targets `hosts: appliance`. Uses `community.general.apk` to install packages, writes a sudoers drop-in at `/etc/sudoers.d/wheel` granting passwordless sudo to `maynard` and `%wheel`, then enables `sshd`, `acpid`, and `syslog` via OpenRC.

### Playbook: `deploy_tier0_router.yml`

A two-stage playbook:

1. **Stage 1 (agx-orin):** Archives `/opt/llama.cpp/build/bin` into `/tmp/llama-bin-orin.tar.gz` and fetches it to the control plane.
2. **Stage 2 (orin-nano):**
   - Creates `/opt/llama.cpp/build` and `/opt/models`.
   - Unarchives the precompiled ARM64 SM87 binaries.
   - Downloads `Qwen2.5-3B-Instruct-Q4_K_M.gguf` from Hugging Face.
   - Writes `/etc/systemd/system/raphael-router.service` with `ExecStart` pointing to `llama-server` with flags `--host 0.0.0.0 --port 8085 --ctx-size 8192 --n-gpu-layers 99`.
   - Enables and starts the unit; a handler restarts it on config changes.

### Playbook: `migrate-tier0-to-orin-nano.yml`

A two-host playbook:

| Phase | Host | Actions |
|-------|------|---------|
| **Deploy** | `orin-nano` | Installs system deps (`ffmpeg`, `libsndfile1`), creates directory tree under `/opt/raphael-multimodal` and `/opt/raphael-rag`, builds a Python venv, installs `faster-whisper`, `kokoro-onnx`, `onnxruntime`, `fastapi`, `uvicorn`, copies Kokoro model files, writes DSP config and STT server code, enables `raphael-stt`, `raphael-tts`, `raphael-rag` systemd units, then health-checks each on its respective port with 10 retries at 2-second intervals. |
| **Decommission** | `agx-orin` | Stops and disables the same three services (`raphael-stt`, `raphael-tts`, `raphael-rag`) with `failed_when: false` to tolerate already-absent units. |

### Data Flow Summary

```
User Request
    │
    ▼
raphael-router (orin-nano:8085)  ──►  Intent Classification
    │                                        │
    │  simple query?                         │ complex?
    ▼                                        ▼
  Direct Answer              Escalate to heavier model
    │
    ├── Audio in?  ──►  raphael-stt (orin-nano:8001)
    ├── Audio out? ──►  raphael-tts (orin-nano:8880)
    └── Context?   ──►  raphael-rag (orin-nano:8002) → Qdrant (6333)
```

### Key Design Principles

- **Hardware-agnostic playbooks:** Per the Flux-Resilient rule, no playbooks hardcode mutable hardware state (RAM, block paths, interface names). Live specs come from `~/homelab-iac/hardware/<node>.yaml`.
- **Stateless control plane:** The `offload-thread-state.yml` playbook migrates `chat_threads.json` to Orin Nano NVMe and removes local state files from `ai-master`, keeping the control plane stateless.
- **All GPU offloaded:** The router uses `--n-gpu-layers 99` to push every transformer layer to the Orin Nano's GPU, ensuring minimal latency for triage decisions.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 09:45 AM EST.*
