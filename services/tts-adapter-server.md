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

Before each synthesis request, the adapter checks whether the GPT or SoVITS model weights referenced in the profile have changed since the last request. If a new weight path is detected and the file exists on disk, it calls the GPT-SoVITS backend's `/set_gpt_weights` or `/set_sovits_weights` HTTP endpoints to hot-swap the model. This means you can change voices or fine-tuned checkpoints at runtime by simply editing the profile JSON — no restart required.

### Text Cadence Normalizer (`normalize_sage_cadence`)

A regex-based post-processor that shapes the "Great Sage" speaking style. It collapses whitespace and converts leading status words like `Notice.` or `Confirmed.` into comma-separated forms (`Notice, …`), producing a smoother, more natural delivery cadence.

### Synthesis Endpoint (`POST /v1/audio/speech`)

The main API. It accepts a `SpeechRequest` with these fields:

| Field | Type | Default | Notes |
|---|---|---|---|
| `input` | `str` | required | Text to synthesize |
| `voice` | `str` | `"great_sage"` | Voice identifier |
| `response_format` | `str` | `"wav"` | Output format |
| `speed` | `float \| None` | `None` | Overrides profile speed if set |
| `stream` | `bool` | `True` | Enable chunked streaming |

**Request flow:**

1. Normalize the input text via `normalize_sage_cadence`.
2. Load the current voice profile.
3. Sync any changed model weights to the GPT-SoVITS backend.
4. Build a JSON payload containing the text, reference audio path, prompt text, and all sampling parameters.
5. POST the payload to `http://{BACKEND_HOST}:{BACKEND_PORT}/tts`.
6. If streaming is requested (and the voice is not `great_sage_dsp`), return a `StreamingResponse` that reads 4096-byte chunks from the backend. Otherwise, return the full WAV response.

### Health Endpoint (`GET /health`)

Returns a JSON status object including the node name (`orin-nano`), engine version, active voice, reference audio filename, and current GPT/SoVITS weight filenames. Useful for monitoring and readiness checks.

---

## How It Is Deployed and Wired Together

### Deployment

The Ansible playbook `deploy_tts.yml` targets `pi4-worker-01` and performs a raw shell deployment. It writes the server script to `/opt/piper/server.py` (note: the playbook also references a Piper ONNX model path, suggesting a secondary or legacy TTS path coexists on the same worker). The playbook uses `doas` or `sudo` for privilege escalation and sets the system clock before deploying.

### Network Topology

```
Client (OpenAI-compatible)
  │
  ▼  POST /v1/audio/speech
TTS Adapter (FastAPI, Orin Nano)
  │  port: configurable (uvicorn default 8000)
  │
  ▼  POST /tts  (JSON payload)
GPT-SoVITS Backend
  │  127.0.0.1:9880 (localhost)
  │
  ▼  WAV audio (streamed or full)
Client receives audio
```

The adapter and GPT-SoVITS backend run on the **same machine** (localhost), communicating over HTTP on port **9880**. The adapter itself is exposed to the network for client requests.

### Data Flow Summary

1. **Config layer**: Profile JSON → `load_voice_profile()` → merged dict used for every request.
2. **Weight layer**: Profile weight paths → `sync_backend_weights()` → backend hot-swap via query-param HTTP calls.
3. **Synthesis layer**: Client text → cadence normalization → payload construction → backend `/tts` call → chunked or full WAV response back to client.

The streaming path uses a 90-second timeout and reads in 4 KB chunks, providing low-latency first-byte delivery for real-time voice applications.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 11:14 UTC.*
