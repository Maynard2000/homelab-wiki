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
| `temperature` | `0.55` | Creativity/randomness control |
| `speed_factor` | `1.06` | Slight speed-up for natural cadence |

If the profile file exists on disk, its keys override the defaults. This allows runtime voice changes without code edits.

### Weight Synchronizer (`sync_backend_weights`)

Before each synthesis request, the adapter checks whether the GPT or SoVITS weight paths in the profile have changed since the last load. If a new weight file is detected on disk, it calls the GPT-SoVITS backend's `/set_gpt_weights` or `/set_sovits_weights` endpoint via HTTP GET with a query-string path. This hot-swaps model weights without restarting either service.

### Cadence Normalizer (`normalize_sage_cadence`)

A regex-based text cleaner that:
- Collapses whitespace runs into single spaces.
- Rewrites leading status words (e.g., `Notice.`, `Confirmed,`) into comma-separated form (`Notice,`) to match the Sage's speech rhythm.

This ensures synthesized audio sounds consistent with the character voice regardless of how the upstream LLM formats its output.

### Synthesis Endpoint (`/v1/audio/speech`)

Accepts a `SpeechRequest` (Pydantic model) with fields:

- `input` — the text to speak
- `voice` — defaults to `"great_sage"`
- `response_format` — defaults to `"wav"`
- `speed` — optional override
- `stream` — defaults to `True`

The handler normalizes text, syncs weights, then proxies the request to the GPT-SoVITS backend at `127.0.0.1:9880`. When `stream=True`, it uses `_stream_backend_chunks` to yield 4096-byte chunks as a `StreamingResponse`, enabling low-latency playback. Otherwise it returns the full WAV buffer.

### Health Endpoint (`/health`)

Returns a JSON status object including the node name (`orin-nano`), engine identifier (`gpt-sovits-v2-streaming`), active voice profile name, and current weight filenames. Used by Ansible deployment verification and monitoring.

---

## How It Is Deployed and Wired Together

### Deployment

The service is deployed to the Orin Nano via the **`deploy-orin-kokoro.yml`** Ansible playbook. The playbook:

1. Writes the `tts_adapter_server.py` source to the target node.
2. Restarts the `raphael-tts` systemd unit.
3. Polls `http://localhost:<tts_port>/health` (up to 5 retries, 1-second delay) until a `200` response is received, confirming the service is live.

### Network Topology

- **Client → Adapter:** Callers (e.g., `lab-runner/multimodal.py`) hit the adapter's `/v1/audio/speech` endpoint. The `multimodal.py` module sends JSON payloads with `input`, `voice`, `speed`, and `response_format` fields, using a 25-second timeout.
- **Adapter → Backend:** The adapter proxies to GPT-SoVITS v2 at `127.0.0.1:9880` (configurable via `SOVITS_HOST` / `SOVITS_PORT` env vars). All communication is localhost — no external network exposure for the backend.
- **RVC Fallback:** If the primary synthesis path fails, `multimodal.py` falls back to a Kokoro-based path (`_convert_rvc`), returning raw Kokoro WAV output tagged as `'kokoro'`.

### Data Flow Summary

```
Client (multimodal.py)
  │  POST /v1/audio/speech  (JSON)
  ▼
TTS Adapter (FastAPI, Orin Nano)
  │  normalize text → sync weights → proxy
  ▼
GPT-SoVITS v2 (127.0.0.1:9880)
  │  streaming WAV chunks
  ▼
Client receives audio
```

### Systemd Integration

The `raphael-tts` systemd unit manages the FastAPI process lifecycle (start, stop, restart). The unit is configured to run on the Orin Nano and is the single point of control for the adapter's uptime.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **TTS** | Text-to-Speech | The core capability — converting written text into spoken audio for the Sage's voice output. |
| **DSP** | Digital Signal Processing | The `raphael_dsp.json` config controls audio post-processing (equalization, normalization) applied to synthesized speech. |
| **API** | Application Programming Interface | The adapter exposes a standardized HTTP API so any OpenAI-compatible client can use it without modification. |
| **WAV** | Waveform Audio File Format | The audio container format used for all synthesis output — uncompressed, widely supported. |
| **RVC** | Retrieval-based Voice Conversion | A fallback voice-conversion method used when the primary GPT-SoVITS path fails. |
| **KV-cache** | Key-Value Cache | GPT-SoVITS internally uses KV-cache during inference; weight hot-swapping clears and reloads this cache. |
| **IaC** | Infrastructure as Code | The entire deployment is managed via Ansible playbooks (`deploy-orin-kokoro.yml`), ensuring reproducible,

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 04:17 PM EST.*
