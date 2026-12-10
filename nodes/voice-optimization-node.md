# Voice Optimization Node

## Overview

The Voice Optimization Node is a text-to-speech (TTS) service deployed on the homelab's Jetson Orin hardware. It runs the **Kokoro-82M** model — a compact neural speech engine — behind a lightweight FastAPI server that exposes an OpenAI-compatible audio synthesis endpoint. The node acts as a dedicated voice backend: other services (such as the lab-runner agent) send text requests and receive WAV audio in return.

---

## What Is Installed & Configured

| Component | Role |
|-----------|------|
| **Kokoro-82M** | Neural TTS model (82M params) |
| **FastAPI server** | HTTP wrapper exposing `/v1/audio/speech` and `/health` |
| **DSP pipeline** | Stereo normalization & clipping guard |
| **Ansible playbook** | `deploy-orin-kokoro.yml` for provisioning |

The service is deployed via the Ansible playbook `homelab-iac/playbooks/deploy-orin-kokoro.yml`, which targets the Orin node and installs all dependencies, the model weights, and the Python server.

---

## What Each Component Does (Plain English)

### Kokoro-82M Engine

A small but capable neural TTS model. It converts input text into natural-sounding speech audio. The default voice profile is `af_aoede`. The model is loaded lazily on first request (via `get_engine()`) to avoid holding GPU memory when idle.

### FastAPI HTTP Server

A minimal Python web server that exposes two endpoints:

- **`GET /health`** — Returns engine status, active voice name, and current DSP configuration. Used by monitoring and the lab-runner to confirm the node is alive.
- **`POST /v1/audio/speech`** — Accepts a JSON body with `input` (text), `voice` (optional, defaults to `af_aoede`), and `response_format` (defaults to `wav`). Returns raw WAV audio bytes.

This endpoint mirrors the OpenAI TTS API shape, making it a drop-in replacement for clients already built against that interface.

### DSP Pipeline (Digital Signal Processing)

After synthesis, audio passes through a normalization stage:

- Left and right channels are checked for peak amplitude.
- If peak exceeds **0.96**, both channels are scaled down proportionally to prevent clipping.
- Output is converted to 16-bit stereo PCM (`int16`) — the standard WAV format.

This ensures consistent, distortion-free audio regardless of the raw model output level.

---

## How It Is Deployed & Wired Together

### Deployment

The service is provisioned through the Ansible playbook:

```
homelab-iac/playbooks/deploy-orin-kokoro.yml
```

This playbook handles:
- Installing Python dependencies (numpy, fastapi, uvicorn, kokoro)
- Deploying model weights to the Orin's storage
- Writing the server script and configuring it to run on boot

### Data Flow

1. **Client** (e.g., lab-runner agent on `ai-master`) sends a `POST` to the Kokoro node's `/v1/audio/speech` endpoint with text.
2. **Kokoro engine** synthesizes raw audio tensors.
3. **DSP stage** normalizes peaks and converts to stereo int16 PCM.
4. **Response** returns WAV bytes to the client.
5. **Client** plays the audio (e.g., via browser `Audio` element or system playback).

The lab-runner client manages a speech queue with epoch-based cancellation — if a new interaction starts, stale speech is discarded mid-stream.

### Health Monitoring

The `/health` endpoint allows the orchestration layer to verify the node is operational before routing synthesis requests. It reports:

- `status`: "ok"
- `engine`: "kokoro-82m"
- `voice`: active voice profile
- `dsp`: current DSP configuration state

### Recent Infrastructure Changes

Per recent commits, the homelab has been tightening operational controls around sandboxed nodes:

- **`reset_sandbox`** tool added to the mutating-tools confirmation gate, enabling verified overlayroot resets with boot-timestamp validation against the `homelab-iac` inventory.
- **Background hang-watchdog** (180s timeout) wired into task heartbeats and the ticket engine for automatic recovery.
- Node renamed from `pi4-worker-01` to `worker-01` across telemetry, triage, and inventory files.

These changes ensure the voice node and its sibling workers remain recoverable and consistently tracked within the homelab's automation framework.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 04:29 PM EST.*
