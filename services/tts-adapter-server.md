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
| `ref_audio_path` | `sage_0026_trim.wav` | Reference audio clip for voice cloning |
| `prompt_text` | *"Confirmed, analysis complete…"* | Transcription of the reference clip |
| `top_k` | `5` | Sampling diversity control |
| `top_p` | `0.85` | Nucleus sampling threshold |
| `temperature` | `0.55` | Creativity/randomness in synthesis |
| `speed_factor` | `1.06` | Slight speed-up for natural cadence |

If the profile file exists on disk, its keys override the defaults. This allows runtime voice changes without code edits.

### Weight Synchronizer (`sync_backend_weights`)

Before each synthesis request, the adapter checks whether the GPT or SoVITS weight paths in the profile have changed since the last load. If a new weight file is detected on disk, it calls the GPT-SoVITS backend's `/set_gpt_weights` or `/set_sovits_weights` endpoint (on port `9880`) to hot-swap the model. A local `_loaded_weights` dict tracks what's currently active to avoid redundant calls.

### Cadence Normalizer (`normalize_sage_cadence`)

A lightweight regex pass that:
1. Collapses whitespace.
2. Replaces the period after status-prefix words (e.g., "Notice.", "Confirmed.") with a comma, producing a smoother spoken cadence — e.g., "Confirmed, analysis complete." instead of "Confirmed. Analysis complete."

### Synthesis Endpoint (`/v1/audio/speech`)

Accepts a `SpeechRequest` (Pydantic model) with fields:

- `input` — text to speak (required)
- `voice` — defaults to `"great_sage"`
- `response_format` — defaults to `"wav"`
- `speed` — optional override
- `stream` — defaults to `True`

The handler normalizes the text, syncs weights if needed, then proxies the request to the GPT-SoVITS backend. When `stream=True`, it uses `_stream_backend_chunks` to yield 4096-byte chunks as a `StreamingResponse`, enabling low-latency playback. When `stream=False`, it buffers the full response and returns it as a single `audio/wav` body.

### Health Endpoint (`/health`)

Returns a JSON status object including the node name (`orin-nano`), engine identifier (`gpt-sovits-v2-streaming`), active voice profile name, and current weight filenames. Used by the Ansible deploy playbook for post-deployment verification.

---

## How It Is Deployed and Wired Together

### Deployment

The service is deployed to the Orin Nano via the Ansible playbook **`deploy-orin-kokoro.yml`**. The playbook:

1. Writes the `tts_adapter_server.py` source to the target node.
2. Restarts the `raphael-tts` systemd unit (`ansible.builtin.systemd`, state: `restarted`).
3. Polls `http://localhost:<tts_port>/health` with up to 5 retries (1-second delay) until a `200` response is received, confirming the service is live.

### Network Topology

| Role | Host | Port |
|---|---|---|
| TTS Adapter (FastAPI) | Orin Nano | Configurable via `tts_port` |
| GPT-SoVITS v2 Backend | Orin Nano (`127.0.0.1`) | `9880` |

Both services run on the same node. The adapter communicates with the backend exclusively over loopback, keeping latency minimal and avoiding network exposure of the model server.

### Data Flow

1. **Client** (e.g., `lab-runner/multimodal.py`) sends a POST to the adapter's `/v1/audio/speech` with JSON payload (`input`, `voice`, `speed`, `response_format`).
2. **Adapter** normalizes text, loads/merges the voice profile, and hot-syncs weights if changed.
3. **Adapter** forwards the synthesis request to GPT-SoVITS at `127.0.0.1:9880`.
4. **GPT-SoVITS** generates audio; the adapter streams or buffers the WAV response back to the client.
5. **Client** optionally applies RVC (Retrieval-based Voice Conversion) post-processing via `_convert_rvc`, falling back to the raw Kokoro output if conversion fails.

### Environment Variables

| Variable | Default | Purpose |
|---|---|---|
| `SOVITS_HOST` | `127.0.0.1` | Backend host address |
| `SOVITS_PORT` | `9880` | Backend port |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **TTS** | Text-to-Speech | Core function of this service — converts written text into spoken audio. |
| **DSP** | Digital Signal Processing | The `raphael_dsp.json` config tunes audio post-processing (EQ, normalization) applied to synthesized output. |
| **RVC** | Retrieval-based Voice Conversion | Optional post-processing step that converts the TTS output into a different target voice timbre. |
| **API** | Application Programming Interface | The adapter exposes an HTTP API mimicking OpenAI's TTS interface for client compatibility. |
| **WAV** | Waveform Audio File Format | The audio container format used for all synthesis output — uncompressed, widely supported. |
| **DSP** | Digital Signal Processing | Referenced in the DSP config path for audio quality tuning. |
| **JSON** | JavaScript Object Notation | Used for voice profiles, request payloads, and health responses. |
| **DSP** | Digital Signal

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 01:14 AM EST.*
