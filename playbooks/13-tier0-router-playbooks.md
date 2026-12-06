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

A FastAPI server wrapping **faster-whisper** (`small.en` model, int8 quantization). It accepts audio uploads at `/v1/audio/transcriptions` and returns transcribed text. A built-in homelab vocabulary prompt primes the model for domain-specific terms like "Raphael," "SeaweedFS," "Qdrant," and "Proxmox."

### TTS Sidecar (`raphael-tts`)

Runs **Kokoro-82M** via ONNX Runtime with a custom DSP layer (`raphael_dsp.json`) that applies pitch lift (1.08×), pre-emphasis, and a three-tap reverb to give the voice a distinctive character. The DSP parameters were mathematically fitted (MSE loss 0.201).

### RAG Sidecar (`raphael-rag`)

A retrieval-augmented generation API on port `8002` backed by a **Qdrant** vector database on port `6333`. It stores and retrieves embeddings for the knowledge base that feeds context to larger models.

---

## 3. How It Is Deployed & Wired Together

### Playbook Execution Flow

| Playbook | Target | Purpose |
|----------|--------|---------|
| `appliance.yml` | `appliance` | Installs packages via `apk`, configures sudoers, enables OpenRC services |
| `deploy_tier0_router.yml` | `agx-orin` → `orin-nano` | Two-phase: packages ARM64 binaries from AGX Orin, then deploys to Orin Nano |
| `migrate-tier0-to-orin-nano.yml` | `orin-nano` + `agx-orin` | Stages sidecars on Orin Nano, verifies health, then decommissions from AGX Orin |

### Router Deployment Detail

The `deploy_tier0_router.yml` playbook executes in two plays:

1. **Package phase** (on `agx-orin`): Archives `/opt/llama.cpp/build/bin` into `/tmp/llama-bin-orin.tar.gz`, then fetches it to the control plane.
2. **Deploy phase** (on `orin-nano`): Creates directories (`/opt/llama.cpp/build`, `/opt/models`), unarchives the binaries, downloads the GGUF model from Hugging Face (`Qwen/Qwen2.5-3B-Instruct-GGUF`), writes the systemd unit, and enables the service.

The systemd unit runs `llama-server` as user `maynard` with `LD_LIBRARY_PATH` pointing to both the llama build directory and `/usr/local/cuda/lib64`. It binds to `0.0.0.0:8085` with `Restart=always` and a 5-second restart delay.

### Sidecar Migration Detail

The `migrate-tier0-to-orin-nano.yml` playbook:

1. Installs system dependencies (`ffmpeg`, `libsndfile1`, `python3-venv`).
2. Creates the directory tree under `/opt/raphael-multimodal` and `/opt/raphael-rag` on NVMe.
3. Builds an isolated Python venv and installs `faster-whisper`, `kokoro-onnx`, `onnxruntime`, `fastapi`, `uvicorn`, and friends.
4. Copies pre-staged Kokoro ONNX model and voice bundle from `ai-master`.
5. Writes the STT server script with the homelab vocabulary prompt.
6. Enables and starts `raphael-stt`, `raphael-tts`, `raphael-rag` via systemd.
7. **Verifies health** by hitting `http://localhost:{port}/health` on each service (10 retries, 2-second delay).
8. **Decommissions** the same services from `agx-orin` (stop + disable, `failed_when: false` for idempotency).

### Data Flow Summary

```
User Request
    │
    ▼
raphael-router (orin-nano:8085)  ← intent classification
    │
    ├─► Simple query → direct answer
    │
    ├─► Voice input → raphael-stt (orin-nano:8001) → text
    │
    ├─► Knowledge lookup → raphael-rag (orin-nano:8002) → Qdrant (6333)
    │
    └─► Voice output → raphael-tts (orin-nano:8880) → audio
```

### Hardware-Agnostic Design

Per the Flux-Resilient Hardware & Playbook Rule, playbooks never hardcode mutable hardware state (RAM, block device paths, interface names). Live specs live in `~/homelab-iac/hardware/<node>.yaml`, generated by `hardware_inventory` and `discover_nodes`. The `appliance.yaml` inventory file confirms the Pi 4's 4 cores at 1.5 GHz, `eth0` at 1000 Mb/s, and `bcmgenet`/`brcmfmac` drivers — but playbooks reference these only through variables, never literals.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 21:22 UTC.*
