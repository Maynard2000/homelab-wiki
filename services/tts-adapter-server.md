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
| `prompt_text` | *"Confirmed, analysis complete…"* | Seed text matching reference audio |
| `top_k` | `5` | Sampling top-k for generation |
| `top_p` | `0.85` | Nucleus sampling threshold |
| `temperature` | `0.55` | Creativity/randomness control |
| `speed_factor` | `1.06` | Slight speed-up for natural cadence |

If the profile file exists on disk, its keys override the defaults. This allows runtime voice changes without code edits.

### Weight Sync (`sync_backend_weights`)

Before each synthesis request, the adapter checks whether the GPT or SoVITS weight paths in the profile have changed since the last load. If so, it calls the GPT-SoVITS backend's `/set_gpt_weights` or `/set_sovits_weights` endpoint (on `127.0.0.1:9880`) with the new path. This hot-swaps model weights without restarting either service.

### Cadence Normalizer (`normalize_sage_cadence`)

Applies regex-based cleanup to incoming text:

- Collapses whitespace.
- Replaces leading status words (e.g., "Notice.", "Confirmed.") with a comma form ("Notice,") to produce smoother speech output.

### Synthesis Endpoint (`POST /v1/audio/speech`)

Accepts a `SpeechRequest` (input text, voice, format, speed, stream flag). It:

1. Normalizes the text.
2. Syncs weights if needed.
3. Forwards the request to the GPT-SoVITS backend.
4. Returns either a full WAV response or a streaming chunked response depending on the `stream` flag.

### Health Endpoint (`GET /health`)

Returns a JSON status object including the node name, engine version, active voice profile name, and current weight filenames. Used by the deployment playbook for post-deploy verification.

---

## Deployment and Wiring

### Playbook: `deploy-orin-kokoro.yml`

This Ansible playbook deploys the TTS adapter to the Orin Nano. Key tasks:

- Writes the Python server file to disk.
- Restarts the `raphael-tts` systemd unit.
- Polls `http://localhost:<tts_port>/health` (up to 5 retries, 1 s delay) until a `200` response confirms the service is live.

### Playbook: `migrate-raphael-voice.yml`

Targets `pi4-worker-01` to **stop and disable** the legacy `raphael-tts` service there, ensuring no duplicate TTS instances remain on the old node.

### Playbook: `deploy-orin-multimodal.yml`

Contains a separate **Piper TTS** server (`server.py`) deployed under `{{ multimodal_root }}/tts/`. This is a lighter-weight, ONNX-based TTS option using `piper-voice` with a local `.onnx` model file. It coexists on the Orin Nano as an alternative/fallback engine.

### Data Flow Summary

```
Client → POST /v1/audio/speech (Orin Nano, raphael-tts)
       → normalize text
       → sync weights to GPT-SoVITS (127.0.0.1:9880)
       → proxy synthesis request
       ← WAV or streamed audio chunks returned
```

### Ports and Endpoints

| Service | Port | Role |
|---|---|---|
| `raphael-tts` (adapter) | Configured via `tts_port` | Client-facing API |
| GPT-SoVITS v2 backend | `9880` | Voice synthesis engine |

The adapter binds to a configurable port (set at deploy time) and communicates with the backend exclusively over localhost, keeping network exposure minimal.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 05:46 PM EST.*
