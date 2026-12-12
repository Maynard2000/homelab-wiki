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
| Qdrant | `6333` | Vector database for RAG retrieval |
| `raphael-rag` | `8002` | RAG API server (retrieval-augmented generation) |

---

## 2. What Each Service Does in Plain English

### Appliance Node

The Raspberry Pi 4 acts as a **minimal edge appliance**. It runs `dnsmasq` for lightweight DNS/DHCP, `iptables` for firewall rules, and `openssh` for remote access. It is intentionally stripped down—no GPU, no LLM—serving as a network utility and automation foothold. The `acpid` service handles ACPI power events (e.g., clean shutdown on button press), and `syslog` provides system logging.

### Tier-0 Router LLM (`raphael-router`)

This is the **fast triage brain**. When a user request arrives, the router (Qwen2.5-3B) classifies intent in under one second—deciding whether the query needs Tier-1 (fast code/ops on the Z170N) or Tier-2 (deep reasoning on the AGX Orin). It runs via `llama-server` with full GPU offload, serving an OpenAI-compatible API on port `8085`. The 8192-token context window is sufficient for classification prompts without bloating KV-cache memory.

### STT Sidecar (`raphael-stt`)

A FastAPI server wrapping **faster-whisper** (`small.en` model, int8 quantization). It accepts audio uploads at `/v1/audio/transcriptions` and returns text. A built-in homelab vocabulary prompt biases transcription toward technical terms like "SeaweedFS," "Tailscale," and "Proxmox."

### TTS Sidecar (`raphael-tts`)

Runs **Kokoro-82M** via ONNX Runtime for low-latency speech synthesis. A custom DSP parameter file (`raphael_dsp.json`) applies pitch lift, pre-emphasis, and multi-tap reverb to produce the "Great Sage" voice profile.

### Qdrant + RAG API

Qdrant stores vector embeddings for retrieval-augmented generation. The `raphael-rag` service on port `8002` provides the search/generation API that the control plane queries for context-aware responses.

---

## 3. How It Is Deployed & Wired Together

### Playbook Structure

| Playbook | Target Host | Purpose |
|----------|-------------|---------|
| `appliance.yml` | `appliance` | Baseline Alpine config |
| `deploy_tier0_router.yml` | `agx-orin` → `orin-nano` | Router LLM deploy |
| `migrate-tier0-to-orin-nano.yml` | `orin-nano` | Sidecar migration |

### Deployment Flow

1. **Appliance (`appliance.yml`):** Uses `community.general.apk` to install packages, configures passwordless sudo for `maynard` and `wheel`, enables OpenRC services. Idempotent—safe to re-run.

2. **Router (`deploy_tier0_router.yml`):** Two-play design:
   - **Play 1** (on `agx-orin`): Archives precompiled ARM64 SM87 `llama-server` binaries from `/opt/llama.cpp/build/bin`, fetches them to the control plane.
   - **Play 2** (on `orin-nano`): Unarchives binaries, downloads the Qwen2.5-3B GGUF model from Hugging Face, writes the `raphael-router.service` systemd unit, enables and starts it. The unit sets `LD_LIBRARY_PATH` to include CUDA libs and restarts on failure (`RestartSec=5`).

3. **Sidecar Migration (`migrate-tier0-to-orin-nano.yml`):**
   - Installs system audio deps (`ffmpeg`, `libsndfile1`) and Python packages (`faster-whisper`, `kokoro-onnx`, `FastAPI`, `uvicorn`).
   - Creates directory structure under `/opt/raphael-multimodal` and `/opt/raphael-rag`.
   - Builds an isolated Python venv, installs dependencies.
   - Copies pre-staged Kokoro ONNX model and voice bundle from `ai-master`.
   - Writes DSP parameters and STT server code with homelab vocabulary bias.

### Data Flow

```
User Request → raphael-router (:8085) → intent classification
  ├─ Tier-1 (Z170N): fast code/ops inference
  └─ Tier-2 (AGX Orin): deep reasoning
Audio Input → raphael-stt (:8001) → text → router
Text Output → raphael-tts (:8880) → audio response
Context Lookup → raphael-rag (:8002) → Qdrant (:6333)
```

### Key Ports on Orin Nano

- `8085` — Router LLM (OpenAI-compatible API)
- `8001` — STT transcription endpoint
- `8880` — TTS synthesis endpoint
- `6333` — Qdrant vector DB
- `8002` — RAG API

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 12:13 AM EST.*
