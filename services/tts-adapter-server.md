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

Before each synthesis request, the adapter checks whether the GPT or SoVITS model weights referenced in the profile have changed since the last request. If a new weight path is detected and the file exists on disk, it calls the GPT-SoVITS backend's `/set_gpt_weights` or `/set_sovits_weights` HTTP endpoints to hot-swap the model. This means you can update model weights on disk without restarting either service — the adapter picks up the change on the next call. A module-level dictionary `_loaded_weights` tracks what's currently loaded to avoid redundant swaps.

### Cadence Normalizer (`normalize_sage_cadence`)

A lightweight regex pass that cleans up incoming text before synthesis. It collapses whitespace and rewrites leading keywords like "Notice." or "Confirmed." into a comma-separated form ("Notice, …") to produce more natural speech cadence. This ensures the voice character stays consistent regardless of how the upstream LLM formats its output.

### Synthesis Endpoint (`/v1/audio/speech`)

The main POST handler. It accepts a `SpeechRequest` (Pydantic model) with fields:

| Field | Type | Default | Notes |
|---|---|---|---|
| `input` | `str` | required | Text to synthesize |
| `voice` | `str` | `"great_sage"` | Voice profile selector |
| `response_format` | `str` | `"wav"` | Output format |
| `speed` | `float \| None` | `None` | Overrides profile speed if set |
| `stream` | `bool` | `True` | Enable streaming response |

The handler normalizes the text, loads the profile, syncs weights, then builds a JSON payload for the GPT-SoVITS backend at `http://{BACKEND_HOST}:{BACKEND_PORT}/tts`. The payload includes all synthesis parameters (`top_k`, `top_p`, `temperature`, `speed_factor`, `text_split_method: "cut1"`, `batch_size: 2`, `parallel_infer: True`). Streaming is enabled unless the voice is `"great_sage_dsp"` — in that case, a full response is returned at once.

### Streaming Proxy (`_stream_backend_chunks`)

When streaming is active, the adapter opens a connection to the backend and yields 4096-byte chunks as they arrive, wrapping them in a `StreamingResponse`. This gives the client audio data with minimal latency rather than waiting for full synthesis.

### Health Endpoint (`/health`)

A GET endpoint returning a JSON status object with the node name, engine version, active voice, reference audio filename, and current weight filenames. Useful for monitoring and readiness probes.

---

## How It Is Deployed and Wired Together

### Deployment

The Ansible playbook `deploy_tts.yml` targets `pi4-worker-01` and uses a raw shell task with privilege escalation (`doas` or `sudo`). It writes the server script to disk and restarts the service. The playbook also sets the system clock (`date -u -s`) as part of its execution block.

### Network Topology

```
Client (OpenAI-compatible)
  │  POST /v1/audio/speech
  ▼
TTS Adapter (FastAPI, Orin Nano)
  │  POST /tts  (JSON payload)
  ▼
GPT-SoVITS v2 Backend (127.0.0.1:9880)
  │  returns WAV audio (streamed or full)
  ▼
TTS Adapter → Client response
```

The adapter communicates with the backend over plain HTTP on localhost (port 9880 by default, configurable via `SOVITS_HOST` and `SOVITS_PORT` environment variables). Weight synchronization uses query-string parameters (`?weights_path=...`) on dedicated backend endpoints.

### Data Flow Summary

1. **Request arrives** → text is normalized via regex.
2. **Profile loaded** → JSON file merged over defaults.
3. **Weights synced** → if changed, hot-swap via backend HTTP calls.
4. **Payload built** → all synthesis params assembled into JSON.
5. **Backend called** → either streamed (chunked response) or buffered.
6. **Audio returned** → WAV bytes sent back to the client.

The service is designed to be resilient: missing profile files, weight sync failures (returning 502), and empty input (returning 400) are all handled gracefully without crashing the process.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 05:06 AM EST.*
