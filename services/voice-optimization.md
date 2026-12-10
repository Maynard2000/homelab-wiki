# Voice Optimization Service

## Overview

The Voice Optimization Service delivers text-to-speech (TTS) synthesis across the homelab. A **Kokoro-82M** speech engine runs on an NVIDIA Jetson Orin node, served through a **FastAPI** HTTP endpoint with a built-in NumPy DSP pipeline for audio normalization. The front-end dashboard maintains a **speech queue** that fetches synthesized audio blobs and plays them sequentially in the browser.

> **Note:** Earlier wiki revisions listed components (RabbitMQ, Kafka, Kubernetes, Jenkins, etc.) that do not appear in any canonical git files for this service. Those entries have been **removed** as stale.

---

## Installed & Configured Components

| Component | Role |
|-----------|------|
| **Kokoro-82M** | TTS speech engine (82M parameters) |
| **FastAPI** | HTTP API serving synthesis endpoints |
| **NumPy DSP** | Peak normalization & stereo clipping |
| **Ansible Playbooks** | Deployment automation to Jetson Orin |
| **Dashboard Voice Queue** | Browser-side speech playback |

---

## What Each Component Does

### Kokoro-82M Speech Engine

The core TTS model. It takes text input and generates stereo WAV audio. The engine is loaded lazily on first request via `get_engine()` and cached for subsequent calls. The default voice profile is **`af_aoede`**.

### FastAPI Service

A lightweight Python web server exposing two endpoints:

- **`GET /health`** — Returns engine status, active voice, and current DSP configuration.
- **`POST /v1/audio/speech`** — Accepts a JSON body with `input` (text), `voice` (optional, defaults to `af_aoede`), and `response_format` (defaults to `wav`). Returns synthesized audio bytes.

A companion health check in the multimodal playbook also verifies that the voice model file exists on disk (`os.path.exists(VOICE_PATH)`).

### NumPy DSP Pipeline

Post-processing applied to raw model output before returning audio:

- **Peak normalization** — If the peak amplitude exceeds **0.96**, both stereo channels are scaled down proportionally (`0.96 / peak`).
- **Clipping** — Left and right channels are hard-clipped to the **[-1.0, 1.0]** range.
- **16-bit PCM conversion** — The float array is multiplied by 32767 and cast to `int16` for standard WAV encoding.

### Dashboard Voice Queue

The browser-side front-end manages a `speechQueue` array. Key behaviors:

- **Toggle control** — A voice button switches between `Voice: ON` and `Voice: OFF`. Enabling voice triggers a boot chime and pre-warms "Sage openers" (cached TTS phrases).
- **Sequential drain** — `drainSpeechQueue()` processes items one at a time. Each item carries a `blobPromise` that calls `fetchTtsBlob(text)` to hit the Kokoro endpoint.
- **Epoch guard** — A `speechEpoch` counter invalidates in-flight requests when voice is toggled off or the queue is reset, preventing stale audio from playing.
- **Audio playback** — Each blob is converted to an object URL and played via the `Audio` API. The URL is revoked after playback completes.

---

## How It Is Deployed & Wired Together

### Ansible Playbooks

Two playbooks handle deployment to the Jetson Orin node:

| Playbook | Purpose |
|----------|---------|
| `deploy-orin-kokoro.yml` | Deploys the Kokoro TTS engine and FastAPI service |
| `deploy-orin-multimodal.yml` | Deploys the broader multimodal stack; includes voice model file verification |

Both playbooks are part of the **`homelab-iac`** repository and use the standard `inventory.ini` for host targeting.

### Data Flow

1. **Dashboard** enqueues a text string into `speechQueue`.
2. **`fetchTtsBlob()`** sends a `POST` to the Kokoro FastAPI endpoint (`/v1/audio/speech`) with the text payload.
3. **Kokoro engine** synthesizes raw float audio; the **DSP pipeline** normalizes, clips, and converts to 16-bit PCM.
4. **Response** returns WAV bytes to the browser.
5. **`Audio` API** plays the blob; the queue drains the next item.

### Health Monitoring

The `GET /health` endpoint provides a quick status check:

```json
{
  "status": "ok",
  "engine": "kokoro-82m",
  "voice": "af_aoede",
  "dsp": "<active DSP config>"
}
```

The multimodal playbook adds a secondary check confirming the voice model file is present on disk.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 03:58 PM EST.*
