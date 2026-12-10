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
| `qdrant` | `6333` | Vector store for RAG retrieval |
| `rag-api` | `8002` | RAG orchestration API |

---

## 2. What Each Service Does (Plain English)

### Appliance Node

The Pi 4 acts as a **network utility box**. It runs `dnsmasq` for lightweight DNS/DHCP, `iptables` for firewall rules, and `openssh` for remote access. It is intentionally minimal — no GPU, no LLM workloads — just reliable edge networking and system housekeeping.

### Tier-0 Router LLM (`raphael-router`)

This is the **front-door classifier**. Every incoming user request hits the Orin Nano's `llama-server` on port `8085` first. The 3B-parameter Qwen2.5 model runs fully GPU-offloaded and classifies intent in sub-second time. Based on the classification, requests are either answered directly or escalated to heavier models on the AGX Orin or cloud. The 8192-token context window is sized for short classification prompts, not long conversations.

### STT Sidecar (`raphael-stt`, port 8001)

A FastAPI server wrapping **faster-whisper** (`small.en` model, int8 quantization). It accepts audio uploads at `/v1/audio/transcriptions` and returns text. A built-in homelab vocabulary prompt biases recognition toward terms like "Raphael," "SeaweedFS," "Qdrant," and "Proxmox."

### TTS Sidecar (`raphael-tts`, port 8880)

Runs **Kokoro-82M** via ONNX Runtime for low-latency speech synthesis. A custom DSP profile (`raphael_dsp.json`) applies pitch lift, pre-emphasis, and multi-tap gain staging to produce a distinctive voice character. The model and voice bundle are pre-staged from `ai-master`.

### RAG Stack (`qdrant` + `rag-api`, ports 6333/8002)

**Qdrant** stores document embeddings for retrieval-augmented generation. The **RAG API** on port 8002 orchestrates retrieval queries and context assembly, feeding relevant chunks to downstream LLM calls. Storage lives on the Orin Nano's NVMe at `/opt/raphael-rag/qdrant_storage`.

---

## 3. How It Is Deployed & Wired Together

### Playbook Structure

| Playbook | Target Host | Purpose |
|----------|-------------|---------|
| `appliance.yml` | `appliance` | Baseline Alpine config |
| `deploy_tier0_router.yml` | `agx-orin` → `orin-nano` | Router LLM deploy |
| `migrate-tier0-to-orin-nano.yml` | `orin-nano` | Sidecar migration |

### Deployment Flow — Router LLM

1. **Package binaries:** `deploy_tier0_router.yml` first archives `/opt/llama.cpp/build/bin` from the AGX Orin (which has the ARM64 SM87-compiled build) and fetches the tarball to the control plane.
2. **Deploy to Orin Nano:** The playbook unarchives the binaries into `/opt/llama.cpp/build/`, downloads the Qwen2.5-3B GGUF model from Hugging Face into `/opt/models/`, and writes the `raphael-router.service` systemd unit.
3. **Systemd unit details:**
   - `User=maynard`, `WorkingDirectory=/opt/llama.cpp/build/bin`
   - `LD_LIBRARY_PATH` includes CUDA libs at `/usr/local/cuda/lib64`
   - `ExecStart` launches `llama-server` with `--host 0.0.0.0 --port 8085 --ctx-size 8192 --n-gpu-layers 99`
   - `Restart=always` with 5-second backoff
4. **Enable & start:** The playbook reloads the systemd daemon and enables the service.

### Deployment Flow — Sidecars

1. **System deps:** Installs `python3-venv`, `ffmpeg`, `libsndfile1`, `curl` via apt.
2. **Directory structure:** Creates `/opt/raphael-multimodal/` (STT, TTS) and `/opt/raphael-rag/` (Qdrant storage, cache) on NVMe.
3. **Python venv:** A single shared venv at `/opt/raphael-multimodal/venv` hosts `faster-whisper`, `kokoro-onnx`, `onnxruntime`, `fastapi`, `uvicorn`, and audio libraries.
4. **Model staging:** Kokoro-82M ONNX model and voice bundle are copied from `/tmp/kokoro-stage/` (pre-staged from `ai-master`).
5. **Server scripts:** STT server (`server.py`) is written inline by the playbook with the homelab vocabulary prompt baked in.

### Data Flow Summary

```
User Request → raphael-router (:8085) → intent classification
  ├─ Simple → direct response
  ├─ Voice input → raphael-stt (:8001) → text → router
  ├─ Voice output → raphael-tts (:8880) ← text
  └─ Knowledge query → rag-api (:8002) →

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 09:48 PM EST.*
