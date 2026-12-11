# TTS Adapter Server

## Overview

The **TTS Adapter Server** is a FastAPI-based sidecar service running on the **Orin Nano** node. It acts as an intelligent intermediary between OpenAI-compatible speech API clients and a **GPT-SoVITS v2** voice-synthesis backend. The service exposes a `/v1/audio/speech` endpoint that mirrors the OpenAI TTS API shape, making it a drop-in replacement for any client expecting that interface. Its job is to normalize text cadence, manage voice-profile configuration, synchronize model weights on the backend, and proxy synthesis requests — with optional streaming support.

> **Note:** A legacy `raphael-tts` service previously ran on `pi4-worker-01` (now renamed `worker-01`). It has been explicitly retired via the `migrate-raphael-voice.yml` playbook (stop + disable). The active TTS stack now lives entirely on the Orin Nano.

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
| `prompt_text` | *"Confirmed, analysis complete…"* | Transcription paired with reference |
| `top_k` | `5` | Sampling top-k for synthesis |
| `top_p` | `0.85` | Nucleus sampling threshold |
| `temperature` | `0.55` | Creativity/randomness control |
| `speed_factor` | `1.06` | Slight speed-up for natural cadence |

If the profile JSON exists on disk, its keys override the defaults. This allows runtime voice changes without code edits.

### Weight Sync (`sync_backend_weights`)

Before each synthesis call, the adapter checks whether the GPT or SoVITS weight paths in the profile have changed since the last request. If so, it hits the GPT-SoVITS backend's `/set_gpt_weights` or `/set_sovits_weights` endpoint (on `127.0.0.1:9880`) with the new path as a query parameter. This ensures the backend always runs the correct model without a restart.

### Cadence Normalizer (`normalize_sage_cadence`)

Applies two regex passes to incoming text:

- Collapses all whitespace runs into single spaces.
- Replaces leading command-style prefixes (`Notice.`, `Confirmed.`, `Warning.`, etc.) with a comma-delimited form (`Notice, …`) to produce smoother prosody in the synthesized output.

### Synthesis Endpoint (`POST /v1/audio/speech`)

Accepts a `SpeechRequest` (Pydantic model) with fields:

- `input` — the text to speak
- `voice` — defaults to `"great_sage"`
- `response_format` — defaults to `"wav"`
- `speed` — optional override
- `stream` — defaults to `True`

The handler normalizes the text, syncs weights, then forwards a JSON payload to the GPT-SoVITS backend. If `stream=True`, it uses `_stream_backend_chunks` to yield 4096-byte chunks back to the client as a `StreamingResponse`. Otherwise it buffers the full response.

### Health Endpoint (`GET /health`)

Returns a JSON status object including the node name (`orin-nano`), engine identifier (`gpt-sovits-v2-streaming`), active voice profile, and current weight filenames. Used by monitoring and the lab-runner web UI.

---

## How It Is Deployed and Wired Together

### Deployment

The service is deployed to the Orin Nano via the Ansible playbook **`deploy-orin-kokoro.yml`**, which copies `tts_adapter_server.py` into place and manages the `raphael-tts` systemd unit (start/enable/restart).

### Network Topology

| Node | Role |
|---|---|
| `orin-nano` | Runs TTS adapter + GPT-SoVITS v2 backend |
| `worker-01` | Legacy TTS host (retired) |

The adapter listens on the Orin Nano's network interface and proxies to the GPT-SoVITS engine at **`127.0.0.1:9880`** (localhost — same machine).

### Data Flow

1. **Client** (e.g., lab-runner `web.py`) sends `POST /api/tts` with text.
2. Lab-runner strips code blocks and markdown, then calls the TTS adapter's `/v1/audio/speech` endpoint.
3. Adapter normalizes cadence, syncs weights if changed, and forwards to GPT-SoVITS at `127.0.0.1:9880`.
4. GPT-SoVITS synthesizes audio; the adapter streams or buffers the WAV response back.
5. Lab-runner returns the audio to the client with an `X-Voice-Engine` header.

### Environment Variables

| Variable | Default | Purpose |
|---|---|---|
| `SOVITS_HOST` | `127.0.0.1` | GPT-SoVITS backend host |
| `SOVITS_PORT` | `9880` | GPT-SoVITS backend port |

These allow the backend to be relocated without code changes, though the current deployment keeps everything co-located on the Orin Nano.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 08:11 PM EST.*
