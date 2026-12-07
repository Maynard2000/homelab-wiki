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

Before each synthesis request, the adapter checks whether the GPT or SoVITS model weights referenced in the profile have changed since the last load. It maintains an in-memory dict `_loaded_weights` tracking the currently active paths. If a new path is detected and the file exists on disk, it issues an HTTP GET to the GPT-SoVITS backend at `/set_gpt_weights?weights_path=…` or `/set_sovits_weights?weights_path=…` with a 30-second timeout. This lets you hot-swap voice models without restarting either service.

### Cadence Normalizer (`normalize_sage_cadence`)

A regex-based text cleaner that does two things:

1. **Collapses whitespace** — multiple spaces, tabs, and newlines are squeezed into single spaces.
2. **Rewrites sentence-opening labels** — if the text starts with a word like *Notice*, *Confirmed*, *Warning*, *Affirmative*, etc., followed by a period and space, the period is replaced with a comma. This produces a more natural spoken cadence (e.g., `"Confirmed. Running diagnostics."` → `"Confirmed, running diagnostics."`).

### Synthesis Endpoint (`POST /v1/audio/speech`)

The main workhorse. Accepts a `SpeechRequest` Pydantic model:

| Field | Type | Default | Notes |
|---|---|---|---|
| `input` | `str` | required | The text to speak |
| `voice` | `str` | `"great_sage"` | Voice identifier (currently only one profile) |
| `response_format` | `str` | `"wav"` | Output audio format |
| `speed` | `float \| None` | `None` | Overrides profile `speed_factor` if set |
| `stream` | `bool` | `True` | Whether to stream audio chunks |

The request flow is:

1. Normalize the input text via `normalize_sage_cadence`.
2. Load the voice profile.
3. Sync backend weights if they changed.
4. Build a JSON payload for the GPT-SoVITS `/tts` endpoint, including `text`, `ref_audio_path`, `prompt_text`, sampling parameters, `speed_factor`, `text_split_method: "cut1"`, `batch_size: 2`, `parallel_infer: True`, and `media_type: "wav"`.
5. If streaming is requested (and the voice is not `"great_sage_dsp"`), set `streaming_mode: True` in the payload and return a `StreamingResponse` that reads 4096-byte chunks from the backend via `_stream_backend_chunks`.
6. Otherwise, return the full response as a `Response` with the WAV body.

### Health Endpoint (`GET /health`)

Returns a JSON status object reporting the node name (`orin-nano`), engine (`gpt-sovits-v2-streaming`), active voice, reference audio filename, and which GPT/SoVITS weight files are loaded (or `"default"` if using backend built-ins).

### Streaming Helper (`_stream_backend_chunks`)

A generator that opens an HTTP connection to the backend, sends the JSON payload, and yields 4096-byte chunks as they arrive. Timeout is set to 90 seconds to accommodate long synthesis requests.

---

## How It Is Deployed and Wired Together

### Deployment

The Ansible playbook `deploy_tts.yml` targets `pi4-worker-01`. It uses a `raw` task (no Python dependency on the target) that escalates via `doas` or `sudo`, sets the system clock, and writes the server script to disk. The playbook also deploys a **Piper TTS server** (`/opt/piper/server.py`) using ONNX Runtime as a secondary/fallback synthesis engine with the `en_US-amy-medium` voice model.

### Network Topology

```
Client (OpenAI-compatible)
  │
  │  POST /v1/audio/speech
  ▼
TTS Adapter (FastAPI, Orin Nano)
  │
  │  HTTP POST /tts  (JSON payload)
  │  or GET /set_gpt_weights, /set_sovits_weights
  ▼
GPT-SoVITS v2 Backend (127.0.0.1:9880)
```

The adapter communicates with the GPT-SoVITS backend over plain HTTP on localhost (default port `9880`). Both `SOVITS_HOST` and `SOVITS_PORT` are configurable via environment variables, so the backend can be relocated to another node if needed.

### Data Flow Summary

| Step | Direction | Protocol | Purpose |
|---|---|---|---|
| 1 | Client → Adapter | HTTP POST | Submit text for synthesis |
| 2 | Adapter → Backend | HTTP GET | Hot-swap weights if changed |
| 3 | Adapter → Backend | HTTP POST `/tts` | Request audio generation |
| 4 | Backend → Adapter | HTTP chunked response | Stream or return WAV audio |
| 5 | Adapter → Client | HTTP response | Deliver audio (streamed or buffered) |

The adapter adds no GPU inference itself — it is purely a control-plane and normalization layer that makes the GPT-SoVITS backend consumable by any OpenAI TTS client without modification.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 02:18 PM EST.*
