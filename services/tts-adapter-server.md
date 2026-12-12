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
| `ref_audio_path` | `sage_0026_trim.wav` | Reference clip for voice cloning |
| `prompt_text` | *"Confirmed, analysis complete…"* | Transcript matching the reference audio |
| `top_k` | `5` | Sampling breadth for token selection |
| `top_p` | `0.85` | Nucleus sampling threshold |
| `temperature` | `0.55` | Randomness control |
| `speed_factor` | `1.06` | Slight speed-up for natural cadence |

If the profile file exists on disk, its keys override the defaults. This allows runtime voice tuning without code changes.

### Weight Sync (`sync_backend_weights`)

Before each synthesis request, the adapter checks whether the GPT or SoVITS weight paths in the profile have changed since the last load. If a new weight file is detected on disk, it calls the GPT-SoVITS backend's `/set_gpt_weights` or `/set_sovits_weights` endpoint via HTTP GET with the new path as a query parameter. This enables **hot-swapping** voice models without restarting either service.

### Cadence Normalizer (`normalize_sage_cadence`)

A regex-based text cleaner that:
- Collapses whitespace into single spaces.
- Rewrites leading status words (e.g., "Notice.", "Confirmed.") into comma-separated form ("Notice, …") to match the Sage's speech rhythm.

This ensures the synthesized output sounds consistent with the character's established delivery style.

### Synthesis Endpoint (`/v1/audio/speech`)

The main POST endpoint accepts a `SpeechRequest` (Pydantic model) with fields:

- `input` — the text to speak
- `voice` — defaults to `"great_sage"`
- `response_format` — defaults to `"wav"`
- `speed` — optional override
- `stream` — defaults to `True`

The handler normalizes the text, syncs weights if needed, then proxies the request to the GPT-SoVITS backend at `127.0.0.1:9880`. When streaming is enabled, it uses `_stream_backend_chunks` to yield 4096-byte chunks back to the client as a `StreamingResponse`.

### Health Endpoint (`/health`)

Returns a JSON status object reporting the node name, engine version, active voice profile, and current weight filenames. Used by the Ansible deploy playbook for post-deployment verification.

---

## How It Is Deployed and Wired Together

### Deployment Pipeline

The service is deployed via the **`deploy-orin-kokoro.yml`** Ansible playbook, which:

1. Writes the `tts_adapter_server.py` source to the Orin Nano.
2. Restarts the `raphael-tts` systemd unit.
3. Polls `http://localhost:<tts_port>/health` (up to 5 retries, 1s delay) until a `200` response is received, confirming the service is live.

### Network Topology

```
Client (lab-runner / OpenAI SDK)
        │
        ▼  POST /v1/audio/speech
┌───────────────────────┐
│  TTS Adapter Server   │  ← FastAPI, port = tts_port
│  (Orin Nano)          │
└───────────┬───────────┘
            │  HTTP proxy (127.0.0.1:9880)
            ▼
┌───────────────────────┐
│  GPT-SoVITS v2        │  ← Backend engine
│  (Orin Nano, localhost)│
└───────────────────────┘
```

The adapter and backend co-reside on the Orin Nano, communicating over loopback. External clients reach the adapter on its configured `tts_port`.

### Data Flow

1. **Client** sends text + voice parameters to `/v1/audio/speech`.
2. **Adapter** normalizes cadence, loads/merges voice profile, syncs weights if changed.
3. **Adapter** forwards the synthesis payload to GPT-SoVITS at `127.0.0.1:9880`.
4. **Backend** generates audio; adapter streams WAV bytes back to the client.

### Integration with `lab-runner`

The `lab-runner/multimodal.py` module calls the TTS service via `synthesize_speech_with_meta()`, which posts to `TTS_URL` with a JSON payload (`input`, `voice`, `speed`, `response_format`). It then attempts an RVC (Retrieval-based Voice Conversion) pass on the output; if RVC fails, it falls back to the raw Kokoro/GPT-SoVITS output.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **TTS** | Text-to-Speech | The core capability — converting written text into spoken audio for the Sage's voice. |
| **DSP** | Digital Signal Processing | Post-processing (speed, normalization) applied to audio output for quality. |
| **API** | Application Programming Interface | The `/v1/audio/speech` endpoint exposes a standardized interface clients can call. |
| **SDK** | Software Development Kit | OpenAI SDK clients can point at this adapter as a drop-in TTS backend. |
| **WAV** | Waveform Audio File Format | The audio container format used for synthesis output. |
| **RVC** | Retrieval-based Voice Conversion | An optional second-pass voice conversion applied after initial synthesis. |
| **JSON** | JavaScript Object Notation | Used for voice profiles, request payloads, and health responses. |
| **HTTP** | HyperText Transfer Protocol | The communication protocol between adapter and backend (loopback). |
| **SDK** | Software Development Kit | Client libraries that

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 03:02 PM EST.*
