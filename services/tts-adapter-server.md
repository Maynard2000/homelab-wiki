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

Before each synthesis request, the adapter checks whether the GPT or SoVITS model weights referenced in the profile have changed since the last request. If a new weight path is detected and the file exists on disk, it calls the GPT-SoVITS backend's `/set_gpt_weights` or `/set_sovits_weights` HTTP endpoints to hot-swap the model. This means you can update the voice model on disk without restarting either service. A module-level `_loaded_weights` dict tracks the last-known paths to avoid redundant calls.

### Cadence Normalizer (`normalize_sage_cadence`)

A lightweight regex pass that:
1. Collapses all whitespace runs into single spaces.
2. Rewrites leading "announcement" prefixes (e.g., `Notice.`, `Confirmed.`, `Warning.`) from a period-separated form to a comma-separated form (`Notice, …`). This nudges the synthesis model toward a more natural prosodic break at the start of each utterance.

### Synthesis Endpoint (`POST /v1/audio/speech`)

The main handler. It accepts a `SpeechRequest` Pydantic model:

| Field | Type | Default | Notes |
|---|---|---|---|
| `input` | `str` | *(required)* | Text to synthesize |
| `voice` | `str` | `"great_sage"` | Voice identifier |
| `response_format` | `str` | `"wav"` | Output format |
| `speed` | `float \| None` | `None` | Overrides profile `speed_factor` if set |
| `stream` | `bool` | `True` | Enable chunked streaming |

Processing flow:

1. **Normalize** the input text via `normalize_sage_cadence`.
2. **Load** the voice profile.
3. **Sync weights** — hot-swap if changed.
4. **Build payload** for the GPT-SoVITS backend, including `text`, `ref_audio_path`, `prompt_text`, sampling params, `speed_factor`, `text_split_method: "cut1"`, `batch_size: 2`, `parallel_infer: True`, and `media_type: "wav"`.
5. **Dispatch** — if streaming is requested (and voice is not `great_sage_dsp`), the adapter sends the payload to `http://{BACKEND_HOST}:{BACKEND_PORT}/tts` and streams 4096-byte chunks back to the client via `StreamingResponse`. Otherwise it collects the full response and returns it as a single `Response`.

### Health Endpoint (`GET /health`)

Returns a JSON status object reporting the node name (`orin-nano`), engine (`gpt-sovits-v2-streaming`), active voice, reference audio basename, and current GPT/SoVITS weight filenames. Useful for uptime monitoring and quick sanity checks.

---

## How It Is Deployed and Wired Together

### Deployment

The Ansible playbook `deploy_tts.yml` targets `pi4-worker-01`. It uses a `raw` task with privilege escalation (`doas` or `sudo`) to write configuration files and restart the service. The playbook is idempotent in the sense that it overwrites files at known paths and restarts the process.

### Network Topology

```
Client (OpenAI TTS SDK)
  │
  ▼  POST /v1/audio/speech
TTS Adapter (FastAPI, Orin Nano)
  │
  ▼  POST /tts  (http://127.0.0.1:9880)
GPT-SoVITS v2 Backend
```

The adapter and backend communicate over **localhost HTTP** on port **9880** by default. Both `SOVITS_HOST` and `SOVITS_PORT` are configurable via environment variables, allowing the backend to run on a different host if needed.

### Data Flow Summary

| Step | Direction | Protocol | Detail |
|---|---|---|---|
| 1 | Client → Adapter | HTTP POST | OpenAI-compatible `/v1/audio/speech` request |
| 2 | Adapter → Backend | HTTP POST | `/tts` with full synthesis payload (JSON body) |
| 3 | Adapter → Backend | HTTP GET | `/set_gpt_weights` or `/set_sovits_weights` (conditional, on weight change) |
| 4 | Backend → Adapter | HTTP chunked | 4096-byte audio chunks (streaming mode) |
| 5 | Adapter → Client | HTTP response | `StreamingResponse` or full `Response` with WAV body |

### Key File Paths

| Path | Role |
|---|---|
| `/opt/gpt-sovits/custom_weights/best_voice_profile.json` | Runtime voice profile (overridable) |
| `/opt/raphael-multimodal/tts/kokoro/raphael_dsp.json` | DSP post-processing config |
| `/opt/raphael-tts-dataset/train_sage/wavs/sage_0026_trim.wav` | Reference audio for voice cloning |

The adapter is designed to be resilient: missing profile files, weight-sync failures, and empty inputs are all handled gracefully with appropriate HTTP error codes (400 for empty text, 502 for weight-sync failures) rather than unhandled exceptions.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 09:32 AM EST.*
