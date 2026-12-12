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
| `temperature` | `0.55` | Randomness in generation |
| `speed_factor` | `1.06` | Slight speed-up for natural cadence |

If the profile JSON file exists on disk, its keys override the defaults. This allows runtime voice tuning without code changes.

### Cadence Normalizer (`normalize_sage_cadence`)

Applies two regex passes to incoming text:

1. **Whitespace collapse** — strips multiple spaces/newlines into single spaces.
2. **Punctuation softening** — replaces leading command-style prefixes (e.g., `Notice.`, `Confirmed.`) with a comma (`Notice,`) so the output sounds conversational rather than robotic.

### Weight Sync (`sync_backend_weights`)

Before each synthesis request, the adapter checks whether the GPT or SoVITS weight paths in the profile have changed since the last load. If so, it calls the GPT-SoVITS backend's `/set_gpt_weights` or `/set_sovits_weights` endpoints (on port `9880`) to hot-swap model weights. A local `_loaded_weights` dict tracks what's currently active to avoid redundant calls.

### Synthesis Endpoint (`/v1/audio/speech`)

The main POST handler:

1. Normalizes the input text via `normalize_sage_cadence`.
2. Loads the current voice profile and syncs weights if needed.
3. Constructs a JSON payload for the GPT-SoVITS backend including the text, reference audio path, prompt text, and sampling parameters.
4. If `stream: true` (default), proxies the backend response as a `StreamingResponse` in 4096-byte chunks — enabling low-latency playback.
5. If `stream: false`, reads the full response and returns it as a single `Response` with `media_type="audio/wav"`.

### Health Endpoint (`/health`)

Returns a JSON status object reporting the node name (`orin-nano`), engine (`gpt-sovits-v2-streaming`), active voice profile, and current weight filenames. Used by the Ansible deploy playbook for post-deployment verification.

---

## How It Is Deployed and Wired Together

### Deployment via Ansible

The playbook `deploy-orin-kokoro.yml` handles full-stack deployment on the Orin Nano:

- Writes the `tts_adapter_server.py` source file to disk.
- Restarts the `raphael-tts` systemd unit.
- Polls `http://localhost:<tts_port>/health` with retries (5 attempts, 1-second delay) until a `200` response is received, confirming the service is live.

### Systemd Unit: `raphael-tts`

The service runs as a persistent systemd unit on the Orin Nano. It launches the FastAPI app via Uvicorn (or equivalent ASGI server) and is configured to restart on failure.

### Port Map

| Service | Port | Role |
|---|---|---|
| TTS Adapter (FastAPI) | `tts_port` (configurable) | Client-facing API |
| GPT-SoVITS v2 Backend | `9880` | Voice synthesis engine |

### Data Flow

```
Client (OpenAI-compatible)
  → POST /v1/audio/speech (TTS Adapter, Orin Nano)
    → normalize text
    → sync weights if changed (→ :9880/set_*_weights)
    → proxy synthesis request (→ :9880/tts)
    ← stream or buffered WAV response
  ← audio/wav to client
```

### Integration with Lab Runner

The `lab-runner/multimodal.py` module calls the TTS adapter via `synthesize_speech()`. It sends a JSON payload with `input`, `voice`, `speed`, and `response_format` fields, then attempts an RVC (Retrieval-based Voice Conversion) post-processing step. If RVC fails, it falls back to the raw Kokoro output. This means the adapter serves as the primary voice pipeline for Raphael's spoken responses.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **TTS** | Text-to-Speech | Converts written text into spoken audio — the core function of this service. |
| **DSP** | Digital Signal Processing | Audio manipulation (pitch, speed, normalization) applied before/after synthesis. |
| **API** | Application Programming Interface | The `/v1/audio/speech` endpoint follows the OpenAI API shape for compatibility. |
| **ASGI** | Asynchronous Server Gateway Interface | Python standard for async web servers; FastAPI runs on this. |
| **RVC** | Retrieval-based Voice Conversion | Post-processing step that converts voice timbre; used as optional enhancement. |
| **WAV** | Waveform Audio File Format | Uncompressed audio container format used for all synthesis output. |
| **JSON** | JavaScript Object Notation | Lightweight data format used for profiles, requests, and responses. |
| **DSP Config** | — | JSON file (`raphael_dsp.json`) controlling audio post-processing parameters. |
| **Hot-swap** | — | Changing model weights at runtime without restarting the backend service. |
| **Streaming** | — | Sending audio data in chunks as it's generated, reducing time-to-first-byte for playback. |
| **Sidecar** | — | A secondary service that runs alongside a primary service to extend its capabilities. |
| **IaC**

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 06:48 PM EST.*
