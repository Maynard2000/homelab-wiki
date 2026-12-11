# Voice Optimization Service

## Overview

The Voice Optimization Service delivers a **multi-hop speech synthesis pipeline** across the homelab. Rather than a single monolithic TTS server, audio passes through three distinct stages: an **opener** served instantly from pre-recorded static files, a **base prosody synthesis** hop on a Jetson Orin Nano using **Kokoro-82M**, and a **neural voice conversion** hop on a separate workstation using **RVC v2** to transform the output into a custom target voice. The front-end dashboard orchestrates playback by fetching synthesized audio blobs and playing them sequentially in the browser.

> **Note:** Earlier wiki revisions listed components (RabbitMQ, Kafka, Kubernetes, Jenkins, etc.) that do not appear in any canonical git files for this service. Those entries have been **removed** as stale.

---

## Installed & Configured Components

| Node | Role |
|------|------|
| `orin-nano` (Jetson Orin Nano) | Base TTS synthesis (Kokoro-82M) |
| `z170n` (Workstation) | Neural voice conversion (RVC v2) |
| Dashboard (browser) | Speech queue & sequential playback |

---

## The Three-Hop Voice Pipeline

### Hop 0 — Opener Playback (0 ms latency)

Pre-recorded audio openers are served from `/static/openers/` with **zero synthesis latency**. These are followed by a **380 ms cadence pause** before the body speech begins. The spoken body is capped to the **first 2 declarative sentences** (up to 260 characters) and is fetched **in parallel** while the opener plays, minimizing perceived delay.

### Hop 1 — Base Prosody Synthesis (`orin-nano:8880`)

- **Service:** `raphael-tts.service` (systemd)
- **Engine:** Kokoro-82M (82M parameters)
- **Voice profile:** `af_aoede`, `speed=0.94`
- **Output:** 24 kHz mono WAV
- **Latency:** ~1.7 s synthesis time

The engine is loaded lazily on first request via `get_engine()` and cached for subsequent calls. A FastAPI HTTP server exposes the synthesis endpoints.

### Hop 2 — Neural Voice Conversion (`z170n:8890`)

- **Service:** `raphael-rvc.service` (systemd)
- **Model:** Custom RVC v2 (`great_sage_en.pth` + `great_sage_en.index`)
- **Training:** IVF298 index, 40 kHz, 400 epochs on 68 verified Mallorie Rodak English dub clips
- **Runtime:** CUDA GPU (`cuda:0`, `is_half=True`, CUDA graph capture disabled)
- **VRAM co-residency:** Shares GPU with `llama-server.service` (`--ctx-size 8192`) at ~10,485 / 11,264 MiB VRAM (~0.4 GiB headroom)

---

## FastAPI Endpoints (Hop 1)

The Kokoro TTS service on `orin-nano` exposes:

- **`GET /health`** — Returns engine status, active voice, current DSP configuration, and whether the voice model file exists on disk (`os.path.exists(VOICE_PATH)`).
- **`POST /v1/audio/speech`** — Accepts JSON with `input` (text), `voice` (optional, defaults to `af_aoede`), and `response_format` (defaults to `wav`). Returns synthesized audio bytes.

A companion health check in the multimodal Ansible playbook (`deploy-orin-multimodal.yml`) verifies that the voice model file exists on disk post-deployment.

---

## Deployment & Wiring

### Ansible Playbooks

The `deploy-orin-multimodal.yml` playbook handles deployment to the Jetson Orin Nano. It provisions the Kokoro model, configures the FastAPI service, and runs a post-deploy health check confirming the voice model path resolves.

### Systemd Units

| Unit | Host | Port |
|------|------|------|
| `raphael-tts.service` | `orin-nano` | 8880 |
| `raphael-rvc.service` | `z170n` | 8890 |

### Data Flow

1. Dashboard triggers speech → fetches opener from `/static/openers/` (0 ms).
2. In parallel, dashboard sends text to `orin-nano:8880` for Kokoro synthesis (~1.7 s).
3. Kokoro output (24 kHz mono WAV) is forwarded to `z170n:8890` for RVC voice conversion.
4. Converted audio is streamed back to the browser and queued for sequential playback.

### VRAM Budget on `z170n`

The RVC service and `llama-server` co-reside on the same GPU. Combined usage sits at ~10,485 MiB out of 11,264 MiB available, leaving roughly **0.4 GiB headroom**. CUDA graph capture is disabled on the RVC side to avoid additional memory pressure.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **TTS** | Text-to-Speech | The core capability — converting written text into spoken audio |
| **STT** | Speech-to-Text | The inverse pipeline (Whisper-based), paired with TTS in the voice service family |
| **RVC** | Retrieval-based Voice Conversion | Neural model that transforms Kokoro's base voice into a custom target voice |
| **WAV** | Waveform Audio File Format | The audio container format produced at each pipeline hop |
| **DSP** | Digital Signal Processing | NumPy-based peak normalization and stereo clipping applied to output audio |
| **VRAM** | Video RAM | GPU memory — critical constraint since RVC and llama-server share the same GPU |
| **IVF** | Inverted File (index) | The RVC index structure (IVF298) used for efficient voice similarity retrieval |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's GPU computing platform — RVC runs on `cuda:0` with half-precision |
| **API** | Application Programming Interface | The HTTP interface (FastAPI) through which synthesis requests are made |
| **Hz / kHz** | Hertz / kilohertz | Sample rate — Kokoro outputs 24 kHz, RVC operates at 40 kHz |
| **IaC** | Infrastructure as Code | Ansible playbooks automate deployment and configuration of the Orin node |
| **systemd** | System and Service Manager | Linux service manager hosting `raphael-tts.service` and `raphael-rvc.service` |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 03:23 AM EST.*
