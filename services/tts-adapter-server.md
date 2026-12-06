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
2. Rewrites leading "announcement" prefixes (e.g., `Notice.`, `Confirmed.`, `Warning.`) from a period+space to a comma+space, producing a more natural spoken cadence.

This runs on every incoming request before the text is forwarded to the backend.

### Synthesis Endpoint (`/v1/audio/speech`)

The main POST handler. It accepts a `SpeechRequest` Pydantic model:

| Field | Type | Default | Notes |
|---|---|---|---|
| `input` | `str` | *(required)* | Text to synthesize |
| `voice` | `str` | `"great_sage"` | Voice identifier |
| `response_format` | `str` | `"wav"` | Output container |
| `speed` | `float \| None` | `None` | Overrides profile `speed_factor` if set |
| `stream` | `bool` | `True` | Enable streaming mode |

The handler normalizes the text, loads the profile, syncs weights, then builds a JSON payload for the GPT-SoVITS `/tts` endpoint. Streaming is enabled when `req.stream` is true **and** the voice is not `"great_sage_dsp"` (a special DSP-processed voice that requires full-buffer output). The payload includes `text_split_method: "cut1"`, `batch_size: 2`, `parallel_infer: True`, and `media_type: "wav"`.

For streaming responses, the adapter calls `_stream_backend_chunks`, which opens a connection to the backend and yields 4096-byte chunks as they arrive, wrapping them in a `StreamingResponse`. For non-streaming, it reads the full response body and returns it as a `Response`.

### Health Endpoint (`/health`)

A GET endpoint returning a JSON status object with the node name (`orin-nano`), engine identifier (`gpt-sovits-v2-streaming`), active voice, reference audio filename, and current GPT/SoVITS weight basenames. Useful for monitoring and readiness probes.

---

## How It Is Deployed and Wired Together

### Deployment

The Ansible playbook `deploy_tts.yml` targets the `pi4-worker-01` host. It uses a `raw` task (no Python dependency on the target) that escalates via `doas` or `sudo`, sets the system clock, and writes service files to disk. The playbook is idempotent in the sense that it overwrites the server script each run, ensuring the latest version is always in place.

### Network Topology

```
Client ──HTTP──▶ TTS Adapter (FastAPI, Orin Nano)
                      │
                      ├── /health          (status probe)
                      ├── /v1/audio/speech (synthesis)
                      │
                      ▼
               GPT-SoVITS v2 Backend
               (127.0.0.1:9880)
               ├── /tts                   (synthesis)
               ├── /set_gpt_weights       (hot-swap GPT model)
               └── /set_sovits_weights   (hot-swap SoVITS model)
```

The adapter and backend communicate over plain HTTP on localhost. The adapter uses `urllib.request` for all outbound calls — no async HTTP client is needed because FastAPI handles concurrency at the ASGI level.

### Data Flow (Single Request)

1. Client POSTs to `/v1/audio/speech` with text and optional parameters.
2. `normalize_sage_cadence` cleans the text.
3. `load_voice_profile` reads the JSON profile (or falls back to defaults).
4. `sync_backend_weights` hot-swaps models if the profile references new weight files.
5. A JSON payload is constructed with all synthesis parameters (text, reference audio, sampling knobs, speed, streaming flag).
6. The payload is sent to `http://{BACKEND_HOST}:{BACKEND_PORT}/tts`.
7. If streaming: chunks are yielded back to the client as they arrive (4 KB chunks, 90-second timeout). If not: the full WAV body is returned in one shot.

### Key Ports and Paths

| Item | Value |
|---|---|
| Adapter listens on | FastAPI default (configured at runtime) |
| Backend address | `127.0.0.1:9880` (env-overridable via `SOVITS_HOST` / `SOVITS_PORT`) |
| Profile path | `/opt/gpt-sovits/custom_weights/best_voice_profile.json` |
| DSP config path | `/opt/raphael-multimodal/tts/kokoro/raphael_dsp.json` |
| Reference audio | `/opt/raphael-tts-dataset/train_sage/wavs/sage_0026_trim.wav` |
| Weight sync timeout | 30 seconds |
| Synthesis timeout | 90 seconds |

### Environment Variables

| Variable | Default | Purpose |
|---|---|---|
| `SOVITS_HOST` | `127.0.0.1` | GPT-SoVITS backend hostname |
| `SOVITS_PORT` | `9880` | GPT-SoVITS backend port |

No other environment configuration is required. All other settings are baked into the profile JSON or hardcoded defaults.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 17:05 UTC.*
