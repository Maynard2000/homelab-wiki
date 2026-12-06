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

Before each synthesis request, the adapter checks whether the GPT or SoVITS model weights referenced in the profile have changed since the last request. If a new weight path is detected and the file exists on disk, it calls the GPT-SoVITS backend's `/set_gpt_weights` or `/set_sovits_weights` HTTP endpoints to hot-swap the model. This means you can change the voice model on disk and update the profile JSON without restarting either service. A module-level `_loaded_weights` dict tracks what's currently loaded so redundant swaps are skipped.

### Cadence Normalizer (`normalize_sage_cadence`)

A lightweight text preprocessor that:
1. Collapses all whitespace runs into single spaces.
2. Rewrites leading "announcement" prefixes (e.g., `Notice.`, `Confirmed.`, `Warning.`) into a comma-separated form (`Notice, …`) so the TTS model delivers them with a natural pause rather than a hard stop.

This keeps the synthesized speech sounding like a consistent character voice rather than a robotic readout.

### Synthesis Endpoint (`/v1/audio/speech`)

The main POST handler. It accepts a `SpeechRequest` Pydantic model:

| Field | Type | Default | Notes |
|---|---|---|---|
| `input` | `str` | *(required)* | Text to synthesize |
| `voice` | `str` | `"great_sage"` | Voice identifier |
| `response_format` | `str` | `"wav"` | Output container format |
| `speed` | `float \| None` | `None` | Overrides profile `speed_factor` if set |
| `stream` | `bool` | `True` | Enable chunked streaming response |

Processing flow:

1. Normalize the input text via `normalize_sage_cadence`.
2. Load the current voice profile.
3. Sync backend weights if they changed.
4. Build a JSON payload for the GPT-SoVITS `/tts` endpoint, including all sampling parameters, reference audio path, and streaming mode flag.
5. If streaming is requested (and the voice is not `great_sage_dsp`), the adapter opens a connection to the backend and yields 4096-byte chunks back to the client via `StreamingResponse`. Otherwise it buffers the full response and returns it as a single `Response`.

### Health Endpoint (`/health`)

A GET endpoint returning a JSON status object with the node name, engine version, active voice, reference audio filename, and current GPT/SoVITS weight basenames. Useful for uptime monitoring and quick verification that the correct model is loaded.

---

## How It Is Deployed and Wired Together

### Deployment

The service is deployed via the Ansible playbook `deploy_tts.yml`, targeting the `pi4-worker-01` host. The playbook uses a `raw` task with privilege escalation (`doas` or `sudo`) to write files and restart services directly — no package manager or virtualenv activation step is visible in the playbook snippet.

### Network Topology

```
Client ──HTTP──▶ TTS Adapter (FastAPI)
                      │
                      ├─ /v1/audio/speech ──▶ GPT-SoVITS backend
                      │                        (127.0.0.1:9880/tts)
                      │
                      ├─ /health
                      │
                      └─ Weight sync calls ──▶ GPT-SoVITS backend
                                               /set_gpt_weights
                                               /set_sovits_weights
```

The adapter and the GPT-SoVITS backend communicate over plain HTTP on localhost (or a configurable host/port via `SOVITS_HOST` and `SOVITS_PORT` environment variables). The adapter itself is the public-facing service; the backend is never exposed directly.

### Data Flow Summary

| Step | Direction | Protocol | Purpose |
|---|---|---|---|
| 1 | Client → Adapter | HTTP POST `/v1/audio/speech` | Submit text + options |
| 2 | Adapter → Backend | HTTP POST `/tts` | Forward synthesis payload |
| 3 | Backend → Adapter | HTTP response (chunked or full) | Receive audio bytes |
| 4 | Adapter → Client | HTTP response (streaming or buffered) | Deliver WAV audio |
| 5 | Adapter → Backend | HTTP GET `/set_gpt_weights` / `/set_sovits_weights` | Hot-swap model weights when profile changes |

### Key File Paths on Disk

| Path | Role |
|---|---|
| `/opt/gpt-sovits/custom_weights/best_voice_profile.json` | Live voice profile (editable at runtime) |
| `/opt/raphael-multimodal/tts/kokoro/raphael_dsp.json` | DSP post-processing config |
| `/opt/raphael-tts-dataset/train_sage/wavs/sage_0026_trim.wav` | Reference audio for voice cloning |

The adapter reads these paths at request time (not at startup), meaning profile and weight changes take effect on the very next request without a restart.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 15:07 UTC.*
