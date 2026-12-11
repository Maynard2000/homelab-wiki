# Voice Optimization Node

## Overview

The Voice Optimization Node is a text-to-speech (TTS) service deployed on the homelab's Jetson Orin Nano hardware. It runs the **Kokoro-82M** model — a compact neural speech engine — behind a lightweight FastAPI server that exposes an OpenAI-compatible audio synthesis endpoint. The node acts as **Hop 1** in a multi-stage voice pipeline: other services (such as the lab-runner agent) send text requests and receive WAV audio, which is then forwarded to a downstream neural voice conversion stage for final timbre shaping.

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

A small but capable neural TTS model. It converts input text into natural-sounding speech audio. The default voice profile is `af_aoede` at `speed=0.94`. The model is loaded lazily on first request (via `get_engine()`) to avoid holding GPU memory when idle — a critical design choice on the Orin's constrained VRAM budget.

**Output characteristics:**
- 24 kHz mono WAV
- ~1.7 s synthesis latency per request
- Base prosody only (no voice cloning — that's Hop 2's job)

### FastAPI HTTP Server

A minimal Python web server exposing two endpoints:

- **`GET /health`** — Returns engine status, active voice name, and current DSP configuration. Used by monitoring and the lab-runner to confirm the node is alive.
- **`POST /v1/audio/speech`** — Accepts a JSON body with `input` (text), `voice` (optional, defaults to `af_aoede`), and `response_format` (defaults to `wav`). Returns raw WAV audio bytes.

This endpoint mirrors the OpenAI TTS API shape, making it a drop-in replacement for any client expecting that interface.

### DSP Pipeline

A post-processing stage baked into the server that performs:

- **Stereo normalization** — Ensures left/right channel balance.
- **Clipping guard** — Checks peak amplitude; if `peak > 0.96`, the signal is attenuated to prevent audible distortion in downstream stages.

---

## How It Fits in the Voice Pipeline

The TTS node is **Hop 1** of a two-hop neural voice chain:

1. **Hop 0 — Opener Playback** *(lab-runner local)*
   - Pre-recorded openers served from `/static/openers/` at `0 ms` latency, followed by a `380 ms` cadence pause.
   - The spoken body is capped to the first 2 declarative sentences (up to 260 characters) and fetched in parallel while the opener plays.

2. **Hop 1 — Base Prosody Synthesis (`orin-nano:8880`)**
   - Kokoro-82M generates 24 kHz mono WAV with default prosody.
   - This is the "skeleton" voice — intelligible but generic.

3. **Hop 2 — Neural Voice Conversion (`z170n:8890`)**
   - A custom RVC v2 model (`great_sage_en.pth` + `great_sage_en.index`) transforms the base prosody into the target voice timbre.
   - Trained on 68 verified English dub clips over 400 epochs (IVF298, 40 kHz).
   - Runs on CUDA GPU co-resident with `llama-server.service` at ~10,485 / 11,264 MiB VRAM.

The lab-runner orchestrates this chain: it sends text to Hop 1, receives WAV, forwards it to Hop 2, and streams the final audio back to the user.

---

## Deployment & Wiring

| Aspect | Detail |
|--------|--------|
| **Playbook** | `deploy-orin-kokoro.yml` |
| **Systemd unit** | `raphael-tts.service` |
| **Listen port** | `8880` |
| **Model loading** | Lazy (first request triggers GPU load) |
| **Memory strategy** | Avoids idle VRAM hold on Orin |

The Ansible playbook handles:
- Installing Python dependencies (FastAPI, Kokoro, numpy/scipy for DSP)
- Downloading and placing model weights
- Configuring the systemd unit for automatic restart on failure
- Opening port 8880 on the Orin Nano

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **TTS** | Text-to-Speech | Core function of this node — converts written text into spoken audio |
| **STT** | Speech-to-Text | The inverse pipeline stage (Whisper); pairs with TTS for full voice I/O |
| **RVC** | Retrieval-based Voice Conversion | Hop 2's technique — transforms generic TTS output into a specific voice identity |
| **DSP** | Digital Signal Processing | The normalization/clipping guard that keeps audio clean before Hop 2 |
| **VRAM** | Video RAM | The Orin's constrained GPU memory; lazy loading prevents OOM |
| **OOM** | Out of Memory | Critical failure mode on edge devices; lazy model loading mitigates this |
| **WAV** | Waveform Audio File Format | The raw, uncompressed audio format used between pipeline hops |
| **IVF** | Inverted File (index) | The RVC index structure (`IVF298`) that speeds up voice similarity search |
| **API** | Application Programming Interface | The HTTP contract (`/v1/audio/speech`) that lets any service call this node |
| **IaC** | Infrastructure as Code | The Ansible playbook approach — reproducible, version-controlled deployment |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's GPU computing platform used by both Hop 1 and Hop 2 |
| **Hz / kHz** | Hertz (kilohertz) | Sample rate — 24 kHz output from Kokoro, 40 kHz from RVC |
| **CAD** | Computer-Aided Design | *(Not used here — listed for disambiguation)* |
| **MoE** | Mixture of Experts | *(Not used on this node — relevant to LLM routing elsewhere in the lab)* |

**Key Concept — Lazy Loading:** On memory-constrained edge hardware like the Jetson Orin Nano, loading an 82M-parameter model into VRAM at boot wastes precious resources if the service goes unused for hours. Lazy loading defers the GPU allocation until the first real request arrives, keeping the system responsive for co-located services.

**Key Concept — Pipeline Hopping:** Rather than running one monolithic model that does both prosody and voice cloning, the homelab splits the work across two specialized nodes. This allows independent scaling, easier model

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 11:37 PM EST.*
