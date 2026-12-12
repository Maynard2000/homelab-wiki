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

A lightweight digital signal processing stage that performs stereo normalization and a clipping guard. If the peak amplitude across left or right channels exceeds 0.96, the pipeline applies attenuation to prevent audio distortion. This ensures clean signal handoff to the downstream voice conversion stage.

### Hop 2 — Neural Voice Conversion (Z170)

The Z170 node runs `raphael-rvc.service` on port `8890`, which applies a custom RVC v2 model (`great_sage_en.pth` + `great_sage_en.index`) trained for 400 epochs on 68 verified English dub clips. The model uses IVF298 indexing at 40 kHz output. It runs on CUDA GPU (`cuda:0`, `is_half=True`) co-resident with `llama-server.service` (`--ctx-size 8192`) at approximately 10,485 / 11,264 MiB VRAM usage.

---

## How It Is Deployed & Wired Together

### Deployment Flow

1. **Ansible playbook** (`deploy-orin-kokoro.yml`) provisions the Orin Nano: installs Python dependencies, downloads Kokoro-82M model weights, and configures the FastAPI server.
2. **Systemd unit** (`raphael-tts.service`) manages the process lifecycle — start on boot, restart on failure.
3. The Z170 node's `raphael-rvc.service` is provisioned separately and listens on port `8890`.

### Data Flow (Voice Pipeline)

1. **Opener stage**: Pre-recorded audio clips served from `/static/openers/` play instantly (0 ms latency), followed by a 380 ms cadence pause. The spoken body is capped to the first 2 declarative sentences (up to 260 characters) and fetched in parallel while the opener plays.
2. **Hop 1 — Base Prosody Synthesis** (`orin-nano:8880`): The lab-runner sends text to the Kokoro-82M endpoint. The model synthesizes 24 kHz mono WAV audio (~1.7 s latency).
3. **Hop 2 — Neural Voice Conversion** (`z170n:8890`): The WAV audio is forwarded to the RVC service, which reshapes the timbre to match the target voice profile using the custom-trained model on GPU.

### Ports & Endpoints

- **`orin-nano:8880`** — `raphael-tts.service`
  - `POST /v1/audio/speech` — OpenAI-compatible TTS endpoint
  - `GET /health` — liveness probe
- **`z170n:8890`** — `raphael-rvc.service`
  - Neural voice conversion endpoint (RVC v2)

### Key Configuration Details

- **Voice**: `af_aoede`
- **Speed**: `0.94`
- **Output format**: 24 kHz mono WAV
- **Clipping threshold**: 0.96 peak amplitude
- **RVC model**: `great_sage_en.pth` + `great_sage_en.index` (IVF298, 40 kHz, 400 epochs)
- **GPU co-residency**: RVC shares GPU with `llama-server.service` at ~10,485 MiB / 11,264 MiB VRAM

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **TTS** | Text-to-Speech | Core function of this node — converts written text into spoken audio |
| **DSP** | Digital Signal Processing | The normalization/clipping guard ensures clean audio before downstream processing |
| **RVC** | Retrieval-based Voice Conversion | Hop 2 model that reshapes TTS output to match a target voice timbre |
| **WAV** | Waveform Audio File Format | The audio container format used between pipeline stages |
| **IVF** | Inverted File Index | Indexing structure used by the RVC model for efficient audio feature retrieval |
| **VRAM** | Video Random-Access Memory | GPU memory — critical constraint since RVC and llama-server share the same GPU |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's GPU computing platform used for neural inference |
| **API** | Application Programming Interface | The HTTP interface through which services communicate |
| **IaC** | Infrastructure as Code | The Ansible playbook approach ensures reproducible, version-controlled deployments |
| **F0** | Fundamental Frequency (pitch) | `F0_UP_KEY` parameter in RVC controls pitch shifting during voice conversion |
| **MoE** | Mixture of Experts | Not used here, but relevant to the broader homelab's LLM architecture |
| **STT** | Speech-to-Text | The inverse operation — used elsewhere in the homelab for voice input processing |

**Key Concept — Multi-Hop Voice Pipeline**: Rather than using a single monolithic model, the homelab splits voice generation into two stages. Hop 1 (Kokoro-82M on Orin Nano) handles prosody and natural speech rhythm efficiently on edge hardware. Hop 2 (RVC on Z170) applies heavy GPU-based voice cloning for final quality. This separation allows each stage to run on hardware best suited to its computational profile.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 10:28 PM EST.*
