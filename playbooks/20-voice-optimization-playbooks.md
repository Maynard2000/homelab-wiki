# Voice Optimization Playbooks

## Overview

The Voice Optimization Playbooks are Ansible-driven automation tools that deploy and manage a local speech pipeline across the homelab. The system delivers a full text-to-speech (TTS) workflow: base prosody synthesis on the Jetson Orin Nano, neural voice conversion on the Z170N, and orchestration through a FastAPI service layer. A supporting playbook handles training workflows and audio post-processing via `ffmpeg`.

---

## Installed & Configured Components

| Node (`IP`) | Service / Playbook | Role |
|---|---|---|
| `orin-nano` | `raphael-tts.service` | Kokoro-82M base TTS synthesis |
| `z170n` (`:8890`) | `raphael-rvc.service` | RVC v2 neural voice conversion |
| `orin-nano` | `deploy-orin-multimodal.yml` | Ansible deploy playbook |

> **Pruned from prior wiki:** Nginx, Prometheus, Grafana, Kubernetes, RabbitMQ, Redis, PostgreSQL, Fluentd, Elasticsearch, and Kibana do **not** appear in any canonical playbook or RAG snippet for this subsystem. They have been removed as stale references.

---

## What Each Component Does (Plain English)

### Kokoro-82M — Base Prosody Synthesis (`orin-nano:8880`)

A compact neural TTS model (82 million parameters) that converts text input into speech audio. It runs locally on the Orin's GPU, avoiding cloud dependencies.

- **Voice:** `af_aoede`
- **Speed:** `0.94`
- **Output:** 24 kHz mono WAV
- **Latency:** ~1.7 s synthesis time
- **Port:** `8880`
- **Systemd unit:** `raphael-tts.service`

### RVC v2 — Neural Voice Conversion (`z170n:8890`)

A Retrieval-based Voice Conversion model that transforms Kokoro's generic output into a specific target voice. The model was trained on 68 verified Mallorie Rodak English dub clips over 400 epochs.

- **Model files:** `great_sage_en.pth` + `great_sage_en.index`
- **Index type:** `IVF298` (Inverted File index with 298 centroids)
- **Output sample rate:** 40 kHz
- **Runtime:** CUDA GPU (`cuda:0`, `is_half=True`, CUDA graph capture disabled)
- **VRAM co-residency:** Shares GPU with `llama-server.service` (`--ctx-size 8192`) at ~10,485 / 11,264 MiB VRAM (~0.4 GiB headroom)
- **Port:** `8890`
- **Systemd unit:** `raphael-rvc.service`

### FastAPI Service Layer (`deploy-orin-multimodal.yml`)

An Ansible playbook that deploys a FastAPI application on the Orin Nano. The service exposes health-check and synthesis endpoints:

- `GET /health` — returns `{"status": "ok", "voice_loaded": <bool>}`
- `POST /v1/...` — synthesis endpoint (voice path validated at startup)

---

## How It Is Deployed & Wired Together

### Deployment Flow

1. **Ansible playbook** (`deploy-orin-multimodal.yml`) provisions the Orin Nano: installs dependencies, copies model weights, writes the systemd unit, and starts `raphael-tts.service`.
2. **Systemd units** (`raphael-tts.service` on Orin, `raphael-rvc.service` on Z170N) ensure both services survive reboots and restart on failure.
3. **GPU co-scheduling** on Z170N: RVC and `llama-server` share a single GPU. VRAM budget is tightly managed (~0.4 GiB headroom), so CUDA graph capture is disabled to reduce memory fragmentation.

### Data Flow (Two-Hop Pipeline)

```
Text Input
  → Hop 1: orin-nano:8880 (Kokoro-82M) → 24 kHz WAV
  → Hop 2: z170n:8890 (RVC v2) → 40 kHz target-voice WAV
  → Output audio
```

- **Opener audio** is served from `/static/openers/` at `0 ms` latency, followed by a `380 ms` cadence pause.
- **Spoken body** is capped to the first 2 declarative sentences (up to 260 characters) and fetched in parallel while the opener plays.
- Whisper `word_end` trimming aligns timing between STT and TTS stages.

### Ports Summary

| Service | Host | Port |
|---|---|---|
| Kokoro TTS | `orin-nano` | `8880` |
| RVC v2 | `z170n` | `8890` |

### Key Configuration Details

- **F0 pitch key:** `F0_UP_KEY` (redacted in canonical docs) controls pitch shifting during voice conversion.
- **Half-precision inference:** `is_half=True` reduces VRAM usage at minimal quality cost.
- **Voice path validation:** The FastAPI health endpoint checks `os.path.exists(VOICE_PATH)` to confirm model weights are present before accepting requests.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **TTS** | Text-to-Speech | The core capability—converting written text into spoken audio locally. |
| **STT** | Speech-to-Text | The inverse pipeline; Whisper-based transcription feeds timing data back into TTS alignment. |
| **RVC** | Retrieval-based Voice Conversion | Transforms generic TTS output into a specific target voice using a trained index. |
| **IVF** | Inverted File (index) | Data structure used by RVC to efficiently retrieve similar voice embeddings (298 centroids here). |
| **WAV** | Waveform Audio File Format | Uncompressed audio container used for intermediate pipeline output. |
| **VRAM** | Video Random-Access Memory | GPU memory; tightly budgeted on Z170N where RVC and llama-server co-reside. |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's GPU computing platform; both TTS and RVC rely on CUDA for inference. |
| **F0** | Fundamental Frequency (pitch) | `F0_UP_KEY` shifts the pitch of converted voice to match the target speaker. |
| **API** | Application Programming Interface | The FastAPI layer exposes HTTP endpoints for synthesis and health checks. |
| **IaC** | Infrastructure as Code | Ansible playbooks codify the entire deployment—no manual server setup. |
| **MoE** | Mixture of Experts | Not used here, but relevant to the broader homelab LLM stack (llama-server). |
| **KV-cache** | Key-Value Cache | GPU memory used by llama-server's context window (`--ctx-size 8192`); competes with RVC for VRAM. |
| **GPU** | Graphics Processing Unit | Hardware accelerator running neural inference for both TTS and voice conversion. |
| **Hz / kHz** | Hertz / kilohertz | Sample rate of audio output (24 kHz for Kokoro, 40 kHz for RVC final output). |
| **CAD** | CUDA Graph Capture Disabled | Disabling graph capture saves VRAM at the cost of slightly higher per-inference latency. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 06:25 PM EST.*
