# TTS Adapter Server

## Overview

The **TTS Adapter Server** is a FastAPI-based sidecar service running on the **Orin Nano** node. It acts as an intelligent intermediary between OpenAI-compatible speech API clients and a **GPT-SoVITS v2** voice-synthesis backend. The service exposes a `/v1/audio/speech` endpoint that mirrors the OpenAI TTS API shape, making it a drop-in replacement for any client expecting that interface. Its job is to normalize text cadence, manage voice-profile configuration, synchronize model weights on the backend, and proxy synthesis requests — with optional streaming support.

> **Note:** A legacy `raphael-tts` service previously ran on `pi4-worker-01`. It has been explicitly retired via the `migrate-raphael-voice.yml` playbook (stop + disable). The active TTS stack now lives entirely on the Orin Nano.

---

## What Is Installed and Configured

| Component | Detail |
|---|---|
| **Framework** | FastAPI (Python), Pydantic request models |
| **Backend Engine** | GPT-SoVITS v2 (streaming), `127.0.0.1:9880` |
| **Voice Profile** | `/opt/gpt-sovits/custom_weights/best_voice_profile.json` |
| **DSP Config** | `/opt/raphael-multimodal/tts/kokoro/raphael_dsp.json` |
| **Reference Audio** | `/opt/raphael-tts-dataset/train_sage/wavs/sage_0026_trim.wav` |
| **Deployment Target** | Orin Nano (via `deploy-orin-kokoro.yml`) |
| **Systemd Unit** | `raphael-tts` |
| **Key Python Deps** | `fastapi`, `pydantic`, `numpy`, `urllib`, `wave`, `io`, `re`, `json`, `os` |

---

## What Each Component Does

### Voice Profile Loader (`load_voice_profile`)

Reads a JSON file from disk and merges it over a hardcoded `DEFAULT_PROFILE`. The defaults define the **"Great Sage"** voice character:

| Parameter | Default Value | Purpose |
|---|---|---|
| `ref_audio_path` | `sage_0026_trim.wav` | Reference audio for voice cloning |
| `prompt_text` | *"Confirmed, analysis complete…"* | Transcription paired with ref audio |
| `top_k` | `5` | Sampling parameter for synthesis |
| `top_p` | `0.85` | Nucleus sampling threshold |
| `temperature` | `0.55` | Creativity/randomness control |
| `speed_factor` | `1.06` | Slight speed-up for natural cadence |

If the profile file exists on disk, its values override the defaults. This allows runtime voice changes without restarting the service.

### Weight Synchronizer (`sync_backend_weights`)

Before each synthesis request, the adapter checks whether `gpt_weights` or `sovits_weights` paths in the profile have changed since the last call. If so, it issues an HTTP GET to the GPT-SoVITS backend at `127.0.0.1:9880` on the `/set_gpt_weights` or `/set_sovits_weights` endpoint, passing the new path as a query parameter. This hot-swaps model weights without a backend restart.

### Cadence Normalizer (`normalize_sage_cadence`)

Applies two regex passes to incoming text:

- Collapses all whitespace runs into single spaces.
- Replaces leading status prefixes (e.g., `Notice.`, `Confirmed.`) with a comma variant (`Notice,`) to produce smoother prosody in synthesis.

### Synthesis Endpoint (`POST /v1/audio/speech`)

Accepts a `SpeechRequest` (Pydantic model) with fields:

- `input` — the text to speak
- `voice` — defaults to `"great_sage"`
- `response_format` — defaults to `"wav"`
- `speed` — optional override
- `stream` — defaults to `True`

The handler normalizes the text, syncs weights, then forwards a JSON payload to the GPT-SoVITS backend. When `stream=True`, it yields 4096-byte chunks via `StreamingResponse`; otherwise it buffers the full response and returns a single `audio/wav` body.

### Health Endpoint (`GET /health`)

Returns a JSON object reporting service status, node name (`orin-nano`), engine identifier, active voice profile, and current weight filenames. Used by the deployment playbook for post-deploy verification.

---

## How It Is Deployed and Wired Together

### Deployment Playbook

The service is deployed via **`deploy-orin-kokoro.yml`**, which:

1. Writes the Python server file to the Orin Nano.
2. Restarts the `raphael-tts` systemd unit.
3. Polls `http://localhost:<tts_port>/health` (up to 5 retries, 1 s delay) until a `200` response confirms the service is live.

### Legacy Retirement

The **`migrate-raphael-voice.yml`** playbook targets `pi4-worker-01` and runs:

- `systemd: name=raphael-tts, enabled=false, state=stopped`

This ensures no duplicate TTS service remains on the Pi 4 cluster.

### Network Flow

```
Client → Orin Nano :<tts_port> /v1/audio/speech
              │
              ▼
      tts_adapter_server.py
              │  (HTTP GET, port 9880)
              ▼
      GPT-SoVITS v2 @ 127.0.0.1:9880
```

- The adapter binds to a configurable port (set via environment or playbook variable `tts_port`).
- All backend communication is localhost-only — no external exposure of port 9880.
- Environment variables `SOVITS_HOST` and `SOVITS_PORT` override the defaults (`127.0.0.1`, `9880`) if needed.

### Systemd Unit

The `raphael-tts` unit manages the FastAPI process lifecycle. It is restarted (not reloaded) during deployments to ensure fresh imports and weight state. The unit is enabled on boot so the service survives node reboots automatically.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 02:38 PM EST.*
