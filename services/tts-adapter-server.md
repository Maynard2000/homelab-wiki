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
2. Rewrites leading status words (e.g., "Notice.", "Confirmed.", "Warning.") into a comma-separated form ("Notice, …") so the TTS model delivers them with a natural pause rather than a hard stop.

This ensures the synthesized speech matches the cadence of the reference audio clip.

### Synthesis Endpoint (`POST /v1/audio/speech`)

The main request handler. It accepts a `SpeechRequest` Pydantic model:

| Field | Type | Default | Notes |
|---|---|---|---|
| `input` | `str` | *(required)* | Text to synthesize |
| `voice` | `str` | `"great_sage"` | Voice identifier |
| `response_format` | `str` | `"wav"` | Output format |
| `speed` | `float \| None` | `None` | Overrides profile speed if set |
| `stream` | `bool` | `True` | Enable streaming response |

The handler flow is:

1. **Normalize** the input text via `normalize_sage_cadence`.
2. **Load** the voice profile.
3. **Sync weights** — hot-swap GPT/SoVITS models if the profile changed.
4. **Build payload** — constructs a JSON body with all synthesis parameters (`text`, `ref_audio_path`, `prompt_text`, sampling knobs, `speed_factor`, `batch_size: 2`, `parallel_infer: true`, `text_split_method: "cut1"`, `media_type: "wav"`).
5. **Dispatch** — sends the payload to `http://{BACKEND_HOST}:{BACKEND_PORT}/tts`. If streaming is requested (and the voice is not `"great_sage_dsp"`), it uses `_stream_backend_chunks` to read 4096-byte chunks from the backend and yield them as a `StreamingResponse`. Otherwise it returns a single `Response` with the full WAV body.

### Health Endpoint (`GET /health`)

Returns a JSON status object reporting the node name (`orin-nano`), engine (`gpt-sovits-v2-streaming`), active voice, reference audio filename, and current GPT/SoVITS weight filenames. Useful for uptime monitoring and quick verification that the service is alive and which model is loaded.

---

## How It Is Deployed and Wired Together

### Deployment

The service is deployed via the Ansible playbook **`deploy_tts.yml`**, which targets the `pi4-worker-01` host. The playbook uses privilege escalation (`doas` or `sudo`) to write files and restart services on the target node.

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

The adapter communicates with the GPT-SoVITS backend over plain HTTP on the loopback interface (configurable via `SOVITS_HOST` and `SOVITS_PORT` environment variables). All weight-sync calls use a 30-second timeout; synthesis calls use a 90-second timeout to accommodate long text inputs.

### Data Flow Summary

| Step | Direction | Protocol | Purpose |
|---|---|---|---|
| 1 | Client → Adapter | HTTP POST `/v1/audio/speech` | Submit text for synthesis |
| 2 | Adapter → Backend | HTTP GET `/set_gpt_weights` / `/set_sovits_weights` | Hot-swap model weights if changed |
| 3 | Adapter → Backend | HTTP POST `/tts` | Send synthesis payload |
| 4 | Backend → Adapter | HTTP chunked response (WAV) | Receive synthesized audio |
| 5 | Adapter → Client | HTTP response (WAV or streaming) | Deliver audio to caller |

### Key File Paths on Disk

| Path | Role |
|---|---|
| `/opt/gpt-sovits/custom_weights/best_voice_profile.json` | Runtime voice profile (editable without restart) |
| `/opt/raphael-multimodal/tts/kokoro/raphael_dsp.json` | DSP post-processing config |
| `/opt/raphael-tts-dataset/train_sage/wavs/sage_0026_trim.wav` | Reference audio for voice cloning |
| `/opt/piper/server.py` | Alternate Piper TTS server (deployed alongside in `deploy_tts.yml`) |

The adapter is designed as a stateless, sidecar-style service: it holds no database, no queue, and no persistent state beyond the in-memory `_loaded_weights` tracking dict. All durable configuration lives in the JSON profile file, making it straightforward to version-control voice tuning changes and roll them out via Ansible.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 12:52 AM EST.*
