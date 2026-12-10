# Voice Optimization Service

## Overview

The Voice Optimization Service provides text-to-speech synthesis and voice-enabled interaction within the homelab. It centers on a **Kokoro-82M** speech engine deployed on an NVIDIA Jetson Orin node, exposed via a FastAPI HTTP service with built-in DSP (digital signal processing) for audio quality. The front-end dashboard integrates a speech queue system that plays synthesized audio through the browser.

> **Note:** The previous wiki page listed numerous components (RabbitMQ, Kafka, Kubernetes, Jenkins, etc.) that do not appear in any canonical git files for this service. Those entries have been **removed** as stale or inaccurate.

---

## Installed & Configured Components

| Component | Role |
|-----------|------|
| **Kokoro-82M** | TTS speech engine (82M params) |
| **FastAPI** | HTTP API serving synthesis endpoints |
| **NumPy DSP** | Audio normalization & clipping |
| **Ansible Playbook** | Deployment automation |
| **Dashboard Voice Queue** | Browser-side speech playback |

---

## What Each Component Does

### Kokoro-82M Speech Engine
The core TTS model. It takes text input and generates stereo WAV audio. The engine is loaded lazily on first request via `get_engine()` and cached for subsequent calls. The default voice profile is `af_aoede`.

### FastAPI Service
A lightweight Python web server exposing two endpoints:

- **`GET /health`** — Returns engine status, active voice, and current DSP configuration.
- **`POST /v1/audio/speech`** — Accepts a JSON body with `input` (text), `voice` (optional, defaults to `af_aoede`), and `response_format` (defaults to `wav`). Returns synthesized audio bytes.

### NumPy DSP Pipeline
Post-processing applied to raw model output before returning audio:

- **Peak normalization** — If the peak amplitude exceeds 0.96, both channels are scaled down proportionally to prevent clipping.
- **Stereo stacking** — Left and right channels are combined into a stereo array.
- **Clamping & conversion** — Values are clipped to `[-1.0, 1.0]`, then scaled to 16-bit integer PCM (`int16`) for WAV output.

### Dashboard Voice Queue
The front-end UI includes a voice toggle button (gold when active). When enabled:

- A boot chime plays and Sage openers are pre-warmed.
- A `speechQueue` array buffers text items. The `drainSpeechQueue()` function processes them sequentially, fetching TTS blobs from the Kokoro endpoint and playing them via the browser's `Audio` API.
- An **epoch guard** (`speechEpoch`) ensures stale audio is discarded if the user toggles voice off mid-queue.
- Disabling voice calls `stopAllSpeech()` and cancels pending playback.

---

## Deployment & Wiring

### Ansible Playbook

The service is deployed via the playbook `homelab-iac/playbooks/deploy-orin-kokoro.yml`, targeting the Jetson Orin node. A companion playbook `deploy-orin-multimodal.yml` handles the broader multimodal stack and verifies that the voice model file exists on disk (`VOICE_PATH`).

### Data Flow

1. **User types text** in the dashboard → item pushed to `speechQueue`.
2. **Browser calls** `POST /v1/audio/speech` on the Orin node with the text payload.
3. **Kokoro engine** generates raw audio → DSP pipeline normalizes and converts to 16-bit stereo PCM.
4. **WAV blob** returned to browser → `Audio` object plays it.
5. Queue drains sequentially; epoch checks prevent stale playback.

### Health Check

The `/health` endpoint confirms the engine is loaded and reports the active DSP configuration, making it suitable for uptime monitoring and readiness probes.

---

## Summary

The Voice Optimization Service is a focused, single-purpose TTS stack: a Kokoro-82M model behind a FastAPI wrapper with audio normalization, deployed on the Orin node via Ansible, and consumed by the dashboard's browser-side speech queue. No message brokers, streaming platforms, or container orchestrators are involved.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 05:00 AM EST.*
