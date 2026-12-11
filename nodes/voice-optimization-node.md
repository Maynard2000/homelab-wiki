# Voice Optimization Node

## Overview

The Voice Optimization Node is a text-to-speech (TTS) service deployed on the homelab's Jetson Orin Nano. It runs the **Kokoro-82M** model — a compact neural speech engine with 82 million parameters — behind a lightweight FastAPI server that exposes an OpenAI-compatible audio synthesis endpoint. The node acts as **Hop 1** in a multi-stage voice pipeline: upstream services (such as the lab-runner agent) send text requests and receive 24 kHz mono WAV audio, which is then forwarded to a downstream neural voice conversion stage on the Z170 node for final timbre shaping.

---

## What Is Installed & Configured

| Component | Role |
|-----------|------|
| **Kokoro-82M** | Neural TTS model (82M parameters) |
| **FastAPI server** | HTTP wrapper exposing `/v1/audio/speech` and `/health` |
| **DSP pipeline** | Stereo normalization & clipping guard |
| **Ansible playbook** | `deploy-orin-kokoro.yml` for provisioning |

The service is deployed via the Ansible playbook `homelab-iac/playbooks/deploy-orin-kokoro.yml`, which targets the Orin node and installs all dependencies, model weights, and the Python server. The systemd unit is named **`raphael-tts.service`**.

---

## Node & Network Summary

| Node (`IP`) | Service | Port |
|-------------|---------|------|
| `orin-nano` | `raphael-tts.service` | `8880` |
| `z170n` | `raphael-rvc.service` | `8890` |

> **Note:** Exact IPv4 addresses are maintained in the homelab inventory files. The Orin Nano hosts TTS synthesis; the Z170 node hosts downstream voice conversion.

---

## What Each Component Does (Plain English)

### Kokoro-82M Engine

A small but capable neural TTS model. It converts input text into natural-sounding speech audio. The default voice profile is `af_aoede` with a speaking speed of `0.94`. Output is 24 kHz mono WAV with approximately 1.7 seconds of synthesis latency per request.

### DSP Pipeline

A post-processing stage that normalizes stereo channels and applies a clipping guard. If the peak amplitude exceeds 0.96, the signal is scaled down to prevent distortion in downstream stages.

### Hop 2 — Neural Voice Conversion (Z170)

The downstream stage runs on `z170n:8890` via `raphael-rvc.service`. It uses a custom RVC v2 model (`great_sage_en.pth` + `great_sage_en.index`) trained on 68 verified English dub clips over 400 epochs with an IVF298 index at 40 kHz. The model runs on CUDA GPU (`cuda:0`, `is_half=True`) co-resident with `llama-server.service` (`--ctx-size 8192`) at approximately 10,485 / 11,264 MiB VRAM usage.

---

## How It Is Deployed & Wired Together

### Deployment

The Ansible playbook `deploy-orin-kokoro.yml` handles:

- Installing Python dependencies and model weights on the Orin Nano
- Configuring the FastAPI server with the Kokoro-82M engine
- Setting up the systemd unit `raphael-tts.service`
- Applying the DSP normalization and clipping guard

### Data Flow Through the Voice Pipeline

1. **Opener playback** — Pre-recorded audio files served from `/static/openers/` with 0 ms latency, followed by a 380 ms cadence pause. Whisper `word_end` trimming aligns timing.
2. **Hop 1 — Base Prosody Synthesis** (`orin-nano:8880`) — The lab-runner sends text (capped to the first 2 declarative sentences, up to 260 characters) to the Kokoro endpoint. Synthesis completes in ~1.7 s, returning 24 kHz mono WAV.
3. **Hop 2 — Neural Voice Conversion** (`z170n:8890`) — The WAV audio is forwarded to the RVC service for timbre shaping into the target voice profile.

The spoken body is fetched in parallel while the opener plays, minimizing perceived latency for the end user.

### Ports & Endpoints

- **`orin-nano:8880`** — `raphael-tts.service`
  - `POST /v1/audio/speech` — OpenAI-compatible TTS endpoint
  - `GET /health` — Health check
- **`z170n:8890`** — `raphael-rvc.service`
  - Neural voice conversion endpoint (RVC v2)

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **TTS** | Text-to-Speech | The core function of this node — converting written text into spoken audio |
| **STT** | Speech-to-Text | The inverse pipeline stage; Whisper handles STT elsewhere in the lab |
| **DSP** | Digital Signal Processing | The normalization/clipping guard that cleans audio before forwarding |
| **RVC** | Retrieval-based Voice Conversion | The Hop 2 model that reshapes Kokoro's output into the target voice |
| **WAV** | Waveform Audio File Format | The audio container format produced by Kokoro (24 kHz mono) |
| **VRAM** | Video Random-Access Memory | GPU memory; RVC and llama-server share ~10.5 GiB of 11 GiB on Z170 |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's GPU computing platform used for RVC inference |
| **IVF** | Inverted File (index) | The search index structure in the RVC model for efficient voice matching |
| **F0** | Fundamental Frequency (pitch) | `F0_UP_KEY` shifts pitch during voice conversion |
| **API** | Application Programming Interface | The FastAPI server exposes HTTP endpoints for synthesis requests |
| **IaC** | Infrastructure as Code | The Ansible playbook approach to reproducible deployment |
| **MoE** | Mixture of Experts | Not used here, but relevant to other lab models; Kokoro is a dense model |
| **KV-cache** | Key-Value Cache | GPU memory optimization used by llama-server co-resident on Z170 |

**Why this matters:** Understanding the two-hop architecture (TTS → RVC) explains why audio quality is high despite running on modest hardware — Kokoro handles prosody cheaply on the Orin, while the heavier timbre conversion runs on the more powerful Z170 GPU.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 06:35 PM EST.*
