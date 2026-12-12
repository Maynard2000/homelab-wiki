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
| `ref_audio_path` | `sage_0026_trim.wav` | Reference audio for voice cloning |
| `prompt_text` | *"Confirmed, analysis complete…"* | Transcription paired with reference audio |
| `top_k` | `5` | Sampling breadth for token selection |
| `top_p` | `0.85` | Nucleus sampling threshold |
| `temperature` | `0.55` | Creativity/randomness control |
| `speed_factor` | `1.06` | Slight speed-up for natural cadence |

If the profile file exists on disk, its keys override the defaults. This allows runtime voice tuning without code changes.

### Weight Synchronizer (`sync_backend_weights`)

Before each synthesis request, the adapter checks whether the GPT or SoVITS weight paths in the profile have changed. If so, it calls the GPT-SoVITS backend's `/set_gpt_weights` or `/set_sovits_weights` endpoints to hot-swap model weights. A local cache (`_loaded_weights`) avoids redundant calls.

### Cadence Normalizer (`normalize_sage_cadence`)

Applies regex-based text cleanup:
- Collapses whitespace.
- Rewrites sentence-initial keywords like `Notice.` → `Notice,` to produce smoother prosody in the synthesized output.

### Synthesis Endpoint (`/v1/audio/speech`)

Accepts a `SpeechRequest` (Pydantic model) with fields:

- `input` — the text to speak
- `voice` — defaults to `"great_sage"`
- `response_format` — `"wav"`
- `speed` — optional override
- `stream` — enables chunked streaming response

The handler normalizes text, syncs weights, then proxies the request to the GPT-SoVITS backend at `127.0.0.1:9880`. When `stream=True`, it yields 4096-byte chunks via `StreamingResponse` for low-latency playback.

### Health Endpoint (`/health`)

Returns a JSON status object including the node name, engine version, active voice profile, and current weight filenames. Used by the deployment playbook for post-deploy verification.

---

## How It Is Deployed and Wired Together

### Deployment via Ansible

The playbook `deploy-orin-kokoro.yml` handles:

1. Writing the `tts_adapter_server.py` source to the Orin Nano.
2. Restarting the `raphael-tts` systemd unit.
3. Polling `http://localhost:<tts_port>/health` (up to 5 retries, 1s delay) until a `200` is returned.

### Systemd Unit: `raphael-tts`

Runs the FastAPI app on the Orin Nano. The service is managed via `systemctl` and restarted by Ansible during deploys.

### Network Topology

| Role | Host | Port |
|---|---|---|
| TTS Adapter (FastAPI) | `orin-nano` | `tts_port` (configurable) |
| GPT-SoVITS v2 Backend | `127.0.0.1` | `9880` |

The adapter and backend co-reside on the same node. The adapter proxies to the backend over loopback, keeping latency minimal.

### Client Integration

The `lab-runner/multimodal.py` module calls the TTS service via `synthesize_speech_with_meta()`:

- Sends a JSON POST to `TTS_URL` with `input`, `voice`, `speed`, and `response_format`.
- Attempts an RVC (Retrieval-based Voice Conversion) post-processing step on the returned WAV.
- Falls back to the raw Kokoro output if RVC conversion fails.

### Data Flow Summary

1. **Client** (lab-runner) → POST `/v1/audio/speech` → **TTS Adapter**
2. **TTS Adapter** normalizes text, syncs weights → **GPT-SoVITS v2** (`:9880`)
3. **GPT-SoVITS v2** synthesizes audio → streams WAV chunks back
4. **TTS Adapter** relays audio to client (streaming or buffered)
5. **lab-runner** optionally applies RVC conversion for voice identity

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **TTS** | Text-to-Speech | Core function of this service — converts text to spoken audio |
| **RVC** | Retrieval-based Voice Conversion | Post-processing step that applies voice identity to synthesized audio |
| **DSP** | Digital Signal Processing | The `raphael_dsp.json` config tunes audio output characteristics |
| **API** | Application Programming Interface | The service exposes a REST API mimicking OpenAI's TTS shape |
| **WAV** | Waveform Audio File Format | The audio container format used for all synthesis output |
| **IaC** | Infrastructure as Code | The Ansible playbook (`deploy-orin-kokoro.yml`) deploys this service declaratively |
| **JSON** | JavaScript Object Notation | Used for voice profiles, request bodies, and health responses |
| **DSP config** | Digital Signal Processing configuration | JSON file controlling audio post-processing parameters |
| **Streaming** | Chunked transfer of audio data | Reduces time-to-first-byte for real-time voice playback |
| **Sidecar** | Auxiliary service co-located with another | The adapter sits alongside GPT-SoVITS, adding intelligence without replacing it |
| **Loopback** | `127.0.0.1` networking | Adapter and backend communicate locally, avoiding network overhead |
| **Pydantic** | Python data validation library | Enforces request schema and type safety on the `/v1/audio/speech` endpoint |
|

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 11:56 PM EST.*
