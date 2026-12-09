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

If the profile file exists on disk, its keys override the defaults. This allows runtime voice changes without redeployment.

### Weight Synchronizer (`sync_backend_weights`)

Before each synthesis request, the adapter checks whether the GPT or SoVITS weight paths in the profile have changed since the last call. If so, it issues HTTP GET requests to the GPT-SoVITS backend's `/set_gpt_weights` and `/set_sovits_weights` endpoints (on `127.0.0.1:9880`) to hot-swap model weights. A local `_loaded_weights` dict tracks state to avoid redundant calls.

### Cadence Normalizer (`normalize_sage_cadence`)

Applies regex-based text cleanup:

- Collapses whitespace.
- Converts leading status words (e.g., "Notice.", "Confirmed.") into comma-separated form ("Notice, …") to produce smoother speech prosody.

### Synthesis Endpoint (`POST /v1/audio/speech`)

Accepts a `SpeechRequest` (input text, voice, format, speed, stream flag), normalizes the text, syncs weights, then proxies the request to the GPT-SoVITS backend. When `stream=True`, it yields 4 KB chunks via `StreamingResponse`; otherwise it buffers the full WAV response.

### Health Endpoint (`GET /health`)

Returns a JSON status object including the node name, engine version, active voice profile, and current weight filenames — used by the deployment playbook's health-check task.

---

## How It Is Deployed and Wired Together

### Deployment Pipeline

The service is deployed via the Ansible playbook **`deploy-orin-kokoro.yml`**, which:

1. Writes the Python server file to the Orin Nano.
2. Restarts the `raphael-tts` systemd unit.
3. Polls `http://localhost:<tts_port>/health` (up to 5 retries, 1 s delay) until a `200` is returned.

### Network & Ports

| Service | Listen Address | Role |
|---|---|---|
| TTS Adapter (FastAPI) | `0.0.0.0:<tts_port>` | Client-facing API |
| GPT-SoVITS v2 Backend | `127.0.0.1:9880` | Synthesis engine |

The adapter communicates with the backend exclusively over loopback, keeping synthesis traffic off the network.

### Data Flow

1. **Client** → `POST /v1/audio/speech` (OpenAI-compatible JSON body).
2. **Adapter** normalizes text, loads/merges voice profile, syncs weights to backend.
3. **Adapter** → `127.0.0.1:9880` (GPT-SoVITS inference).
4. **Backend** returns audio bytes → adapter streams or buffers → **Client** receives WAV.

### Legacy Retirement

The `migrate-raphael-voice.yml` playbook targets `pi4-worker-01` and runs `systemd: name=raphael-tts, state=stopped, enabled=false` to permanently decommission the old instance. The `ignore_unreachable: true` flag ensures the playbook succeeds even if the node is offline.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 11:32 AM EST.*
