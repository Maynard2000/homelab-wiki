# TTS Adapter Server

## Overview

The **TTS Adapter Server** is a FastAPI-based sidecar service running on the **Orin Nano** node. It acts as an intelligent intermediary between OpenAI-compatible speech API clients and a **GPT-SoVITS v2** voice-synthesis backend. The service exposes a `/v1/audio/speech` endpoint that mirrors the OpenAI TTS API shape, making it a drop-in replacement for any client that expects that interface. Its job is to normalize text cadence, manage voice-profile configuration, synchronize model weights on the backend, and proxy synthesis requests — with optional streaming support.

> **Note:** A legacy `raphael-tts` service previously ran on `pi4-worker-01`. It has been explicitly retired via the `migrate-raphael-voice.yml` playbook (stop + disable). The active TTS stack now lives entirely on the Orin Nano.

---

## What Is Installed and Configured

| Component | Detail |
|---|---|
| **Framework** | FastAPI (Python), Pydantic request models |
| **Backend Engine** | GPT-SoVITS v2 (streaming), `127.0.0.1:9880` |
| **Voice Profile** | `/opt/gpt-sovits/custom_weights/best_voice_profile.json` |
| **DSP Config** | `/opt/raphael-multimodal/tts/kokoro/raphael_dsp.json` |
| **Reference Audio** | `/opt/raphael-tts-dataset/train_sage/wavs/sage_0026_trim.wav` |
| **Deployment Target** | Orin Nano (via `deploy-orin-kokoro.yml`) |
| **Systemd Unit** | `raphael-tts` |
| **Key Python Deps** | `fastapi`, `pydantic`, `numpy`, `urllib`, `wave`, `io`, `re`, `json`, `os` |

---

## What Each Component Does

### Voice Profile Loader (`load_voice_profile`)

Reads a JSON file from disk and merges it over a hardcoded `DEFAULT_PROFILE`. The defaults define the **"Great Sage"** voice character:

| Parameter | Default Value | Purpose |
|---|---|---|
| `ref_audio_path` | `sage_0026_trim.wav` | Reference audio clip the model clones from |
| `prompt_text` | *"Confirmed, analysis complete…"* | Transcript matching the reference clip |
| `top_k` | `5` | Sampling breadth for token selection |
| `top_p` | `0.85` | Nucleus sampling threshold |
| `temperature` | `0.55` | Creativity/randomness control |
| `speed_factor` | `1.06` | Slight speed-up for natural cadence |

If the profile JSON exists on disk, its keys override the defaults. If it's missing or malformed, the service silently falls back to defaults — no crash.

### Cadence Normalizer (`normalize_sage_cadence`)

A regex-based text cleaner that:

- Collapses whitespace runs into single spaces.
- Rewrites leading status words (e.g., `Notice.`, `Confirmed.`) into comma-separated form (`Notice,`) so the TTS engine produces a natural pause instead of a hard stop.

This runs on every inbound request before synthesis.

### Weight Sync (`sync_backend_weights`)

Before each synthesis call, the adapter checks whether the GPT or SoVITS weight paths in the current profile have changed since the last request. If so, it issues HTTP calls to the GPT-SoVITS backend's `/set_gpt_weights` and `/set_sovits_weights` endpoints to hot-swap model weights — no restart required. A local `_loaded_weights` dict tracks what's currently loaded to avoid redundant calls.

### Synthesis Endpoint (`POST /v1/audio/speech`)

The main API surface. Accepts a `SpeechRequest` (Pydantic model) with fields:

- `input` — the text to speak
- `voice` — defaults to `"great_sage"`
- `response_format` — defaults to `"wav"`
- `speed` — optional override
- `stream` — defaults to `True`

The handler normalizes the text, syncs weights if needed, then proxies the request to the GPT-SoVITS backend at `SOVITS_HOST:SOVITS_PORT`. When streaming is enabled, it uses `_stream_backend_chunks` to yield 4 KB chunks from the backend response as a `StreamingResponse`, enabling low-latency audio playback.

### Health Endpoint (`GET /health`)

Returns a JSON status object including the node name (`orin-nano`), engine type (`gpt-sovits-v2-streaming`), active voice profile, and current weight filenames. Used by Ansible playbooks for post-deploy verification.

---

## How It Is Deployed and Wired Together

### Deployment Flow

The service is deployed via the **`deploy-orin-kokoro.yml`** Ansible playbook targeting the Orin Nano. The playbook:

1. Writes the server code to disk.
2. Restarts the `raphael-tts` systemd unit.
3. Polls `http://localhost:<tts_port>/health` (up to 5 retries, 1-second delay) until it returns HTTP 200.
4. Prints the health JSON for confirmation.

### Legacy Retirement

The **`migrate-raphael-voice.yml`** playbook explicitly targets `pi4-worker-01` to stop and disable the old `raphael-tts` service there, ensuring no stale TTS instance remains on the Pi worker.

### Data Flow

```
Client → POST /v1/audio/speech
  → normalize_sage_cadence(text)
  → load_voice_profile()
  → sync_backend_weights() → GPT-SoVITS backend (127.0.0.1:9880)
  → proxy request to backend
  → stream WAV chunks back to client
```

All communication between the adapter and the GPT-SoVITS backend is local (loopback), keeping latency minimal. The adapter adds no GPU compute itself — it's purely a control-plane and normalization layer in front of the synthesis engine.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 02:14 AM EST.*
