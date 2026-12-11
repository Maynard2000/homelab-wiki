# Voice Optimization Node

## Overview

The Voice Optimization Node is a text-to-speech (TTS) service deployed on the homelab's Jetson Orin Nano hardware. It runs the **Kokoro-82M** model — a compact neural speech engine — behind a lightweight FastAPI server that exposes an OpenAI-compatible audio synthesis endpoint. The node acts as **Hop 1** in a multi-stage voice pipeline: other services (such as the lab-runner agent) send text requests and receive 24 kHz mono WAV audio, which is then forwarded to a downstream neural voice conversion stage on the Z170 node for final timbre shaping.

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
| `orin-nano` *(IP from inventory)* | `raphael-tts.service` | `8880` |
| `z170n` *(IP from inventory)* | `raphael-rvc.service` | `8890` |

> **Note:** Exact IPv4 addresses are maintained in the homelab inventory files. The Orin Nano hosts TTS synthesis; the Z170 node hosts downstream voice conversion.

---

## What Each Component Does (Plain English)

### Kokoro-82M Engine

A small but capable neural TTS model. It converts input text into natural-sounding speech audio. The default voice profile is `af_aoede` at `speed=0.94`. The model produces **24 kHz mono WAV** output with approximately **1.7 seconds of synthesis latency** per request.

### FastAPI Server

A thin HTTP layer that wraps the Kokoro model. It exposes:

- **`/v1/audio/speech`** — accepts text input and returns synthesized WAV audio (OpenAI-compatible endpoint shape).
- **`/health`** — liveness probe for monitoring and orchestration.

### DSP Pipeline (Normalization & Clipping Guard)

A post-processing stage built into the server. It checks the peak amplitude across left and right channels. If the peak exceeds **0.96**, normalization is applied to prevent clipping and distortion in the output audio. This ensures clean signal levels before the audio is handed off to the next pipeline hop.

---

## How It Fits in the Voice Pipeline

The voice pipeline is a two-hop chain:

1. **Hop 1 — Base Prosody Synthesis (`orin-nano:8880`):** The lab-runner agent sends text to the Kokoro TTS endpoint. The Orin Nano synthesizes speech and returns a 24 kHz mono WAV file (~1.7s latency).

2. **Hop 2 — Neural Voice Conversion (`z170n:8890`):** The WAV from Hop 1 is forwarded to the Z170 node, which runs a custom **RVC v2** model (`great_sage_en.pth` + `great_sage_en.index`, IVF298, 40 kHz, trained for 400 epochs on 68 verified Mallorie Rodak English dub clips). This stage reshapes the timbre to match the target voice. It runs on CUDA GPU (`cuda:0`, `is_half=True`, CUDA graph capture disabled) co-resident with `llama-server.service` (`--ctx-size 8192`) at ~10,485 / 11,264 MiB VRAM.

The spoken body text is capped to the first 2 declarative sentences (up to 260 characters) and fetched in parallel while a pre-recorded opener plays from `/static/openers/` with a 380ms cadence pause.

---

## Deployment & Wiring

### Ansible Playbook

The file `homelab-iac/playbooks/deploy-orin-kokoro.yml` handles full provisioning:

- Installs Python dependencies and model weights for Kokoro-82M.
- Deploys the FastAPI server script.
- Configures the systemd unit `raphael-tts.service` to start on boot and listen on port **8880**.

### Systemd Unit

- **Unit name:** `raphael-tts.service`
- **Host:** `orin-nano`
- **Port:** `8880`
- The service auto-starts and is monitored by systemd.

### Data Flow

```
lab-runner agent
  → POST text to orin-nano:8880/v1/audio/speech
  ← 24 kHz mono WAV (Hop 1)
  → forward WAV to z170n:8890 (Hop 2, RVC v2)
  ← final timbre-shaped audio
```

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **TTS** | Text-to-Speech | The core function of this node — converting written text into spoken audio. |
| **DSP** | Digital Signal Processing | The normalization and clipping guard that cleans up raw model output before delivery. |
| **RVC** | Retrieval-based Voice Conversion | The Hop 2 model on `z170n` that reshapes Kokoro's base voice into the target timbre. |
| **WAV** | Waveform Audio File Format | The audio container format produced by Kokoro and consumed by the RVC stage. |
| **VRAM** | Video Random-Access Memory | GPU memory; the RVC service on `z170n` uses ~10,485 MiB of 11,264 MiB available. |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's GPU computing platform; both TTS inference and RVC conversion leverage CUDA acceleration. |
| **IVF298** | Inverted File index with 298 clusters | The index structure used by the RVC v2 model for efficient voice feature retrieval. |
| **API** | Application Programming Interface | The FastAPI server exposes HTTP endpoints so other services can call TTS programmatically. |
| **IaC** | Infrastructure as Code | The Ansible playbook approach — all server configuration is version-controlled and reproducible. |
| **STT** | Speech-to-Text | The inverse of TTS; referenced in the broader voice pipeline for input transcription. |
| **MoE** | Mixture of Experts | Not used here, but a related model architecture concept; Kokoro-82M is a dense model, not MoE. |
| **OOM** | Out of Memory | A critical failure mode to watch — the RVC service runs close to VRAM limits alongside `llama-server`. |
| **TTL** | Time to Live | Relevant for caching strategies if synthesized audio is stored or forwarded through intermediate services. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 03:31 AM EST.*
