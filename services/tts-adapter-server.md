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
2. Rewrites leading "announcement" prefixes (e.g., `Notice.`, `Confirmed.`, `Warning.`) into comma-separated form (`Notice, …`) so the TTS model produces a natural pause rather than a hard stop.

This keeps the synthesized speech sounding like the Great Sage character rather than a robotic readout.

### Synthesis Endpoint (`POST /v1/audio/speech`)

The main request handler. It accepts a `SpeechRequest` Pydantic model:

| Field | Type | Default | Notes |
|---|---|---|---|
| `input` | `str` | *(required)* | Text to synthesize |
| `voice` | `str` | `"great_sage"` | Voice identifier |
| `response_format` | `str` | `"wav"` | Output container |
| `speed` | `float \| None` | `None` | Overrides profile `speed_factor` if set |
| `stream` | `bool` | `True` | Enable chunked streaming |

Processing flow:

1. Normalize the input text via `normalize_sage_cadence`.
2. Load the voice profile.
3. Sync backend weights (hot-swap if changed).
4. Build a JSON payload for the GPT-SoVITS `/tts` endpoint, including `text`, `ref_audio_path`, `prompt_text`, sampling params, `speed_factor`, `text_split_method: "cut1"`, `batch_size: 2`, `parallel_infer: True`, and `media_type: "wav"`.
5. If `stream` is true **and** the voice is not `"great_sage_dsp"`, set `streaming_mode: True` in the payload and return a `StreamingResponse` that yields 4096-byte chunks read from the backend. Otherwise, buffer the full response and return it as a single `Response`.

### Health Endpoint (`GET /health`)

Returns a JSON status object reporting the node name (`orin-nano`), engine (`gpt-sovits-v2-streaming`), active voice, reference audio basename, and current GPT/SoVITS weight filenames. Useful for uptime monitoring and quick verification that the service is alive and which weights are loaded.

---

## How It Is Deployed and Wired Together

### Deployment

The Ansible playbook `deploy_tts.yml` targets the `pi4-worker-01` host. It uses a raw task with privilege escalation (`doas` or `sudo`) to write service files and restart the process. The playbook also sets the system clock to a fixed date (`2026-12-03 01:57:24`) to ensure deterministic behavior during deployment.

### Network Topology

```
Client ──HTTP──▶ TTS Adapter (FastAPI, Orin Nano)
                      │
                      ├──▶ GPT-SoVITS v2 backend (127.0.0.1:9880)
                      │       ├── /tts              (synthesis)
                      │       ├── /set_gpt_weights  (hot-swap GPT model)
                      │       └── /set_sovits_weights (hot-swap SoVITS model)
                      │
                      └──▶ Local filesystem
                            ├── /opt/gpt-sovits/custom_weights/best_voice_profile.json
                            ├── /opt/raphael-multimodal/tts/kokoro/raphael_dsp.json
                            └── /opt/raphael-tts-dataset/train_sage/wavs/sage_0026_trim.wav
```

The adapter communicates with the GPT-SoVITS backend over plain HTTP on localhost (port 9880). All weight paths and audio references are local filesystem paths — no remote storage or object store is involved.

### Data Flow (Single Request)

1. **Client** sends `POST /v1/audio/speech` with JSON body matching the `SpeechRequest` schema.
2. **Adapter** normalizes text, loads profile, syncs weights if needed.
3. **Adapter** constructs a JSON payload and POSTs it to `http://127.0.0.1:9880/tts`.
4. **GPT-SoVITS** synthesizes audio and returns WAV bytes (streamed or buffered).
5. **Adapter** relays the audio back to the client as either a `StreamingResponse` (chunked, 4096 bytes at a time) or a complete `Response`.

### Key Design Decisions

- **Streaming is conditional**: The `great_sage_dsp` voice variant explicitly disables streaming (`use_stream = False`), likely because the DSP post-processing pipeline requires the full audio buffer before applying effects.
- **No restart for model changes**: Weight hot-swapping via the backend's HTTP API means voice model updates are zero-downtime.
- **Graceful degradation**: Missing profile files, malformed JSON, and weight-sync failures are caught — the service returns a 502 only if weight sync explicitly fails, and falls back silently for profile issues.
- **Timeouts**: Backend weight-sync calls use a 30-second timeout; synthesis calls use 90 seconds, accommodating long text inputs.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 11:21 UTC.*
