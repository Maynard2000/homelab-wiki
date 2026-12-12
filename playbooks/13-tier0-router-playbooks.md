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

The Raspberry Pi 4 serves as a **baseline network and system utility node**. It runs `dnsmasq` for lightweight DNS/DHCP, `iptables` for firewall rules, and standard tooling (`git`, `curl`, `openssl`) for edge automation tasks. It is intentionally minimal—no GPU, no LLM—just a reliable always-on Linux box for network chores.

### Tier-0 Router (`raphael-router`)

This is the **front-door intent classifier**. When a user or system sends a request, the Tier-0 router (Qwen2.5-3B) quickly determines what kind of task it is—code, ops, creative, voice—and routes it to the appropriate Tier-1 or Tier-2 backend. Because it uses a small 3B-parameter model fully offloaded to the Orin Nano's GPU, it responds in sub-second time, avoiding the latency of waking a larger model.

### STT Sidecar (`raphael-stt`)

A FastAPI server running **faster-whisper** (`small.en` model, int8 quantization) that transcribes spoken audio into text. It includes a homelab vocabulary prompt so that proper nouns like "SeaweedFS," "Proxmox," and "Tailscale" are recognized correctly. Exposes an OpenAI-compatible `/v1/audio/transcriptions` endpoint.

### TTS Sidecar (`raphael-tts`)

A FastAPI server running **Kokoro-82M** (ONNX format) that converts text back into speech. It applies custom DSP parameters (pitch lift, pre-emphasis, multi-tap reverb) tuned to give the "Great Sage" voice character. Voices bundle is pre-staged from `ai-master`.

### Qdrant + RAG API (`raphael-rag`)

**Qdrant** is the vector database storing embeddings of wiki pages, code chunks, and lessons. The **RAG API** (port `8002`) sits in front of Qdrant, providing semantic search so that any LLM tier can retrieve relevant context before generating a response.

---

## 3. How It Is Deployed & Wired Together

### Playbooks & Deployment Flow

| Playbook | Target | Purpose |
|----------|--------|---------|
| `appliance.yml` | `appliance` | Package install, sudo config, OpenRC services |
| `deploy_tier0_router.yml` | `agx-orin` → `orin-nano` | Cross-compile binaries, deploy router |
| `migrate-tier0-to-orin-nano.yml` | `orin-nano` | Sidecars (STT, TTS, RAG) |

### Router Deployment Details

1. **Binary staging:** `deploy_tier0_router.yml` first archives `/opt/llama.cpp/build/bin` from `agx-orin` (which has the ARM64 SM87 build), fetches it to the control plane, then pushes it to `orin-nano`.
2. **Model download:** The playbook pulls `Qwen2.5-3B-Instruct-Q4_K_M.gguf` from Hugging Face into `/opt/models/`.
3. **Systemd unit:** A `raphael-router.service` file is written to `/etc/systemd/system/`, configured with `Restart=always`, `RestartSec=5`, and `LD_LIBRARY_PATH` pointing to CUDA libs.
4. **Launch command:** `llama-server -m <model> --host 0.0.0.0 --port 8085 --ctx-size 8192 --n-gpu-layers 99`

### Sidecar Migration Details

The `migrate-tier0-to-orin-nano.yml` playbook:

- Installs system audio deps (`ffmpeg`, `libsndfile1`) and Python packages (`faster-whisper`, `kokoro-onnx`, `onnxruntime`, `fastapi`, `uvicorn`).
- Creates a dedicated Python venv at `/opt/raphael-multimodal/venv`.
- Copies the Kokoro-82M ONNX model and voice bundle from `ai-master` staging.
- Writes a custom DSP JSON (`raphael_dsp.json`) with mathematically fitted reverb and pitch parameters.
- Deploys the STT server script with homelab vocabulary baked in.

### Data Flow Summary

```
User Request → raphael-router (:8085) → intent classification
  ├─ Voice input → raphael-stt (:8001) → text → router
  ├─ Text output → raphael-tts (:8880) → audio
  └─ Context needed → raphael-rag (:8002) → Qdrant (:6333) → embeddings
```

All Orin Nano services run under the `maynard` user, use systemd for lifecycle management, and are accessible on the local network at their respective ports.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **GGUF** | GPT-Generated Unified Format | The quantized model file format used by

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 03:19 PM EST.*
