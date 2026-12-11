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
| `qdrant` | `6333` | Vector database for RAG retrieval |
| `raphael-rag` | `8002` | RAG API server (retrieval-augmented generation) |

---

## 2. What Each Service Does in Plain English

### Appliance Node

The Raspberry Pi 4 acts as a **network edge appliance**. It runs `dnsmasq` for lightweight DNS/DHCP, `iptables` for firewall rules, and `openssh` for remote access. The minimal Alpine install keeps the footprint tiny—no systemd, no heavy daemons—just OpenRC-managed essentials. It's the "always-on, low-power" node that handles baseline infrastructure tasks without burning GPU cycles.

### Tier-0 Router LLM (`raphael-router`)

This is the **fast triage brain**. When a request arrives, the 3B-parameter Qwen2.5 model classifies intent in under a second—deciding whether the query needs Tier-1 (fast tactician on `maynard-Z170N-Gaming-5`) or Tier-2 (deep strategist on `agx-orin`). It runs entirely on the Orin Nano's GPU with all 99 layers offloaded, serving an OpenAI-compatible API on port `8085`. The 8192-token context window is enough for routing prompts without bloating memory.

### STT Sidecar (`raphael-stt`)

A **speech-to-text transcription service** using `faster-whisper` with the `small.en` model at int8 quantization. It accepts audio uploads via `/v1/audio/transcriptions` (OpenAI-compatible endpoint) and returns text. A built-in homelab vocabulary prompt ensures domain-specific terms like "SeaweedFS," "Tailscale," and "Proxmox" are transcribed correctly rather than mangled into generic words.

### TTS Sidecar (`raphael-tts`)

A **text-to-speech synthesis service** powered by Kokoro-82M (ONNX format). It includes custom DSP parameters (`raphael_dsp.json`) with pitch lift, pre-emphasis, and multi-tap gain staging to produce a distinctive "Great Sage" voice profile. The model and voice bundle are pre-staged from `ai-master` and deployed to `/opt/raphael-multimodal/tts/kokoro`.

### Qdrant + RAG API (`raphael-rag`)

**Qdrant** is the vector database that stores embeddings for retrieval-augmented generation. The **RAG API** on port `8002` wraps Qdrant with a higher-level interface—ingesting documents, computing embeddings, and serving semantic search results to the control plane. Storage lives at `/opt/raphael-rag/qdrant_storage` on the Orin Nano's NVMe.

---

## 3. How It's Deployed & Wired Together

### Deployment Playbooks

| Playbook | Target | Purpose |
|----------|--------|---------|
| `appliance.yml` | `appliance` | Baseline Alpine setup |
| `deploy_tier0_router.yml` | `agx-orin` → `orin-nano` | Build + deploy router |
| `migrate-tier0-to-orin-nano.yml` | `orin-nano` | Sidecar migration |

### Router Deployment Flow

1. **Archive binaries on AGX Orin:** The playbook first SSHes to `agx-orin`, archives `/opt/llama.cpp/build/bin` into `/tmp/llama-bin-orin.tar.gz`, and fetches it to the control plane (`ai-master`).
2. **Unarchive on Orin Nano:** The tarball is pushed to `orin-nano` and extracted to `/opt/llama.cpp/build/`.
3. **Download model:** The Qwen2.5-3B-Instruct Q4_K_M GGUF file is pulled from Hugging Face to `/opt/models/`.
4. **Install systemd unit:** A `raphael-router.service` unit is written to `/etc/systemd/system/`, configured with `LD_LIBRARY_PATH` pointing to the CUDA libs and llama binaries. It starts `llama-server` with `--host 0.0.0.0 --port 8085 --ctx-size 8192 --n-gpu-layers 99`.
5. **Enable + start:** The unit is enabled and started; a handler restarts it on config changes.

### Sidecar Migration Flow

The `migrate-tier0-to-orin-nano.yml` playbook:

- Installs system audio deps (`ffmpeg`, `libsndfile1`) and Python tooling.
- Creates the directory tree under `/opt/raphael-multimodal/` and `/opt/raphael-rag/`.
- Builds an isolated Python venv at `/opt/raphael-multimodal/venv` with `faster-whisper`, `kokoro-onnx`, `onnxruntime`, `fastapi`, and `uvicorn`.
- Copies the Kokoro-82M ONNX model and voice bundle from `/tmp/kokoro-stage/` (pre-staged on `ai-master`).
- Writes the STT server script with the homelab vocabulary prompt and the DSP config JSON.

### Data Flow Summary

```
User voice → raphael-stt (8001) → text
text → raphael-router (8085) → intent classification
intent → Tier-1 or Tier-2 LLM → response

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 09:00 AM EST.*
