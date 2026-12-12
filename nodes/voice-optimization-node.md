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

The downstream stage on `z170n` runs **RVC v2** (Retrieval-based Voice Conversion) using a custom model (`great_sage_en.pth` + `great_sage_en.index`) trained for 400 epochs on 68 verified English dub clips. It operates at 40 kHz with IVF298 indexing, running on CUDA GPU alongside `llama-server.service` at approximately 10,485 MiB of the 11,264 MiB VRAM budget.

---

## How It Is Deployed & Wired Together

### Deployment Flow

1. **Ansible playbook** (`deploy-orin-kokoro.yml`) provisions the Orin Nano: installs Python dependencies, downloads Kokoro-82M model weights, and configures the FastAPI server.
2. **systemd** manages the process lifecycle via `raphael-tts.service`, ensuring the server starts on boot and restarts on failure.
3. The Z170 node's `raphael-rvc.service` is provisioned separately and listens on port `8890`.

### Data Flow (Voice Pipeline)

1. **Opener stage** — Pre-recorded audio clips served from `/static/openers/` play instantly (0 ms latency) followed by a 380 ms cadence pause.
2. **Hop 1 (Orin)** — The spoken body text (capped to the first 2 declarative sentences, up to 260 characters) is sent to `orin-nano:8880`. Kokoro-82M synthesizes 24 kHz mono WAV audio (~1.7 s latency).
3. **Hop 2 (Z170)** — The raw TTS audio is forwarded to `z170n:8890` where RVC v2 applies voice conversion to shape the final timbre. The output runs at 40 kHz with CUDA acceleration (`cuda:0`, `is_half=True`).

### Ports & Endpoints

- **`orin-nano:8880`** — `/v1/audio/speech` (POST, OpenAI-compatible), `/health` (GET)
- **`z170n:8890`** — RVC conversion endpoint

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **TTS** | Text-to-Speech | Core function of this node — converts written text into audible speech |
| **STT** | Speech-to-Text | The inverse pipeline stage; captures voice input and transcribes it |
| **DSP** | Digital Signal Processing | The normalization/clipping guard that cleans audio before forwarding |
| **RVC** | Retrieval-based Voice Conversion | Hop 2 model that reshapes TTS output into a target voice timbre |
| **IVF** | Inverted File (indexing) | The `IVF298` index structure used by RVC for efficient feature retrieval |
| **WAV** | Waveform Audio File Format | The raw, uncompressed audio container used between pipeline stages |
| **VRAM** | Video RAM | GPU memory budget shared between RVC and llama-server on Z170 |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's GPU computing platform enabling accelerated inference |
| **API** | Application Programming Interface | The HTTP interface (`/v1/audio/speech`) that clients call |
| **IaC** | Infrastructure as Code | The Ansible playbook approach — declarative, version-controlled provisioning |
| **MoE** | Mixture of Experts | Not used here, but relevant to the broader lab's LLM architecture |
| **F0** | Fundamental Frequency (pitch) | The `F0_UP_KEY` parameter controls pitch shifting in RVC conversion |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 06:03 AM EST.*
