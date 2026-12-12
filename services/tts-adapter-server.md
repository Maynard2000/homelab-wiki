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
| `temperature` | `0.55` | Controls randomness of output |
| `speed_factor` | `1.06` | Slight speed-up for natural cadence |

If the profile JSON exists on disk, its keys override the defaults. This allows runtime voice changes without code edits.

### Weight Synchronizer (`sync_backend_weights`)

Before each synthesis request, the adapter checks whether the GPT or SoVITS model weights referenced in the profile have changed. If a new weight path is detected, it calls the GPT-SoVITS backend's `/set_gpt_weights` or `/set_sovits_weights` endpoint (on port `9880`) with the new path as a query parameter. A local cache (`_loaded_weights`) prevents redundant calls.

### Cadence Normalizer (`normalize_sage_cadence`)

Applies two regex transformations to incoming text:

1. **Whitespace collapse** — strips multiple spaces/newlines into single spaces.
2. **Prefix punctuation** — converts leading status words like `Notice.` or `Confirmed.` into a comma-separated form (`Notice, …`) for smoother prosody.

### Synthesis Endpoint (`/v1/audio/speech`)

Accepts a `SpeechRequest` (Pydantic model) with fields:

- `input` — the text to speak
- `voice` — defaults to `"great_sage"`
- `response_format` — defaults to `"wav"`
- `speed` — optional override
- `stream` — defaults to `True`

The handler normalizes the text, syncs weights, then proxies the request to the GPT-SoVITS backend. When `stream=True`, it uses `_stream_backend_chunks` to yield 4096-byte chunks as a `StreamingResponse`, enabling low-latency playback.

### Health Endpoint (`/health`)

Returns a JSON status object including the node name (`orin-nano`), engine identifier (`gpt-sovits-v2-streaming`), active voice profile, and current weight filenames. Used by the Ansible deploy playbook for post-deployment verification.

---

## How It Is Deployed and Wired Together

### Deployment Pipeline

The service is deployed via the Ansible playbook **`deploy-orin-kokoro.yml`**, which:

1. Writes the `tts_adapter_server.py` source to the Orin Nano.
2. Restarts the `raphael-tts` systemd unit.
3. Polls `http://localhost:<tts_port>/health` (up to 5 retries, 1-second delay) until a `200` response is received.
4. Prints the health JSON for confirmation.

### Systemd Unit: `raphael-tts`

Runs the FastAPI app as a long-lived process on the Orin Nano. The unit is managed by systemd and restarted idempotently by Ansible.

### Network Topology

- **Client → Adapter:** Clients (e.g., `lab-runner` via `multimodal.py`) send POST requests to the adapter's `/v1/audio/speech` endpoint.
- **Adapter → Backend:** The adapter proxies to GPT-SoVITS v2 at `127.0.0.1:9880` (localhost on the Orin Nano).
- **Backend weight endpoints:** `set_gpt_weights` and `set_sovits_weights` are called on the same `9880` port for hot-swapping models.

### Caller Integration

The `lab-runner/multimodal.py` module calls the TTS service via `synthesize_speech_with_meta()`, which:

- Sends a JSON payload with `input`, `voice`, `speed`, and `response_format`.
- Attempts an RVC (Retrieval-based Voice Conversion) post-processing step on the returned WAV.
- Falls back to the raw Kokoro output if RVC conversion fails.

### Data Flow Summary

```
Client (lab-runner)
  → POST /v1/audio/speech (JSON)
    → normalize_sage_cadence()
    → load_voice_profile()
    → sync_backend_weights() → GPT-SoVITS :9880
    → proxy synthesis → GPT-SoVITS :9880
  ← WAV bytes (streamed or buffered)
  → optional RVC conversion
```

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **TTS** | Text-to-Speech | Core function of this service — converts text to spoken audio |
| **RVC** | Retrieval-based Voice Conversion | Post-processing step that can refine voice character after initial synthesis |
| **DSP** | Digital Signal Processing | The `raphael_dsp.json` config tunes audio output characteristics |
| **API** | Application Programming Interface | The service exposes a REST API mimicking OpenAI's interface |
| **WAV** | Waveform Audio File Format | The audio container format used for synthesis output |
| **JSON** | JavaScript Object Notation | Used for voice profiles, request payloads, and health responses |
| **IaC** | Infrastructure as Code | The Ansible playbook (`deploy-orin-kokoro.yml`) automates deployment |
| **DSP config** | Digital Signal Processing configuration | JSON file controlling audio post-processing parameters |
| **Streaming** | Chunked transfer of audio data | Enables low-latency playback by yielding audio before full synthesis completes |
| **Sidecar** | Auxiliary service co-located with primary workload | The adapter runs alongside GPT-SoVITS on the

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 07:31 AM EST.*
