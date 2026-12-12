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
| `prompt_text` | *"Confirmed, analysis complete…"* | Transcription paired with reference audio |
| `top_k` | `5` | Sampling breadth for token selection |
| `top_p` | `0.85` | Nucleus sampling threshold |
| `temperature` | `0.55` | Randomness in generation |
| `speed_factor` | `1.06` | Slight speed-up for natural cadence |

If the profile file exists on disk, its keys override the defaults. This allows runtime voice tuning without code changes.

### Cadence Normalizer (`normalize_sage_cadence`)

A regex-based text preprocessor that:

- Collapses whitespace to single spaces.
- Rewrites leading status words (e.g., `Notice.`, `Confirmed.`, `Warning.`) from a period-delimited prefix to a comma-delimited prefix (`Notice, …`). This produces a smoother, more natural spoken cadence matching the Great Sage persona.

### Backend Weight Sync (`sync_backend_weights`)

Before each synthesis request, the adapter checks whether the GPT or SoVITS weight paths in the current profile differ from what the backend has loaded. If they differ, it calls the GPT-SoVITS REST endpoints:

- `GET /set_gpt_weights?weights_path=…`
- `GET /set_sovits_weights?weights_path=…`

This ensures the backend always uses the correct model weights without a restart.

### Synthesis Endpoint (`POST /v1/audio/speech`)

The main API surface. Accepts a `SpeechRequest` (Pydantic model) with fields:

- `input` — text to synthesize (max 320 chars enforced upstream in `multimodal.py`)
- `voice` — defaults to `"great_sage"`
- `response_format` — `"wav"`
- `speed` — optional override
- `stream` — boolean, defaults to `True`

The handler normalizes text, syncs weights, then proxies the request to the GPT-SoVITS backend at `127.0.0.1:9880`. When streaming is enabled, it uses `_stream_backend_chunks` to yield 4096-byte chunks back to the client via `StreamingResponse`.

### Health Endpoint (`GET /health`)

Returns a JSON status object including the node name, engine version, active voice profile, and current weight filenames. Used by the Ansible deploy playbook for post-deployment verification.

---

## How It Is Deployed and Wired Together

### Deployment Pipeline

The service is deployed to the Orin Nano via the Ansible playbook `deploy-orin-kokoro.yml`. Key steps:

1. **File push** — The `tts_adapter_server.py` script and supporting assets are copied to the Orin Nano.
2. **Systemd restart** — The `raphael-tts` unit is restarted via `ansible.builtin.systemd`.
3. **Health verification** — The playbook polls `http://localhost:<tts_port>/health` up to 5 times (1-second delay) until it returns HTTP 200, confirming the service is live.

### Port and Network Topology

| Service | Host | Port | Role |
|---|---|---|---|
| TTS Adapter | `orin-nano` | `tts_port` (env) | FastAPI sidecar |
| GPT-SoVITS v2 | `127.0.0.1` | `9880` | Synthesis backend |

The adapter and backend run on the same node. The adapter binds to a configurable port (set via environment), while the backend listens on localhost only — no external exposure.

### Data Flow

1. **Client** (e.g., `lab-runner/multimodal.py`) sends a JSON POST to the adapter's `/v1/audio/speech` endpoint with text, voice, and format.
2. **Adapter** normalizes cadence, loads the voice profile, syncs weights if needed.
3. **Adapter** forwards the request to GPT-SoVITS at `127.0.0.1:9880`.
4. **Backend** returns audio bytes (WAV).
5. **Adapter** streams or returns the audio to the client.

In `multimodal.py`, the client calls `synthesize_speech_with_meta()`, which sends a JSON payload with `input`, `voice`, `speed`, and `response_format`. It then attempts an RVC (Retrieval-based Voice Conversion) pass on the returned WAV; if that fails, it falls back to the raw Kokoro output.

### Environment Variables

| Variable | Default | Purpose |
|---|---|---|
| `SOVITS_HOST` | `127.0.0.1` | Backend hostname |
| `SOVITS_PORT` | `9880` | Backend port |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **TTS** | Text-to-Speech | The core capability — converting written text into spoken audio for the Great Sage voice. |
| **API** | Application Programming Interface | The adapter exposes an API so other services can request speech synthesis without knowing the backend details. |
| **DSP** | Digital Signal Processing | The `raphael_dsp.json` config controls audio post-processing (equalization, normalization) applied to synthesized output. |
| **RVC** | Retrieval-based Voice Conversion | A secondary voice transformation pass applied after initial synthesis; provides additional voice character shaping. |
| **WAV** | Waveform Audio File Format | The audio container format used for all synthesis output — uncompressed, widely compatible. |
| **JSON** | JavaScript Object Notation

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 08:07 PM EST.*
