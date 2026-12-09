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

The Pi 4 acts as a **minimal edge appliance**. It runs `dnsmasq` for lightweight DNS/DHCP, `iptables` for basic firewall rules, and SSH for remote management. It is intentionally stripped down—no GPU, no LLM workloads—serving as a reliable always-on network utility box.

### Tier-0 Router LLM (`raphael-router`)

This is the **first brain** in the request pipeline. When a user query arrives, it hits `llama-server` on port `8085`. The 3B-parameter Qwen2.5 model classifies intent in sub-second time, deciding whether the request should be handled locally, escalated to a larger model, or routed to a specialized tool. Its small size and full GPU offload make it fast enough for real-time triage.

### STT Sidecar (`raphael-stt`)

A FastAPI server wrapping **faster-whisper** (`small.en` model, int8 quantization). It accepts audio uploads at `/v1/audio/transcriptions` and returns text. A built-in homelab vocabulary prompt ensures correct transcription of domain-specific terms like "SeaweedFS," "Proxmox," and "Tailscale."

### TTS Sidecar (`raphael-tts`)

Runs **Kokoro-82M** via ONNX Runtime for low-latency speech synthesis. A custom DSP profile (`raphael_dsp.json`) applies pitch lift, pre-emphasis, and multi-tap reverb to produce a natural-sounding voice output.

### RAG Stack (`qdrant` + `rag-api`)

**Qdrant** stores document embeddings for retrieval-augmented generation. The **RAG API** on port `8002` provides the retrieval endpoint that the orchestrator queries before composing responses, grounding answers in local documentation.

---

## 3. How It Is Deployed & Wired Together

### Deployment Playbooks

| Playbook | Target | Purpose |
|----------|--------|---------|
| `appliance.yml` | `appliance` | Baseline Alpine config |
| `deploy_tier0_router.yml` | `orin-nano` | Router LLM setup |
| `migrate-tier0-to-orin-nano.yml` | `orin-nano` | Sidecar migration |

### Router Deployment Flow

1. **Binary staging:** `deploy_tier0_router.yml` first archives precompiled ARM64 SM87 `llama-server` binaries from `agx-orin` (`/opt/llama.cpp/build/bin`) and fetches them to the control plane.
2. **Unarchive & model download:** On `orin-nano`, binaries are extracted to `/opt/llama.cpp/build/`. The Qwen2.5-3B-Instruct Q4_K_M GGUF model is downloaded from Hugging Face to `/opt/models/`.
3. **Systemd unit:** A `raphael-router.service` unit is written to `/etc/systemd/system/`, configured with:
   - `User=maynard`
   - `LD_LIBRARY_PATH` pointing to CUDA libs
   - `ExecStart` launching `llama-server` with `--host 0.0.0.0 --port 8085 --ctx-size 8192 --n-gpu-layers 99`
   - `Restart=always` with 5-second backoff
4. **Enable & start:** The unit is daemon-reloaded, enabled, and started.

### Sidecar Migration Flow

The `migrate-tier0-to-orin-nano.yml` playbook:

1. Installs system dependencies (`ffmpeg`, `libsndfile1`, `python3-venv`).
2. Creates directory structure under `/opt/raphael-multimodal/` and `/opt/raphael-rag/`.
3. Builds an isolated Python venv at `/opt/raphael-multimodal/venv` with `faster-whisper`, `kokoro-onnx`, `onnxruntime`, `fastapi`, and `uvicorn`.
4. Copies pre-staged Kokoro-82M ONNX model and voice bundle from `ai-master`.
5. Writes the DSP parameter file and STT server script with homelab vocabulary.

### Data Flow Summary

```
User Query → raphael-router (:8085) → Intent Classification
                                          ↓
                    ┌─────────────────────┼─────────────────────┐
                    ↓                     ↓                     ↓
              Local Response      Escalate to Large Model   Tool Call
                    ↑                     ↑                     ↑
                    └─────────────────────┴─────────────────────┘
                                          ↑
                              rag-api (:8002) ← qdrant (:6333)
```

Audio inputs flow through `raphael-stt` (`:8001`) → text → router. Text outputs can flow to `raphael-tts` (`:8880`) for voice responses.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 05:35 AM EST.*
