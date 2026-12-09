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
| `ref_audio_path` | `sage_0026_trim.wav` | Reference audio for voice cloning |
| `prompt_text` | *"Confirmed, analysis complete…"* | Seed text for prosody matching |
| `top_k` | `5` | Sampling top-k for synthesis |
| `top_p` | `0.85` | Nucleus sampling threshold |
| `temperature` | `0.55` | Creativity/randomness control |
| `speed_factor` | `1.06` | Slight speed-up for natural cadence |

If the profile file exists on disk, its keys override the defaults. This allows runtime voice changes without restarting the service.

### Weight Sync (`sync_backend_weights`)

Before each synthesis request, the adapter checks whether the GPT or SoVITS weight paths in the profile have changed since the last load. If so, it calls the GPT-SoVITS backend's `/set_gpt_weights` or `/set_sovits_weights` endpoints (on `127.0.0.1:9880`) to hot-swap model weights. A local `_loaded_weights` dict tracks what's currently active to avoid redundant calls.

### Cadence Normalizer (`normalize_sage_cadence`)

Cleans whitespace and rewrites leading keywords like "Notice." or "Confirmed." into a comma-separated form ("Notice, …") to match the Great Sage's distinctive speech rhythm. This runs on every request before text is sent to the backend.

### Synthesis Endpoint (`POST /v1/audio/speech`)

Accepts a `SpeechRequest` (input text, voice, format, speed, stream flag), normalizes the text, syncs weights, then proxies the request to the GPT-SoVITS backend. When `stream=True`, it yields 4 KB chunks from the backend response as a `StreamingResponse`. When `stream=False`, it buffers the full WAV and returns it in one shot.

### Health Endpoint (`GET /health`)

Returns a JSON summary of the current voice profile, active weights, engine name, and node identity — used by the deploy playbook's post-deploy verification step.

---

## How It Is Deployed and Wired Together

### Deployment Pipeline

The service is deployed to the Orin Nano via the **`deploy-orin-kokoro.yml`** Ansible playbook. Key steps:

1. **Copy source** — The `tts_adapter_server.py` file is written to the Orin Nano's filesystem.
2. **Restart service** — `systemctl restart raphael-tts` brings the updated code live.
3. **Health check** — The playbook polls `http://localhost:<tts_port>/health` up to 5 times (1 s delay) until it receives a `200 OK`, confirming the service is operational.

### Network Topology

- **Client → Adapter:** Clients send `POST /v1/audio/speech` to the Orin Nano's TTS port (configurable via `tts_port` variable).
- **Adapter → Backend:** The adapter proxies to GPT-SoVITS v2 at `127.0.0.1:9880` (configurable via `SOVITS_HOST` / `SOVITS_PORT` env vars). Both services co-reside on the Orin Nano, so all backend traffic stays on localhost.

### Systemd Unit

The `raphael-tts` systemd unit manages the FastAPI process lifecycle (start, stop, restart). It is the same unit name used on the legacy Pi4 deployment, now exclusively active on the Orin Nano.

### Legacy Retirement

The **`migrate-raphael-voice.yml`** playbook targets `pi4-worker-01` and runs `systemctl stop` + `disable` on the old `raphael-tts` unit there. This ensures no stale TTS service remains on the Pi4 cluster.

### Data Flow Summary

```
Client request
  → Orin Nano :<tts_port> /v1/audio/speech
    → normalize_sage_cadence(text)
    → load_voice_profile()
    → sync_backend_weights() → 127.0.0.1:9880 /set_*_weights
    → proxy to 127.0.0.1:9880 /tts (streaming or buffered)
  ← WAV audio response (streamed or full)

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 05:19 AM EST.*
