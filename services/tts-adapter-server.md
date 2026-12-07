# TTS Adapter Server

## Overview

The **TTS Adapter Server** is a FastAPI-based sidecar service running on the **Orin Nano** node. It acts as an intelligent intermediary between OpenAI-compatible speech API clients and a **GPT-SoVITS v2** voice-synthesis backend. The service exposes a `/v1/audio/speech` endpoint that mirrors the OpenAI TTS API shape, making it a drop-in replacement for any client that expects that interface. Its job is to normalize text cadence, manage voice-profile configuration, synchronize model weights on the backend, and proxy synthesis requests — with optional streaming support.

---

## What Is Installed and Configured

| Component | Detail |
|---|---|
| **Framework** | FastAPI (Python), served via Pydantic request models |
| **Backend Engine** | GPT-SoVITS v2 (streaming-capable), reachable at `SOVITS_HOST:SOVITS_PORT` (default `127.0.0.1:9880`) |
| **Voice Profile** | JSON file at `/opt/gpt-sovits/custom_weights/best_voice_profile.json` |
| **DSP Config** | `/opt/raphael-multimodal/tts/kokoro/raphael_dsp.json` |
| **Reference Audio** | `/opt/raphael-tts-dataset/train_sage/wavs/sage_0026_trim.wav` |
| **Deployment Target** | `pi4-worker-01` (per Ansible playbook `deploy_tts.yml`) |
| **Key Python Deps** | `fastapi`, `pydantic`, `numpy`, `urllib.request` |

---

## What Each Component Does

### Voice Profile Loader (`load_voice_profile`)

Reads a JSON file from disk and merges it over a hardcoded `DEFAULT_PROFILE`. The defaults define the "Great Sage" voice character:

| Parameter | Default Value | Purpose |
|---|---|---|
| `ref_audio_path` | `sage_0026_trim.wav` | Reference audio clip the model clones from |
| `prompt_text` | *"Confirmed, analysis complete…"* | Transcript matching the reference clip |
| `top_k` | 5 | Sampling parameter controlling token diversity |
| `top_p` | 0.85 | Nucleus-sampling threshold |
| `temperature` | 0.55 | Controls randomness in generation |
| `speed_factor` | 1.06 | Slight speed-up over natural pace |

If the profile file is missing or malformed, the service silently falls back to defaults — no crash.

### Weight Synchronizer (`sync_backend_weights`)

Before each synthesis request, the adapter checks whether the GPT or SoVITS model weights referenced in the profile have changed since the last request. If a new weight path is detected and the file exists on disk, it calls the GPT-SoVITS backend's `/set_gpt_weights` or `/set_sovits_weights` HTTP endpoints to hot-swap the model. This means you can update model weights on disk and the adapter will pick them up on the next request without restarting either service. A module-level `_loaded_weights` dict tracks what's currently loaded so redundant swaps are skipped.

### Cadence Normalizer (`normalize_sage_cadence`)

A lightweight regex pass that cleans up incoming text before synthesis. It collapses whitespace and rewrites leading keywords like "Notice.", "Confirmed.", "Warning." into comma-separated forms ("Notice, …") so the TTS model produces natural-sounding speech without staccato pauses.

### Synthesis Endpoint (`POST /v1/audio/speech`)

The main entry point. It accepts a `SpeechRequest` (Pydantic model) with fields:

| Field | Type | Default | Notes |
|---|---|---|---|
| `input` | `str` | required | Text to synthesize |
| `voice` | `str` | `"great_sage"` | Voice profile selector |
| `response_format` | `str` | `"wav"` | Output format |
| `speed` | `float \| None` | `None` | Overrides profile speed if set |
| `stream` | `bool` | `True` | Enable streaming response |

The handler normalizes the text, loads the voice profile, syncs weights, then builds a JSON payload for the GPT-SoVITS backend at `http://{BACKEND_HOST}:{BACKEND_PORT}/tts`. The payload includes all sampling parameters, the reference audio path, and a `streaming_mode` flag. Streaming is enabled unless the voice is `"great_sage_dsp"` (a special non-streaming DSP variant).

### Streaming Proxy (`_stream_backend_chunks`)

When streaming is active, the adapter opens a connection to the backend's `/tts` endpoint and yields 4096-byte chunks as they arrive, wrapping them in a `StreamingResponse`. This gives the client audio data incrementally rather than waiting for the full clip.

### Health Endpoint (`GET /health`)

Returns a JSON status object reporting the node name, engine version, active voice, reference audio filename, and current GPT/SoVITS weight filenames (or "default" if unset). Useful for monitoring and readiness probes.

---

## How It Is Deployed and Wired Together

### Deployment via Ansible

The playbook `deploy_tts.yml` targets the `pi4-worker-01` host. It uses a `raw` task (no Python dependency on the target) that escalates privileges via `doas` or `sudo`, sets the system clock, and writes the server script to disk. The playbook also provisions a secondary Piper TTS server at `/opt/piper/server.py` using ONNX Runtime for lightweight fallback synthesis.

### Network Topology

```
Client (OpenAI-compatible)
  │
  ▼  POST /v1/audio/speech
TTS Adapter (FastAPI, Orin Nano)
  │
  ▼  POST /tts  (http://127.0.0.1:9880)
GPT-SoVITS v2 Backend
```

The adapter and backend communicate over localhost HTTP on port **9880**. The adapter itself listens on whatever port the FastAPI/uvicorn process is bound to (not hardcoded in the script — set at the systemd or process level).

### Data Flow — Request Lifecycle

1. **Client** sends `POST /v1/audio/speech` with JSON body matching `SpeechRequest`.
2. **Adapter** normalizes text via `normalize_sage_cadence`.
3. **Adapter** loads voice profile from disk (or falls back to defaults).
4. **Adapter** calls `sync_backend_weights` — if weight paths changed, it hot-swaps via the backend's weight endpoints.
5. **Adapter** constructs the full synthesis payload (text, reference audio, sampling params, streaming flag).
6. **Adapter** forwards the payload to `http://{SOVITS_HOST}:{SOVITS_PORT}/tts`.
7. **Backend** synthesizes audio and responds (streamed or buffered).
8. **Adapter** relays the audio back to the client as a `StreamingResponse` or a single `Response` with WAV content.

### Environment Variables

| Variable | Default | Purpose |
|---|---|---|
| `SOVITS_HOST` | `127.0.0.1` | GPT-SoVITS backend hostname |
| `SOVITS_PORT` | `9880` | GPT-SoVITS backend port |

### Key File Paths on Disk

| Path | Role |
|---|---|
| `/opt/gpt-sovits/custom_weights/best_voice_profile.json` | Runtime voice profile (overridable) |
| `/opt/raphael-multimodal/tts/kokoro/raphael_dsp.json` | DSP post-processing config |
| `/opt/raphael-tts-dataset/train_sage/wavs/sage_0026_trim.wav` | Reference audio for voice cloning |
| `/opt/piper/server.py` | Lightweight Piper TTS fallback server |
| `/opt/piper/voices/en_US-amy-medium.onnx` | Piper ONNX voice model |

---

## Summary

The TTS Adapter Server is a thin but resilient middleware layer. It decouples clients from the specifics of the GPT-SoVITS engine, handles graceful fallbacks (missing profiles, weight sync failures), and adds voice-character normalization so the "Great Sage" persona sounds consistent. Deployment is fully automated via Ansible, and the entire stack runs locally on the Orin Nano with no external network dependencies for synthesis.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 07:13 AM EST.*
