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
| `prompt_text` | *"Confirmed, analysis complete…"* | Seed text matching the reference audio |
| `top_k` | `5` | Sampling breadth for token selection |
| `top_p` | `0.85` | Nucleus sampling threshold |
| `temperature` | `0.55` | Output randomness (low = stable) |
| `speed_factor` | `1.06` | Slight speed-up for natural cadence |

If the profile JSON file exists on disk, its keys override the defaults. This allows runtime voice changes without restarting the service.

### Weight Synchronizer (`sync_backend_weights`)

Before each synthesis request, the adapter checks whether the GPT or SoVITS model weights referenced in the profile have changed. If a new weight path is detected, it calls the GPT-SoVITS backend's `/set_gpt_weights` or `/set_sovits_weights` endpoint to hot-swap the model in memory. A local `_loaded_weights` dict tracks what's currently loaded to avoid redundant calls.

### Cadence Normalizer (`normalize_sage_cadence`)

Applies regex-based text cleanup to match the Great Sage's speaking style:

- Collapses multiple whitespace into single spaces.
- Converts leading status words (e.g., "Notice.", "Confirmed.") into comma-separated form ("Notice, …") for smoother prosody.

### Synthesis Endpoint (`/v1/audio/speech`)

The main POST endpoint accepts a `SpeechRequest` (Pydantic model) with fields:

- `input` — the text to speak
- `voice` — defaults to `"great_sage"`
- `response_format` — defaults to `"wav"`
- `speed` — optional override
- `stream` — defaults to `True`

The handler normalizes the text, syncs weights if needed, then proxies the request to the GPT-SoVITS backend at `127.0.0.1:9880`. When streaming is enabled, audio chunks are yielded in 4096-byte increments via `StreamingResponse`. Otherwise, the full WAV is returned as a single `Response`.

### Health Endpoint (`/health`)

Returns a JSON status object including the node name, engine version, active voice profile, and current weight filenames. Used by the deployment playbook for post-deploy verification.

---

## How It Is Deployed and Wired Together

### Deployment

The service is deployed to the Orin Nano via the Ansible playbook **`deploy-orin-kokoro.yml`**. This playbook:

1. Writes the `tts_adapter_server.py` source to the target node.
2. Restarts the `raphael-tts` systemd unit.
3. Polls `http://localhost:<tts_port>/health` (up to 5 retries, 1s delay) until a `200` response confirms the service is live.

### Data Flow

```
Client (OpenAI-compatible)
  │  POST /v1/audio/speech
  ▼
TTS Adapter (FastAPI, Orin Nano)
  │  normalize text → sync weights → proxy
  ▼
GPT-SoVITS v2 Backend (127.0.0.1:9880)
  │  voice synthesis
  ▼
WAV audio (streamed or buffered) → Client
```

### Port and Service Summary

| Service | Host | Port | Role |
|---|---|---|---|
| TTS Adapter | `orin-nano` | (configured via `tts_port`) | API gateway & normalizer |
| GPT-SoVITS v2 | `orin-nano` | `9880` | Voice synthesis engine |

### Integration with Lab-Runner

The `lab-runner/multimodal.py` module calls the TTS service via `synthesize_speech_with_meta()`, which POSTs to the adapter's endpoint with a JSON payload (`input`, `voice`, `speed`, `response_format`). It optionally applies RVC (Retrieval-based Voice Conversion) post-processing on the returned WAV, falling back to the raw Kokoro output if conversion fails.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **TTS** | Text-to-Speech | The core capability — converting written text into spoken audio for Raphael's voice output. |
| **DSP** | Digital Signal Processing | Audio post-processing (pitch, speed, normalization) applied before or after synthesis. |
| **API** | Application Programming Interface | The `/v1/audio/speech` endpoint follows the OpenAI API shape for drop-in compatibility. |
| **WAV** | Waveform Audio File Format | The raw, uncompressed audio format used for synthesis output — universally supported. |
| **RVC** | Retrieval-based Voice Conversion | Optional post-processing that converts the synthesized voice to a target timbre. |
| **KV-cache** | Key-Value Cache | In transformer inference, caches attention keys/values to avoid recomputation — relevant to GPT-SoVITS performance. |
| **MoE** | Mixture of Experts | An architecture pattern where multiple sub-models specialize; GPT-SoVITS uses a GPT-style transformer with specialized heads. |
| **STT** | Speech-to-Text | The inverse of TTS — used elsewhere in the homelab for voice input processing. |
| **IaC** | Infrastructure as Code | The Ansible playbook (`deploy-orin-kokoro.yml`) that automates deployment is IaC in practice. |
| **DSP Config** | Digital Signal Processing Configuration | JSON file (`raphael_dsp.json`) controlling audio equalization and effects parameters. |
| **Streaming Response** | Chunked HTTP Response | Audio is sent in 409

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 11:16 AM EST.*
