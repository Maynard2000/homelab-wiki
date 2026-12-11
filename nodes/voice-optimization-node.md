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

A lightweight post-processing stage that normalizes stereo channels and applies a clipping guard. If the peak amplitude exceeds 0.96, the signal is scaled down to prevent distortion in downstream stages.

### Hop 2 — Neural Voice Conversion (Z170)

The downstream stage runs on `z170n:8890` via `raphael-rvc.service`. It uses a custom RVC v2 model (`great_sage_en.pth` + `great_sage_en.index`) trained for 400 epochs on 68 verified English dub clips. The model operates at 40 kHz with IVF298 indexing, running on CUDA GPU (`cuda:0`, `is_half=True`) co-resident with `llama-server.service` at ~10,485 / 11,264 MiB VRAM.

---

## How It Is Deployed & Wired Together

### Deployment

The Ansible playbook `deploy-orin-kokoro.yml` handles full provisioning:

- Installs Python dependencies and model weights
- Configures the FastAPI server
- Registers the `raphael-tts.service` systemd unit
- Sets up the DSP normalization pipeline

### Data Flow

1. **Upstream request** — The lab-runner agent sends text to `orin-nano:8880` via the `/v1/audio/speech` endpoint (OpenAI-compatible API format).
2. **Hop 1 synthesis** — Kokoro-82M generates 24 kHz mono WAV audio (~1.7s latency).
3. **Forward to Hop 2** — The WAV is sent to `z170n:8890` where RVC v2 applies neural voice conversion for final timbre shaping.
4. **Output** — The final voice-converted audio is returned to the calling service.

### Voice Pipeline Context

The spoken body is capped to the first 2 declarative sentences (up to 260 characters) and fetched in parallel while a pre-recorded opener plays from `/static/openers/` with a 380ms cadence pause. This keeps perceived latency low for the end user.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **TTS** | Text-to-Speech | Core function of this node — converts written text into spoken audio |
| **STT** | Speech-to-Text | The inverse pipeline stage; paired with TTS in the lab-runner voice system |
| **DSP** | Digital Signal Processing | The normalization/clipping guard that cleans audio before forwarding |
| **RVC** | Retrieval-based Voice Conversion | The Hop 2 model that reshapes Kokoro's output into the target voice timbre |
| **WAV** | Waveform Audio File Format | The audio container format used between pipeline stages |
| **VRAM** | Video RAM | GPU memory; RVC and llama-server share ~10.5 GiB on the Z170 node |
| **IVF** | Inverted File Index | The indexing structure in the RVC model for efficient audio feature matching |
| **F0** | Fundamental Frequency (pitch) | The `F0_UP_KEY` parameter shifts pitch during voice conversion |
| **API** | Application Programming Interface | The FastAPI server exposes HTTP endpoints for synthesis requests |
| **IaC** | Infrastructure as Code | The Ansible playbook approach — all provisioning is declarative and version-controlled |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's GPU computing platform used for RVC inference on the Z170 |
| **Hop 1 / Hop 2** | Pipeline Stage Labels | Hop 1 = base prosody synthesis (Orin); Hop 2 = voice conversion (Z170) |
| **systemd** | System and Service Manager | Linux service manager; `raphael-tts.service` keeps the TTS server running persistently |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 02:49 PM EST.*
