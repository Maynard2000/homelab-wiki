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

A lightweight digital signal processing stage that normalizes stereo channels and applies a clipping guard. If the peak amplitude exceeds 0.96, the pipeline scales the signal down to prevent distortion in downstream stages.

### Hop 2 — Neural Voice Conversion (Z170)

The downstream stage on `z170n` runs **RVC v2** (Retrieval-based Voice Conversion) using a custom model (`great_sage_en.pth` + `great_sage_en.index`) trained for 400 epochs on 68 verified English dub clips. It operates at 40 kHz with an IVF298 index structure, running on CUDA GPU (`cuda:0`, `is_half=True`) co-resident with `llama-server.service` at approximately 10,485 / 11,264 MiB VRAM usage.

---

## How It Is Deployed & Wired Together

### Deployment

The Ansible playbook `deploy-orin-kokoro.yml` handles:

- Installing Python dependencies and model weights on the Orin Nano
- Configuring the FastAPI server with the Kokoro-82M engine
- Setting up the DSP normalization pipeline
- Registering `raphael-tts.service` as a systemd unit

### Data Flow

1. **Upstream request** — The lab-runner agent sends a text payload to `orin-nano:8880/v1/audio/speech`
2. **Hop 1 synthesis** — Kokoro-82M generates 24 kHz mono WAV (~1.7s latency)
3. **Forward to Hop 2** — Audio is sent to `z170n:8890` for RVC voice conversion
4. **Final output** — Timbre-shaped speech is returned to the caller

### Voice Pipeline Context

The full spoken response pipeline includes:

- **Opener audio** served from `/static/openers/` with 0ms latency, followed by a 380ms cadence pause
- **Spoken body** capped to the first 2 declarative sentences (up to 260 characters), fetched in parallel while the opener plays
- **Whisper `word_end` trimming** for precise timing alignment

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **TTS** | Text-to-Speech | Core function of this node — converts text to audible speech |
| **STT** | Speech-to-Text | The inverse pipeline; used upstream for voice input recognition |
| **DSP** | Digital Signal Processing | The normalization/clipping guard stage ensuring clean audio output |
| **RVC** | Retrieval-based Voice Conversion | Hop 2 model that reshapes Kokoro's output into the target voice timbre |
| **WAV** | Waveform Audio File Format | The audio container format produced by Kokoro (24 kHz mono) |
| **IVF** | Inverted File Index | Index structure used by RVC for efficient voice feature retrieval |
| **VRAM** | Video Random-Access Memory | GPU memory — RVC and llama-server co-reside within ~10.5 GiB of 11 GiB |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's GPU computing platform used for RVC inference |
| **API** | Application Programming Interface | The HTTP interface (`/v1/audio/speech`) exposed by FastAPI |
| **IaC** | Infrastructure as Code | The Ansible playbook approach used to deploy and manage this node |
| **F0** | Fundamental Frequency (pitch) | `F0_UP_KEY` parameter controls pitch shifting in RVC conversion |
| **MoE** | Mixture of Experts | Not used here, but relevant to the broader lab's LLM architecture |

**Why this matters:** The voice pipeline is a two-hop chain where each hop has distinct hardware constraints. The Orin Nano handles lightweight TTS synthesis efficiently, while the Z170's dedicated GPU handles the heavier voice conversion. Understanding this split helps when troubleshooting latency, VRAM pressure, or audio quality issues.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 09:48 AM EST.*
