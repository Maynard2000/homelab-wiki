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

A lightweight post-processing stage built into the FastAPI server. It performs:

- **Stereo normalization** — ensures left and right channels are balanced.
- **Clipping guard** — checks peak amplitude across both channels; if the peak exceeds `0.96`, the signal is scaled down to prevent audible distortion.

### Downstream Voice Conversion (Hop 2 — Z170)

The Z170 node runs **RVC v2** (Retrieval-based Voice Conversion) using a custom model (`great_sage_en.pth` + `great_sage_en.index`) trained for 400 epochs on 68 verified English dub clips. It uses an `IVF298` index at 40 kHz output. The RVC service runs on CUDA GPU (`cuda:0`, `is_half=True`) and co-resides with `llama-server.service` at approximately 10,485 / 11,264 MiB VRAM usage.

---

## How It Is Deployed & Wired Together

### Deployment

The Ansible playbook `deploy-orin-kokoro.yml` handles:

1. Installing Python dependencies and model weights on the Orin Nano.
2. Configuring the FastAPI server with the Kokoro-82M engine.
3. Setting up the `raphael-tts.service` systemd unit for automatic startup.

### Data Flow Through the Voice Pipeline

1. **Opener playback** — Pre-recorded audio clips served from `/static/openers/` with 0 ms latency, followed by a 380 ms cadence pause. Whisper `word_end` trimming is used for timing.
2. **Hop 1 — Base Prosody Synthesis** (`orin-nano:8880`) — The lab-runner sends text to the Kokoro TTS endpoint. The spoken body is capped to the first 2 declarative sentences (up to 260 characters) and fetched in parallel while the opener plays. Output: 24 kHz mono WAV.
3. **Hop 2 — Neural Voice Conversion** (`z170n:8890`) — The WAV from Hop 1 is forwarded to the RVC service, which reshapes the timbre to match the target voice profile. Output: 40 kHz converted audio.

### Ports & Services

- **Port 8880** — `raphael-tts.service` on `orin-nano` (Kokoro TTS)
- **Port 8890** — `raphael-rvc.service` on `z170n` (RVC voice conversion)

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **TTS** | Text-to-Speech | The core function of this node — converting written text into spoken audio. |
| **STT** | Speech-to-Text | The inverse pipeline stage; used elsewhere in the lab for voice input processing. |
| **DSP** | Digital Signal Processing | The post-processing stage that normalizes audio levels and prevents clipping distortion. |
| **RVC** | Retrieval-based Voice Conversion | The Hop 2 model that transforms generic TTS output into a specific target voice timbre. |
| **IVF** | Inverted File (index) | The search index structure used by RVC to efficiently match voice characteristics during conversion. |
| **WAV** | Waveform Audio File Format | The uncompressed audio container used for intermediate pipeline output. |
| **VRAM** | Video RAM | Memory on the GPU; the Z170 node tightly manages VRAM between RVC and llama-server. |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's GPU computing platform; both RVC and llama-server use CUDA acceleration. |
| **IaC** | Infrastructure as Code | The Ansible playbook approach — all node configuration is version-controlled and reproducible. |
| **FastAPI** | — | A modern Python web framework used to wrap the Kokoro model behind a simple HTTP API. |
| **Hz / kHz** | Hertz / kilohertz | Audio sample rate — 24 kHz (Hop 1 output) and 40 kHz (Hop 2 output) determine audio fidelity. |
| **MoE** | Mixture of Experts | Not used here, but relevant in the broader lab context for model architecture discussions. |

**Key Concept — Multi-Hop Pipeline:** Rather than running one monolithic model, the voice pipeline splits work across two specialized nodes. Hop 1 (Orin Nano) handles prosody and clarity with a lightweight model; Hop 2 (Z170) handles voice identity with a heavier GPU model. This separation allows each node to use hardware appropriate to its workload and keeps latency low by parallelizing opener playback with synthesis.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 05:19 PM EST.*
