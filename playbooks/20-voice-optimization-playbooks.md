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
- **Index type:** `IVF298` (inverted file index for retrieval-based pitch/timbre matching)
- **Output sample rate:** 40 kHz
- **Runtime:** CUDA GPU (`cuda:0`, `is_half=True`, CUDA graph capture disabled)
- **VRAM co-residency:** Shares GPU with `llama-server.service` (`--ctx-size 8192`) at ~10,485 / 11,264 MiB VRAM (~0.4 GiB headroom)
- **Port:** `8890`
- **Systemd unit:** `raphael-rvc.service`

### FastAPI Service Layer (`deploy-orin-multimodal.yml`)

An Ansible playbook that deploys a FastAPI application on the Orin Nano. The service exposes health and synthesis endpoints:

- `GET /health` — returns `{"status": "ok", "voice_loaded": <bool>}`
- `POST /v1/...` — synthesis endpoint (voice path checked at startup)

The playbook ensures the voice model file exists on disk before the service starts, preventing cold-start failures.

---

## How It Is Deployed & Wired Together

### Data Flow (Two-Hop Pipeline)

1. **Opener playback** — Pre-recorded audio clips served from `/static/openers/` with `0 ms` latency, followed by a `380 ms` cadence pause. Whisper `word_end` trimming aligns timing.
2. **Hop 1 — Base synthesis** — Text is sent to `orin-nano:8880`. Kokoro-82M generates a 24 kHz mono WAV. The spoken body is capped to the first 2 declarative sentences (up to 260 characters) and fetched in parallel while the opener plays.
3. **Hop 2 — Voice conversion** — The WAV is forwarded to `z170n:8890`. RVC v2 applies the custom voice model, outputting 40 kHz audio in the target voice.

### Ports & Services

| Service | Port | Host |
|---|---|---|
| Kokoro TTS | `8880` | `orin-nano` |
| RVC v2 | `8890` | `z170n` |

### Systemd Units

- `raphael-tts.service` — manages the Kokoro process on `orin-nano`
- `raphael-rvc.service` — manages the RVC process on `z170n`
- `llama-server.service` — co-resident on `z170n` GPU (shares VRAM budget)

### Ansible Playbook

`deploy-orin-multimodal.yml` handles:
- Installing dependencies on the Orin Nano
- Deploying the FastAPI health/synthesis app
- Verifying voice model file presence at deploy time
- Configuring the systemd unit for automatic restart

### VRAM Co-Residency Constraint

On `z170n`, the RVC model and `llama-server` share a single GPU. With `--ctx-size 8192`, total VRAM usage sits at ~10,485 MiB out of 11,264 MiB available (~0.4 GiB headroom). This tight budget means:
- CUDA graph capture is disabled for RVC to save memory
- Half-precision (`is_half=True`) is required
- Any additional model loading risks an OOM (out-of-memory) crash

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| TTS | Text-to-Speech | Core capability — converts text into spoken audio locally |
| STT | Speech-to-Text | Complementary pipeline (Whisper) for voice input |
| RVC | Retrieval-based Voice Conversion | Transforms generic TTS output into a specific target voice |
| IVF | Inverted File (index) | Data structure used by RVC to efficiently match pitch/timbre |
| GPU | Graphics Processing Unit | Hardware accelerator running both TTS and RVC models |
| VRAM | Video RAM | Memory on the GPU — tightly budgeted on `z170n` |
| OOM | Out of Memory | Crash condition when VRAM is exhausted |
| WAV | Waveform Audio File Format | Output format for synthesized speech (24 kHz / 40 kHz) |
| API | Application Programming Interface | The FastAPI layer exposing synthesis endpoints |
| IaC | Infrastructure as Code | Ansible playbooks that declaratively deploy the pipeline |
| CUDA | Compute Unified Device Architecture | NVIDIA's GPU computing platform used by RVC |
| MiB | Mebibyte | VRAM measurement unit (1 MiB = 1,048,576 bytes) |
| Hz / kHz | Hertz / Kilohertz | Audio sample rate — higher = better fidelity, more bandwidth |
| F0 | Fundamental Frequency | Pitch parameter adjusted during voice conversion |
| systemd | System and Service Manager | Linux service supervisor ensuring processes stay running |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 01:22 PM EST.*
