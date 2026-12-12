# TTS Adapter Server

## Overview

The **TTS Adapter Server** is a FastAPI-based sidecar service running on the **Orin Nano** node. It acts as an intelligent intermediary between OpenAI-compatible speech API clients and a **GPT-SoVITS v2** voice-synthesis backend. The service exposes a `/v1/audio/speech` endpoint that mirrors the OpenAI TTS API shape, making it a drop-in replacement for any client expecting that interface. Its job is to normalize text cadence, manage voice-profile configuration, synchronize model weights on the backend, and proxy synthesis requests — with optional streaming support.

> **Note:** A legacy `raphael-tts` service previously ran on `pi4-worker-01` (now renamed `worker-01`). It has been explicitly retired via the `migrate-raphael-voice.yml` playbook (stop + disable). The active TTS stack now lives entirely on the Orin Nano.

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
| `ref_audio_path` | `sage_0026_trim.wav` | Reference clip for voice cloning |
| `prompt_text` | *"Confirmed, analysis complete…"* | Transcript matching the reference audio |
| `top_k` | `5` | Sampling breadth for token selection |
| `top_p` | `0.85` | Nucleus sampling threshold |
| `temperature` | `0.55` | Randomness of synthesis |
| `speed_factor` | `1.06` | Slight speed-up for natural cadence |

If the profile file exists on disk, its keys override the defaults. This allows runtime voice tuning without restarting the service.

### Weight Sync (`sync_backend_weights`)

Before each synthesis request, the adapter checks whether the GPT or SoVITS model weights referenced in the profile have changed. If a new weight path is detected, it calls the GPT-SoVITS backend's `/set_gpt_weights` or `/set_sovits_weights` endpoint (on port `9880`) to hot-swap the model. A local cache (`_loaded_weights`) avoids redundant calls.

### Cadence Normalizer (`normalize_sage_cadence`)

Applies two regex passes:
1. Collapses all whitespace runs into single spaces.
2. Replaces leading status words (`Notice`, `Confirmed`, `Warning`, etc.) followed by a period with a comma — producing the characteristic "Confirmed, analysis complete" speech pattern rather than a staccato pause.

### Synthesis Endpoint (`/v1/audio/speech`)

Accepts a `SpeechRequest` (Pydantic model) with fields:

- `input` — text to speak (required)
- `voice` — defaults to `"great_sage"`
- `response_format` — defaults to `"wav"`
- `speed` — optional override
- `stream` — defaults to `True`

The handler normalizes the text, syncs weights, then proxies the request to the GPT-SoVITS backend. When `stream=True`, it uses `_stream_backend_chunks` to yield 4096-byte chunks as they arrive, returning a `StreamingResponse`. Otherwise it returns the full audio buffer.

### Health Endpoint (`/health`)

Returns a JSON status object reporting the node name (`orin-nano`), engine (`gpt-sovits-v2-streaming`), active voice profile, and current weight filenames. Used by the Ansible deploy playbook for post-deployment verification.

---

## How It Is Deployed and Wired Together

### Deployment via Ansible

The playbook `deploy-orin-kokoro.yml` handles full-stack deployment on the Orin Nano:

1. **File templating** — writes the Python source, systemd unit, and DSP config to disk.
2. **Service restart** — `systemd: name=raphael-tts, state=restarted`.
3. **Health verification** — polls `http://localhost:{{ tts_port }}/health` up to 5 times (1-second delay) until a `200` response is received.

### Network Topology

| Service | Listen Address | Role |
|---|---|---|
| TTS Adapter | `0.0.0.0:<tts_port>` | Client-facing API |
| GPT-SoVITS v2 | `127.0.0.1:9880` | Synthesis backend |

The adapter binds to all interfaces so other nodes (e.g., `lab-runner`) can reach it. The GPT-SoVITS backend binds to loopback only — it is never exposed externally.

### Data Flow

```
Client (lab-runner / multimodal.py)
  │  POST /v1/audio/speech  (JSON body)
  ▼
TTS Adapter (Orin Nano, tts_port)
  │  1. normalize_sage_cadence()
  │  2. load_voice_profile()
  │  3. sync_backend_weights() → GPT-SoVITS :9880
  │  4. proxy synthesis request → GPT-SoVITS :9880
  ▼
Audio bytes (WAV) returned to client
```

The `lab-runner/multimodal.py` module calls the adapter via `synthesize_speech_with_meta()`, which POSTs to `TTS_URL` with a JSON payload containing `input`, `voice`, `speed`, and `response_format`. It then attempts an RVC (Retrieval-based Voice Conversion) pass on the returned WAV; if that fails, it falls back to the raw Kokoro output.

### Systemd Unit

The `raphael-tts` unit runs the FastAPI app via Uvicorn (or equivalent ASGI server) on the Orin Nano. It is managed by systemd for automatic restart on failure and boot-time activation.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **TTS** | Text-to-Speech | Core function of this service — converts text to spoken audio |
| **API** | Application Programming Interface | The adapter exposes an HTTP API mimicking OpenAI's shape |
| **DSP** | Digital Signal Processing | The `raphael_dsp.json` config tunes audio post-processing |
| **RVC** | Retrieval-based Voice Conversion | Optional second-pass voice conversion applied after TTS |
| **WAV** | Waveform Audio File Format | Default output container format for synthesized audio |
| **ASGI** | Asynchronous Server Gateway Interface | Python standard for async web servers (Uvicorn/FastAPI) |
| **JSON** | JavaScript Object Notation | Used for voice profiles, request bodies, and health responses |
| **DSP** | Digital Signal Processing | Post-processing pipeline for audio quality tuning |
| **IaC** | Infrastructure as Code | The Ansible playbook (`deploy-orin-kok

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 03:46 AM EST.*
