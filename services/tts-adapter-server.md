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

Before each synthesis request, the adapter checks whether the GPT or SoVITS model weights referenced in the profile have changed since the last request. If a new weight path is detected and the file exists on disk, it calls the GPT-SoVITS backend's `/set_gpt_weights` or `/set_sovits_weights` HTTP endpoints to hot-swap the model. This means you can change the active voice model on disk and update the profile JSON without restarting either service. A module-level `_loaded_weights` dict tracks what is currently loaded so redundant swaps are skipped.

### Cadence Normalizer (`normalize_sage_cadence`)

A lightweight regex pass that cleans up incoming text before synthesis. It collapses whitespace and rewrites leading "announcement" words (e.g., *Notice*, *Confirmed*, *Warning*) from a period-separated prefix to a comma-separated one, producing more natural prosody. For example, `"Notice. The herb is ready."` becomes `"Notice, The herb is ready."`

### Synthesis Endpoint (`/v1/audio/speech`)

The main POST handler. It accepts a `SpeechRequest` Pydantic model with these fields:

| Field | Type | Default | Notes |
|---|---|---|---|
| `input` | `str` | — | The text to synthesize |
| `voice` | `str` | `"great_sage"` | Voice identifier |
| `response_format` | `str` | `"wav"` | Output container format |
| `speed` | `float \| None` | `None` | Overrides profile `speed_factor` if set |
| `stream` | `bool` | `True` | Enables chunked streaming response |

The handler normalizes the text, loads the profile, syncs weights, then builds a JSON payload and forwards it to the GPT-SoVITS backend at `http://{BACKEND_HOST}:{BACKEND_PORT}/tts`. The payload includes all synthesis parameters (`top_k`, `top_p`, `temperature`, `speed_factor`, `text_split_method: "cut1"`, `batch_size: 2`, `parallel_infer: true`, `media_type: "wav"`). Streaming is enabled unless the voice is `"great_sage_dsp"` or the client explicitly requests non-streaming.

### Streaming Proxy (`_stream_backend_chunks`)

When streaming is active, the adapter opens a connection to the backend, reads 4096-byte chunks in a loop, and yields them as a `StreamingResponse`. This gives the client audio data incrementally rather than waiting for the full clip.

### Health Endpoint (`/health`)

A GET endpoint returning a JSON status object with the node name, engine version, active voice, reference audio filename, and current GPT/SoVITS weight filenames (or `"default"` if unset). Useful for monitoring and readiness probes.

---

## How It Is Deployed and Wired Together

### Deployment

The Ansible playbook `deploy_tts.yml` targets `pi4-worker-01` and runs a raw shell task (using `doas` or `sudo`) that writes the server script to disk and restarts the service. The playbook also sets a fixed system date during deployment to ensure timestamp consistency.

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
                            • sage_0026_trim.wav
                            • raphael_dsp.json
```

The adapter and GPT-SoVITS backend run on the same host (localhost communication), minimizing latency. The adapter listens on its own port (served by FastAPI/uvicorn) and is the only externally-facing component.

### Data Flow (Single Request)

1. Client POSTs to `/v1/audio/speech` with text and optional parameters.
2. `normalize_sage_cadence` cleans the text.
3. `load_voice_profile` reads the JSON profile (or falls back to defaults).
4. `sync_backend_weights` hot-swaps model weights if they changed.
5. A JSON payload is constructed with all synthesis parameters.
6. The payload is sent to `http://127.0.0.1:9880/tts`.
7. If streaming: chunks are yielded back to the client as they arrive. If not: the full response is buffered and returned as a single `Response`.

### Environment Variables

| Variable | Default | Purpose |
|---|---|---|
| `SOVITS_HOST` | `127.0.0.1` | GPT-SoVITS backend hostname |
| `SOVITS_PORT` | `9880` | GPT-SoVITS backend port |

These allow the backend to run on a different host or port without code changes.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 10:29 PM EST.*
