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

Before each synthesis request, the adapter checks whether the GPT or SoVITS model weights referenced in the profile have changed since the last request. If a new weight path is detected and the file exists on disk, it calls the GPT-SoVITS backend's `/set_gpt_weights` or `/set_sovits_weights` HTTP endpoints to hot-swap the model. This means you can change the voice model on disk and the adapter will pick it up on the next request without restarting anything. A module-level `_loaded_weights` dict tracks what's currently loaded to avoid redundant swaps.

### Cadence Normalizer (`normalize_sage_cadence`)

A lightweight regex pass that:

1. Collapses all whitespace runs into single spaces.
2. Rewrites leading status words (`Notice`, `Answer`, `Confirmed`, `Report`, `Warning`, etc.) from `Word. text` to `Word, text` — giving the synthesized speech a smoother, more natural pause after the status prefix.

This runs on every request before the text is sent to the backend.

### Synthesis Endpoint (`POST /v1/audio/speech`)

The main workhorse. It accepts a `SpeechRequest` Pydantic model:

| Field | Type | Default | Notes |
|---|---|---|---|
| `input` | `str` | — | The text to speak |
| `voice` | `str` | `"great_sage"` | Voice selector (currently only one profile) |
| `response_format` | `str` | `"wav"` | Output format |
| `speed` | `float \| None` | `None` | Overrides profile `speed_factor` if set |
| `stream` | `bool` | `True` | Enables chunked streaming response |

The handler builds a JSON payload for the GPT-SoVITS `/tts` endpoint including `text`, `ref_audio_path`, `prompt_text`, sampling parameters, `text_split_method: "cut1"`, `batch_size: 2`, `parallel_infer: True`, and `media_type: "wav"`. Streaming is enabled when `req.stream` is true **and** the voice is not `"great_sage_dsp"` (a special non-streaming DSP variant). The backend response is either returned as a full `Response` or streamed in 4096-byte chunks via `_stream_backend_chunks`.

### Health Endpoint (`GET /health`)

Returns a JSON status blob including the node name (`orin-nano`), engine identifier (`gpt-sovits-v2-streaming`), active voice, and the basenames of the currently configured reference audio and model weights. Useful for uptime monitoring and quick diagnostics.

---

## How It Is Deployed and Wired Together

### Deployment

The Ansible playbook `deploy_tts.yml` targets `pi4-worker-01` and uses a `raw` task with privilege escalation (`doas` or `sudo`) to write service files and restart the process. The playbook also sets the system clock (`date -u -s`) as part of its routine, ensuring timestamp consistency across the homelab.

### Network Topology

```
Client ──HTTP──▶ TTS Adapter (FastAPI, Orin Nano)
                      │
                      ├──▶ GPT-SoVITS v2 backend (127.0.0.1:9880)
                      │       ├── /tts          (synthesis)
                      │       ├── /set_gpt_weights
                      │       └── /set_sovits_weights
                      │
                      └──▶ Reads from disk:
                            • best_voice_profile.json
                            • raphael_dsp.json
                            • sage_0026_trim.wav
```

The adapter communicates with the GPT-SoVITS backend over plain HTTP on localhost (port 9880 by default, configurable via `SOVITS_HOST` / `SOVITS_PORT` environment variables). All backend calls use `urllib.request` with a 30-second timeout for weight swaps and a 90-second timeout for synthesis.

### Data Flow (Single Request)

1. Client POSTs to `/v1/audio/speech` with text and optional parameters.
2. `normalize_sage_cadence` cleans the input text.
3. `load_voice_profile` reads the JSON profile (or falls back to defaults).
4. `sync_backend_weights` hot-swaps models if paths changed.
5. A JSON payload is constructed and sent to `http://127.0.0.1:9880/tts`.
6. The backend's WAV response is either buffered and returned whole, or streamed back to the client in 4 KB chunks via `StreamingResponse`.

### Key Design Decisions

- **No restart required for model changes** — weight hot-swap via HTTP means you can train a new checkpoint, point the profile at it, and the next request uses it immediately.
- **Graceful degradation** — missing profile files, malformed JSON, or backend weight-sync failures produce HTTP error codes (400, 502) rather than crashes.
- **Streaming by default** — `stream: True` is the default, reducing time-to-first-audio for long texts. The DSP voice variant is the exception, using non-streaming mode for post-processing compatibility.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 02:59 AM EST.*
