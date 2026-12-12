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

The downstream stage on `z170n` runs **RVC v2** (Retrieval-based Voice Conversion) using a custom model (`great_sage_en.pth` + `great_sage_en.index`) trained for 400 epochs on 68 verified English dub clips. It uses IVF298 indexing at 40 kHz output and runs on CUDA GPU (`cuda:0`, `is_half=True`) co-resident with `llama-server.service` at ~10,485 / 11,264 MiB VRAM.

---

## How It Is Deployed & Wired Together

### Deployment

The Ansible playbook `homelab-iac/playbooks/deploy-orin-kokoro.yml` handles:

- Installing Python dependencies and model weights
- Configuring the FastAPI server with the `/v1/audio/speech` endpoint
- Setting up the systemd unit `raphael-tts.service`
- Applying DSP normalization logic (peak guard at 0.96 threshold)

### Voice Pipeline Data Flow

1. **Opener playback** — Pre-recorded openers served from `/static/openers/` with Whisper `word_end` trimming, followed by a 380 ms cadence pause.
2. **Hop 1 — Base Prosody Synthesis** (`orin-nano:8880`) — Kokoro-82M synthesizes the spoken body (capped to first 2 declarative sentences, up to 260 characters) in parallel while the opener plays.
3. **Hop 2 — Neural Voice Conversion** (`z170n:8890`) — RVC v2 reshapes the timbre to the target voice profile.

### Ports & Endpoints

- **`orin-nano:8880`** — `raphael-tts.service` (Kokoro-82M TTS)
- **`z170n:8890`** — `raphael-rvc.service` (RVC v2 voice conversion)

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **TTS** | Text-to-Speech | Core function of this node — converts text to audible speech |
| **STT** | Speech-to-Text | The inverse pipeline stage (Whisper) that feeds text into the agent |
| **DSP** | Digital Signal Processing | The normalization/clipping guard stage ensuring clean audio output |
| **RVC** | Retrieval-based Voice Conversion | Hop 2 model that reshapes TTS output into a target voice timbre |
| **IVF** | Inverted File Index | Indexing structure used by RVC for efficient voice feature retrieval |
| **WAV** | Waveform Audio File Format | The audio container format produced by Kokoro (24 kHz mono) |
| **VRAM** | Video RAM | GPU memory — RVC and llama-server share ~10.5 GiB on the Z170 |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's GPU computing platform used for inference acceleration |
| **IaC** | Infrastructure as Code | The Ansible playbook approach used to deploy and manage this node |
| **API** | Application Programming Interface | The HTTP interface (`/v1/audio/speech`) exposed by FastAPI |
| **MoE** | Mixture of Experts | Not used here, but relevant to the broader lab's LLM architecture |
| **F0** | Fundamental Frequency (pitch) | The `F0_UP_KEY` parameter controls pitch shifting in RVC |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 01:34 PM EST.*
