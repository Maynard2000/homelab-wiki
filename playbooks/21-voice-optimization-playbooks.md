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

### Deployment Playbooks

| Playbook | Target | Purpose |
|----------|--------|---------|
| `deploy-orin-kokoro.yml` | Jetson AGX Orin | Full TTS provisioning |
| `deploy_raphael_train_z170n.yml` | z170n node | Training workflows |

The Orin playbook handles model loading, DSP setup, and API server configuration. The z170n training playbook invokes `ffmpeg` via subprocess for audio processing tasks.

---

## Recent Changes & Hardening

Recent commits have focused on **operational safety** rather than new voice features:

| Change | Purpose |
|--------|---------|
| `reset_sandbox` tool added | Immutable overlayroot reset with confirmation gate |
| `reset_sandbox` wired to inventory | Passes `homelab-iac` `inventory.ini`, verifies boot timestamp change |
| `create_tool` hardening | Fence/think stripping and syntax retry logic |
| Hang-watchdog (180s) | Wired into task heartbeats and ticket engine |
| Worker rename | `pi4-worker-01` → `worker-01` in telemetry, triage, inventory |

---

## How It Is Wired Together

### Data Flow

1. **Client** sends a `POST /v1/audio/speech` request with text payload.
2. **FastAPI server** on the Orin receives the request, loads the Kokoro-82M model via `get_engine()`.
3. **Model inference** produces raw float32 audio arrays (left/right channels).
4. **DSP stage** normalizes peaks, clips, and converts to `int16` PCM bytes.
5. **Response** returns WAV-formatted stereo audio to the caller.

### Key Implementation Details

- The `SpeechRequest` Pydantic model enforces the schema: `input` (str), `voice` (str, default `af_aoede`), `response_format` (str, default `wav`).
- The `/health` endpoint reports engine name (`kokoro-82m`), active voice, and current DSP configuration — useful for monitoring and readiness probes.
- Audio conversion uses `np.clip` to hard-limit samples, then scales by `32767.0` and casts to `np.int16` for standard 16-bit PCM encoding.

### Safety Gates

The `reset_sandbox` tool (recently added) requires explicit confirmation before executing and validates success by checking that the node's boot timestamp has changed after the overlayroot reset. This prevents accidental sandbox destruction and confirms the reset actually took effect.

The 180-second hang-watchdog monitors task heartbeats — if a task stops reporting within 180 seconds, the watchdog triggers and the ticket engine logs the incident. This catches stuck TTS inference jobs or deadlocked audio pipelines before they cascade.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 05:02 AM EST.*
