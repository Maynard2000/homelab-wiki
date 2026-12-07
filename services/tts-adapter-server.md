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

Before each synthesis request, the adapter checks whether the GPT or SoVITS model weights referenced in the profile have changed since the last request. If a new weight path is detected and the file exists on disk, it calls the GPT-SoVITS backend's `/set_gpt_weights` or `/set_sovits_weights` HTTP endpoints to hot-swap the model. This means you can change the active voice model at runtime by editing the profile JSON — no restart required. A module-level `_loaded_weights` dict tracks what's currently loaded so redundant swaps are skipped.

### Cadence Normalizer (`normalize_sage_cadence`)

A lightweight regex pass that:

1. Collapses all whitespace runs into single spaces.
2. Rewrites leading status words (`Notice`, `Answer`, `Confirmed`, `Report`, `Warning`, etc.) from `Word. text` to `Word, text` — giving the synthesized output a smoother, more natural pause pattern.

Empty input after normalization triggers a `400` error.

### Synthesis Endpoint (`POST /v1/audio/speech`)

The main request handler. It accepts a `SpeechRequest` Pydantic model:

| Field | Type | Default | Notes |
|---|---|---|---|
| `input` | `str` | — | Text to synthesize |
| `voice` | `str` | `"great_sage"` | Voice identifier |
| `response_format` | `str` | `"wav"` | Output container |
| `speed` | `float \| None` | `None` | Overrides profile `speed_factor` if set |
| `stream` | `bool` | `True` | Enable streaming mode |

The handler builds a JSON payload for the GPT-SoVITS `/tts` endpoint with fields including `text`, `text_lang`, `ref_audio_path`, `prompt_text`, sampling parameters, `text_split_method: "cut1"`, `batch_size: 2`, `parallel_infer: True`, and `media_type: "wav"`. Streaming is enabled when `req.stream` is true **and** the voice is not `"great_sage_dsp"` (a special non-streaming DSP variant).

For streaming responses, `_stream_backend_chunks` opens the backend connection and yields 4096-byte chunks back to the client. For non-streaming, the full response is buffered and returned as a single `Response`.

### Health Endpoint (`GET /health`)

Returns a JSON status object reporting the node name (`orin-nano`), engine (`gpt-sovits-v2-streaming`), active voice, reference audio filename, and current GPT/SoVITS weight basenames. Useful for uptime monitoring and confirming which model is loaded.

---

## How It Is Deployed and Wired Together

### Deployment via Ansible

The playbook `deploy_tts.yml` targets the `pi4-worker-01` host. It uses a `raw` task with privilege escalation (`doas` or `sudo`) to write server files directly to disk and restart the service. The playbook also sets the system clock to a fixed date (`2026-12-03 01:57:24`) as part of its deployment routine.

### Network Topology

```
Client ──HTTP──▶ TTS Adapter (FastAPI, Orin Nano)
                      │
                      │  HTTP POST /tts
                      ▼
               GPT-SoVITS v2 Backend
               (127.0.0.1:9880)
```

- The adapter listens on a configurable port (served by FastAPI/uvicorn).
- It communicates with the GPT-SoVITS backend over **localhost HTTP** on port **9880** (configurable via `SOVITS_HOST` and `SOVITS_PORT` environment variables).
- Weight hot-swap calls go to `/set_gpt_weights?weights_path=...` and `/set_sovits_weights?weights_path=...` on the same backend.
- The streaming path uses a 90-second timeout; weight sync uses a 30-second timeout.

### Data Flow Summary

1. **Client** sends `POST /v1/audio/speech` with text and optional parameters.
2. **Adapter** normalizes the text cadence, loads the voice profile from disk, and syncs weights if they've changed.
3. **Adapter** constructs a JSON payload and forwards it to the GPT-SoVITS `/tts` endpoint.
4. **Backend** synthesizes audio and returns WAV data (streamed or buffered).
5. **Adapter** relays the audio back to the client as a `StreamingResponse` or `Response`.

### Key File Paths

| Path | Role |
|---|---|
| `/opt/gpt-sovits/custom_weights/best_voice_profile.json` | Runtime voice profile (editable) |
| `/opt/raphael-multimodal/tts/kokoro/raphael_dsp.json` | DSP post-processing config |
| `/opt/raphael-tts-dataset/train_sage/wavs/sage_0026_trim.wav` | Reference audio for voice cloning |
| `/opt/piper/server.py` | Legacy Piper TTS server (deployed alongside) |

The adapter is designed to be resilient: missing profile files, weight sync failures, and empty inputs are all handled gracefully with appropriate HTTP error codes rather than crashes.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 08:22 PM EST.*
