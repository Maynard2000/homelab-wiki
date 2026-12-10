# Voice Optimization Playbooks

## Overview

The Voice Optimization Playbooks cover the deployment and configuration of text-to-speech (TTS) services across the homelab, primarily targeting the **Jetson AGX Orin** as the inference host for the Kokoro TTS engine. Recent work has focused on hardening the deployment pipeline, adding safety gates to mutating tools, and wiring hang-detection into the task engine.

---

## What Is Installed & Configured

### Kokoro TTS Engine (Jetson AGX Orin)

The primary voice service is **Kokoro-82M**, a lightweight neural TTS model deployed on the Jetson AGX Orin via the Ansible playbook `deploy-orin-kokoro.yml`. It exposes a FastAPI-based HTTP server with the following endpoints:

- **`GET /health`** — Returns engine status, active voice model, and DSP configuration.
- **`POST /v1/audio/speech`** — Accepts a JSON body with `input` (text), `voice` (default: `af_aoede`), and `response_format` (default: `wav`). Returns synthesized stereo audio.

The audio pipeline includes a **DSP normalization stage** that:
- Checks peak amplitude across left/right channels.
- Scales down if peak exceeds 0.96 to prevent clipping.
- Clips samples to the `[-1.0, 1.0]` range.
- Converts to 16-bit PCM stereo (`int16`) for WAV output.

### Deployment Playbook

The playbook `deploy-orin-kokoro.yml` handles full provisioning on the Orin node — model loading, DSP setup, and API server configuration. A secondary playbook `deploy_raphael_train_z170n.yml` exists for training-related workflows and invokes `ffmpeg` via subprocess for audio processing tasks.

---

## Recent Changes & Hardening

Recent commits have focused on **operational safety** rather than new voice features:

| Change | Purpose |
|--------|---------|
| `reset_sandbox` tool added | Immutable overlayroot reset with confirmation gate |
| Inventory path verified | Passes `homelab-iac/inventory.ini`, checks boot timestamp |
| `create_tool` hardened | Fence/think stripping + syntax retry logic |
| Worker renamed | `pi4-worker-01` → `worker-01` across telemetry & inventory |
| Hang-watchdog wired | 180s background watchdog on task heartbeats |

The **`reset_sandbox`** tool is particularly relevant to voice operations — it provides a verified way to reset the Orin's overlayroot filesystem to a known-good state, which is critical if a TTS deployment leaves the node in a broken configuration. It now requires explicit confirmation before executing (mutating_tools gate).

---

## How It's Wired Together

### Data Flow

1. **Client request** → `POST /v1/audio/speech` on the Orin's API endpoint.
2. **Kokoro engine** synthesizes raw audio from text input.
3. **DSP stage** normalizes and converts to 16-bit stereo PCM.
4. **Response** returned as WAV bytes.

### Key Components

- **Inference host**: Jetson AGX Orin (GPU-accelerated TTS synthesis)
- **Model**: Kokoro-82M with voice `af_aoede` (default)
- **API framework**: FastAPI (Python)
- **Audio processing**: NumPy for DSP, ffmpeg for auxiliary tasks
- **Deployment**: Ansible playbooks from `homelab-iac` repo
- **Safety**: `reset_sandbox` for rollback, 180s hang-watchdog for stuck tasks

### Client-Side Voice Pipeline

The lab-runner frontend (`~/lab-runner/static/app.js`) manages speech playback with state tracking via `speechEpoch`, `isSpeaking`, and `stopAllSpeech()`. A known edge case: rapidly toggling voice off/on can wedge the playback queue if `stopAllSpeech()` doesn't properly reset `isSpeaking = false`.

---

## Operational Notes

- The Orin handles **all synthesis** — the 1080Ti is not involved in TTS inference.
- The hang-watchdog (180s timeout) will flag stuck synthesis tasks and integrate with the ticket engine for automated triage.
- Always verify the Orin's boot timestamp after a `reset_sandbox` to confirm the overlayroot actually reset.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 04:49 AM EST.*
