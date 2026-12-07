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
| **Key Python Deps** | `fastapi`, `pydantic`, `numpy`, `urllib.request`, `wave`, `io`, `re`, `json`, `os` |

---

## What Each Component Does

### Voice Profile Loader (`load_voice_profile`)

Reads a JSON file from disk and merges it over a hardcoded `DEFAULT_PROFILE`. The defaults define the "Great Sage" voice character:

| Parameter | Default Value | Purpose |
|---|---|---|
| `ref_audio_path` | `sage_0026_trim.wav` | Reference audio clip the model clones from |
| `prompt_text` | *"Confirmed, analysis complete. It is a Hippokite herb…"* | Transcript matching the reference clip |
| `top_k` | 5 | Sampling parameter controlling token diversity |
| `top_p` | 0.85 | Nucleus-sampling threshold |
| `temperature` | 0.55 | Controls randomness in generation |
| `speed_factor` | 1.06 | Slight speed-up over natural pace |
| `gpt_weights` | `""` (empty) | Path to GPT model checkpoint (empty = backend default) |
| `sovits_weights` | `""` (empty) | Path to SoVITS model checkpoint (empty = backend default) |

If the profile file is missing or malformed, the service silently falls back to defaults — no crash.

### Weight Synchronizer (`sync_backend_weights`)

Before each synthesis request, the adapter checks whether the GPT or SoVITS model weights referenced in the profile have changed since the last request. It maintains an in-memory dict `_loaded_weights` tracking the currently active weight paths. If a new weight path is detected and the file exists on disk, it calls the GPT-SoVITS backend's `/set_gpt_weights` or `/set_sovits_weights` HTTP endpoints (with a 30-second timeout) to hot-swap the model. This means you can update model weights on disk without restarting either service — the adapter picks up the change on the next request.

### Cadence Normalizer (`normalize_sage_cadence`)

A lightweight text preprocessor that:
1. Collapses all whitespace runs into single spaces and strips leading/trailing whitespace.
2. Replaces sentence-initial keywords like *Notice*, *Answer*, *Confirmed*, *Report*, *Warning*, *Understood*, *Affirmative*, *Negative* — when followed by a period and space — with a comma instead. This smooths the prosody so the TTS model doesn't produce unnatural pauses after these robotic-sounding prefixes.

### Health Endpoint (`GET /health`)

Returns a JSON status object reporting the node name (`orin-nano`), engine (`gpt-sovits-v2-streaming`), active voice profile name, reference audio filename, and current GPT/SoVITS weight filenames (or `"default"` if unset). Useful for monitoring and readiness probes.

### Synthesis Endpoint (`POST /v1/audio/speech`)

The main workhorse. Accepts a `SpeechRequest` Pydantic model:

| Field | Type | Default | Notes |
|---|---|---|---|
| `input` | `str` | required | Text to synthesize |
| `voice` | `str` | `"great_sage"` | Voice profile selector |
| `response_format` | `str` | `"wav"` | Output audio format |
| `speed` | `float \| None` | `None` | Override profile speed |
| `stream` | `bool` | `True` | Enable streaming response |

**Request flow:**

1. Normalize the input text via `normalize_sage_cadence`. Reject empty results with HTTP 400.
2. Load the voice profile from disk.
3. Sync backend weights if they changed (HTTP 502 on failure).
4. Build a JSON payload for the GPT-SoVITS `/tts` endpoint, including all sampling parameters, reference audio path, prompt text, text-split method (`cut1`), batch size (2), speed factor, media type (`wav`), streaming mode flag, and `parallel_infer: True`.
5. Streaming is enabled when `req.stream` is true **and** the voice is not `"great_sage_dsp"` (a special DSP-processed voice that requires full-buffer post-processing).
6. If streaming: call `_stream_backend_chunks`, which opens a connection to `http://{BACKEND_HOST}:{BACKEND_PORT}/tts`, reads 4096-byte chunks in a loop (90-second timeout), and yields them as a `StreamingResponse`.
7. If non-streaming: collect the full response body and return it as a `Response` with the appropriate content type.

---

## How It Is Deployed and Wired Together

### Deployment

The Ansible playbook `deploy_tts.yml` targets the `pi4-worker-01` host. It uses a `raw` task with privilege escalation (via `doas` or `sudo`) to write the server script to disk and restart the service. The playbook also sets the system clock (`date -u -s`) as part of its execution block.

### Network Topology

```
Client (OpenAI TTS API shape)
  │
  ▼  POST /v1/audio/speech
TTS Adapter (FastAPI, Orin Nano)
  │
  ▼  POST /tts  (http://127.0.0.1:9880)
GPT-SoVITS v2 Backend
```

The adapter communicates with the GPT-SoVITS backend over plain HTTP on localhost (or a configurable host/port via `SOVITS_HOST` and `SOVITS_PORT` environment variables). Weight synchronization uses query-string parameters (`?weights_path=...`) on dedicated backend endpoints.

### Data Flow Summary

| Step | Direction | Protocol | Purpose |
|---|---|---|---|
| 1 | Client → Adapter | HTTP POST | Speech request with text |
| 2 | Adapter → Backend | HTTP POST `/tts` | Synthesis payload with voice params |
| 3 | Backend → Adapter | HTTP chunked response | Audio bytes (WAV) |
| 4 | Adapter → Client | HTTP response (streamed or buffered) | Final audio |
| 5 | Adapter → Backend | HTTP GET `/set_gpt_weights` or `/set_sovits_weights` | Weight hot-swap (conditional) |

### Key File Paths

| Path | Role |
|---|---|
| `/opt/gpt-sovits/custom_weights/best_voice_profile.json` | Runtime voice profile (overridable) |
| `/opt/raphael-multimodal/tts/kokoro/raphael_dsp.json` | DSP post-processing config |
| `/opt/raphael-tts-dataset/train_sage/wavs/sage_0026_trim.wav` | Reference audio for voice cloning |

The service is designed to be resilient: missing profile files fall back to defaults, weight sync failures return a clean 502, and empty text input is rejected early with a 400 — ensuring the backend is never hit with garbage requests.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 11:39 AM EST.*
