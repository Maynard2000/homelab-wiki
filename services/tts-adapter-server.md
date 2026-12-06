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

Before each synthesis request, the adapter checks whether the GPT or SoVITS model weights referenced in the profile have changed since the last request. If a new weight path is detected and the file exists on disk, it calls the GPT-SoVITS backend's `/set_gpt_weights` or `/set_sovits_weights` HTTP endpoints to hot-swap the model. This means you can change the active voice model on disk and update the profile JSON without restarting either service. A module-level dictionary `_loaded_weights` tracks what is currently loaded so redundant swaps are skipped.

### Cadence Normalizer (`normalize_sage_cadence`)

A lightweight regex pass that cleans up incoming text before synthesis. It collapses whitespace and rewrites leading "announcement" words (e.g., *Notice*, *Confirmed*, *Warning*) from `Word. rest…` to `Word, rest…` so the TTS model produces a more natural conversational pause rather than a hard stop.

### Synthesis Endpoint (`/v1/audio/speech`)

The main POST handler. It accepts a `SpeechRequest` Pydantic model:

| Field | Type | Default | Notes |
|---|---|---|---|
| `input` | `str` | *(required)* | Text to synthesize |
| `voice` | `str` | `"great_sage"` | Voice identifier |
| `response_format` | `str` | `"wav"` | Output container |
| `speed` | `float \| None` | `None` | Overrides profile speed if set |
| `stream` | `bool` | `True` | Enable chunked streaming |

The handler normalizes the text, loads the profile, syncs weights, then builds a JSON payload for the GPT-SoVITS backend at `http://{BACKEND_HOST}:{BACKEND_PORT}/tts`. The payload includes all sampling parameters, the reference audio path, and a `streaming_mode` flag. Streaming is enabled unless the voice is explicitly `"great_sage_dsp"` (which uses a separate DSP pipeline). If streaming is on, the response is returned as a `StreamingResponse` that reads 4096-byte chunks from the backend via `_stream_backend_chunks`. Otherwise, the full WAV is buffered and returned as a single `Response`.

### Health Endpoint (`/health`)

A GET endpoint returning a JSON status blob with the node name, engine version, active voice, reference audio filename, and current GPT/SoVITS weight filenames. Useful for monitoring and readiness probes.

---

## How It Is Deployed and Wired Together

### Deployment

The Ansible playbook `deploy_tts.yml` targets `pi4-worker-01`. It uses a `raw` task with privilege escalation (`doas` or `sudo`) to write service files and restart the process. The playbook also sets the system clock to a fixed date (`2026-12-03 01:57:24`) as part of the deployment script — likely a reproducibility measure for the voice model's deterministic behavior.

### Network Topology

```
Client (OpenAI-compatible)
  │
  │  POST /v1/audio/speech
  ▼
TTS Adapter (FastAPI, Orin Nano)
  │
  │  POST /tts  (JSON payload)
  │  GET  /set_gpt_weights?weights_path=…
  │  GET  /set_sovits_weights?weights_path=…
  ▼
GPT-SoVITS v2 Backend (127.0.0.1:9880)
```

All communication between the adapter and the GPT-SoVITS backend is plain HTTP on localhost. The adapter uses `urllib.request` with a 90-second timeout for synthesis and a 30-second timeout for weight swaps.

### Data Flow (Single Request)

1. Client sends `POST /v1/audio/speech` with text and optional parameters.
2. Adapter normalizes cadence, loads voice profile from disk, syncs weights if changed.
3. Adapter constructs a JSON payload with all synthesis parameters and POSTs it to the backend's `/tts` endpoint.
4. If streaming: backend response is chunked (4096 bytes) and forwarded as a `StreamingResponse`. If not streaming: full response is buffered and returned as a WAV `Response`.
5. Client receives audio.

### Key File Paths on Disk

| Path | Role |
|---|---|
| `/opt/gpt-sovits/custom_weights/best_voice_profile.json` | Active voice profile (hot-reloadable) |
| `/opt/raphael-multimodal/tts/kokoro/raphael_dsp.json` | DSP post-processing config |
| `/opt/raphael-tts-dataset/train_sage/wavs/sage_0026_trim.wav` | Reference audio for voice cloning |
| `/opt/piper/server.py` | Secondary TTS server (Piper/onnxruntime) deployed alongside |

The adapter is designed to be stateless between requests except for the in-memory `_loaded_weights` dict, which prevents redundant weight-swap calls. All persistent state lives in the JSON profile and the weight files on disk.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 21:08 UTC.*
