# Tier-0 Router & Appliance Playbooks

## Overview

The Tier-0 layer is the fast-triage and edge-compute stratum of the homelab. It comprises two distinct deployments: a **lightweight Alpine appliance node** (Raspberry Pi 4) handling baseline network and system duties, and a **Tier-0 router LLM** running on the Orin Nano that provides sub-second intent classification before requests escalate to heavier models. A companion migration playbook (`migrate-tier0-to-orin-nano.yml`) consolidates sensory, voice, and RAG sidecars onto the Orin Nano's NVMe storage, decommissioning them from the AGX Orin.

---

## 1. What Is Installed & Configured

### Node Inventory

| Node | Role |
|------|------|
| `appliance` (`192.168.1.167`) | Alpine edge appliance (Pi 4) |
| `orin-nano` | Tier-0 router LLM + sidecars |

### Appliance Node (Raspberry Pi 4)

- **Hardware:** Raspberry Pi 4 Model B Rev 1.5, 4 cores @ 1.5 GHz
- **OS:** Alpine Linux (`apk`, OpenRC init)
- **User:** `maynard` (passwordless sudo)
- **NIC:** `eth0` up at 1000 Mb/s (`bcmgenet` driver)

**Installed packages:** `bash`, `curl`, `dnsmasq`, `dosfstools`, `e2fsprogs`, `git`, `iptables`, `openssh`, `openssh-client`, `openssl`, `py3-pip`, `py3-virtualenv`, `python3`, `sudo`.

**Enabled OpenRC services:** `sshd`, `acpid`, `syslog`.

### Tier-0 Router (Orin Nano)

- **Model:** Qwen2.5-3B-Instruct Q4_K_M (GGUF)
- **Inference engine:** `llama-server` (precompiled ARM64 SM87 binaries)
- **Port:** `8085`
- **Context window:** 8192 tokens
- **GPU offload:** All layers (`--n-gpu-layers 99`)
- **Systemd unit:** `raphael-router.service`

### Tier-0 Sidecars (Orin Nano — migrated from AGX Orin)

| Service | Port | Function |
|---------|------|----------|
| `raphael-stt` | `8001` | Speech-to-text (faster-whisper `small.en`, int8) |
| `raphael-tts` | `8880` | Text-to-speech (Kokoro-82M ONNX) |
| `qdrant` | `6333` | Vector database for RAG |
| `rag-api` | `8002` | RAG retrieval API |

---

## 2. What Each Service Does (Plain English)

### Appliance Node

The Pi 4 acts as a **network edge utility**. It runs `dnsmasq` for lightweight DNS/DHCP, `iptables` for packet filtering, and standard system services (`sshd`, `acpid`, `syslog`). It is not an LLM host — it handles baseline infrastructure tasks at the network perimeter.

### Tier-0 Router LLM (`raphael-router`)

This is the **fast triage brain**. A quantized 3B-parameter Qwen2.5 model runs on the Orin Nano's GPU via `llama-server`, classifying incoming user intents in sub-second time. It decides whether a request should be handled locally, escalated to a heavier model, or routed to a specialized tool. The 8192-token context window is sufficient for classification prompts without bloating VRAM.

### STT Sidecar (`raphael-stt`, port 8001)

A FastAPI server wrapping **faster-whisper** (`small.en` model, int8 quantization). It accepts audio uploads at `/v1/audio/transcriptions` and returns text. A built-in homelab vocabulary prompt ensures domain terms (Raphael, SeaweedFS, Proxmox, etc.) are transcribed correctly.

### TTS Sidecar (`raphael-tts`, port 8880)

Runs **Kokoro-82M** via ONNX Runtime for low-latency speech synthesis. A custom DSP parameter file (`raphael_dsp.json`) applies pitch lift, pre-emphasis, and multi-tap gain shaping to produce a distinctive voice profile.

### RAG Stack (`qdrant` + `rag-api`)

**Qdrant** (port 6333) stores document embeddings for retrieval-augmented generation. The **RAG API** (port 8002) exposes search and retrieval endpoints so the orchestrator can pull relevant context before composing responses.

---

## 3. How It Is Deployed & Wired Together

### Playbook Architecture

| Playbook | Target Host | Purpose |
|----------|-------------|---------|
| `appliance.yml` | `appliance` | Baseline Alpine config |
| `deploy_tier0_router.yml` | `agx-orin` → `orin-nano` | Router LLM deploy |
| `migrate-tier0-to-orin-nano.yml` | `orin-nano` | Sidecar migration |

### Deployment Flow — Router LLM

1. **Binary staging:** `deploy_tier0_router.yml` first archives `/opt/llama.cpp/build/bin` from the AGX Orin (which has precompiled ARM64 SM87 binaries), fetches the tarball to the control plane, then unarchives it on the Orin Nano.
2. **Model download:** The playbook pulls `Qwen2.5-3B-Instruct-Q4_K_M.gguf` from Hugging Face into `/opt/models/`.
3. **Systemd unit:** A `raphael-router.service` unit is written to `/etc/systemd/system/`, configured with:
   - `User=maynard`
   - `WorkingDirectory=/opt/llama.cpp/build/bin`
   - `LD_LIBRARY_PATH` pointing to CUDA libs
   - `ExecStart` with `--host 0.0.0.0 --port 8085 --ctx-size 8192 --n-gpu-layers 99`
   - `Restart=always` with 5-second backoff
4. **Enable & start:** The unit is daemon-reloaded, enabled, and started.

### Deployment Flow — Sidecars

1. **System deps:** `python3-venv`, `ffmpeg`, `libsndfile1` installed via apt.
2. **Directory structure:** `/opt/raphael-multimodal/` (STT, TTS) and `/opt/raphael-rag/` (Qdrant storage, cache) created on NVMe.
3. **Python venv:** Isolated virtualenv at `/opt/raphael-multimodal/venv` with `faster-whisper`, `kokoro-onnx`, `onnxruntime`, `fastapi`, `uvicorn`.
4. **Model staging:** Kokoro-82M ONNX model and voice bundle copied from `/tmp/kokoro-stage/` (pre-staged from ai-master).
5. **Server scripts:** STT server written to `/opt/raphael-multimodal/stt/server.py` with health endpoint at `/health`.

### Network Data Flow

```
User Request → raphael-router (:8085) → intent classification
  ├─ Simple query → direct response
  ├─ Voice input → raphael-stt (:8001) → text → router
  ├─ Knowledge lookup → rag-api (:8002) → qdrant (:6333)
  └─ Escalation → heavier model (Tier-1)
```

All Orin Nano services bind to `0.0.0.0` on their respective ports, making them reachable from other homelab nodes over the LAN. The appliance node operates independently at the network edge and does not participate in LLM inference routing.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 08:42 AM EST.*
