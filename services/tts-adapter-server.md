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
| `prompt_text` | *"Confirmed, analysis complete…"* | Transcript matching reference audio |
| `top_k` | `5` | Sampling breadth for token selection |
| `top_p` | `0.85` | Nucleus sampling threshold |
| `temperature` | `0.55` | Creativity/randomness control |
| `speed_factor` | `1.06` | Slight speed-up for natural cadence |

If the profile file exists on disk, its keys override the defaults. This allows runtime voice tuning without code changes.

### Cadence Normalizer (`normalize_sage_cadence`)

A regex-based text preprocessor that:
- Collapses whitespace into single spaces.
- Rewrites leading status words (e.g., `Notice.`, `Confirmed.`, `Warning.`) from a period to a comma, producing a smoother spoken cadence — e.g., `"Notice. Analysis complete."` becomes `"Notice, analysis complete."`

This ensures the synthesized speech sounds like a measured AI advisor rather than a robotic readout.

### Weight Sync (`sync_backend_weights`)

Before each synthesis request, the adapter checks whether the GPT or SoVITS weight paths in the current profile differ from what the backend has loaded. If they differ, it calls the GPT-SoVITS backend's hot-swap endpoints:

- `GET /set_gpt_weights?weights_path=…`
- `GET /set_sovits_weights?weights_path=…`

This enables **zero-downtime voice switching** — update the profile JSON, and the next request automatically loads the new model weights.

### Synthesis Endpoint (`POST /v1/audio/speech`)

The main API surface. It:

1. **Validates** the request via Pydantic (`SpeechRequest` model).
2. **Normalizes** the input text cadence.
3. **Syncs weights** if the profile changed.
4. **Proxies** the request to the GPT-SoVITS backend at `127.0.0.1:9880`.
5. **Streams** audio chunks (4096 bytes at a time) back to the caller via `StreamingResponse`, or returns a complete WAV buffer.

The request model accepts `input`, `voice`, `response_format`, `speed`, and `stream` fields — matching the OpenAI TTS API shape.

### Health Endpoint (`GET /health`)

Returns a JSON status object including the node name (`orin-nano`), engine version, active voice profile, and current weight filenames. Used by the Ansible deploy playbook for post-deployment verification.

---

## How It Is Deployed and Wired Together

### Deployment via Ansible

The service is deployed to the Orin Nano using the **`deploy-orin-kokoro.yml`** Ansible playbook. Key steps in the playbook:

- Writes the `tts_adapter_server.py` source to the target node.
- Restarts the `raphael-tts` systemd unit.
- Verifies health by polling `http://localhost:<tts_port>/health` (up to 5 retries, 1-second delay) until a `200` response is received.

### Systemd Unit

The `raphael-tts` systemd service manages the FastAPI process lifecycle on the Orin Nano. It ensures the adapter starts on boot and restarts on failure.

### Network Topology

| Service | Host | Role |
|---|---|---|
| TTS Adapter | `orin-nano` | FastAPI sidecar, `/v1/audio/speech` |
| GPT-SoVITS v2 | `orin-nano` (`127.0.0.1:9880`) | Voice synthesis backend |

Both services run on the same node. The adapter communicates with the backend over loopback, keeping latency minimal.

### Data Flow

1. **Client** (e.g., `lab-runner/multimodal.py`) sends a JSON POST to the TTS adapter's `/v1/audio/speech` endpoint with text and voice parameters.
2. **Adapter** normalizes text, syncs weights if needed, and forwards the request to GPT-SoVITS at `127.0.0.1:9880`.
3. **GPT-SoVITS** synthesizes speech and returns audio bytes.
4. **Adapter** streams or buffers the audio back to the client as WAV.

The `lab-runner` multimodal module calls the TTS service with a 25-second timeout, requesting WAV format at speed `0.94` with voice `af_aoede`. It then attempts an RVC (Retrieval-based Voice Conversion) pass on the output, falling back to the raw Kokoro output if conversion fails.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **TTS** | Text-to-Speech | The core capability — converting written text into spoken audio for Raphael's voice output. |
| **DSP** | Digital Signal Processing | Audio post-processing (normalization, filtering) applied to synthesized speech. |
| **API** | Application Programming Interface | The `/v1/audio/speech` endpoint follows the OpenAI API shape for drop-in compatibility. |
| **RVC** | Retrieval-based Voice Conversion | A secondary voice transformation pass applied after initial synthesis for voice character refinement. |
| **WAV** | Waveform Audio File Format | The audio container format used for all TTS output — uncompressed and widely supported. |
| **JSON** | JavaScript Object Notation | Used for voice profiles, API request/response bodies, and health status payloads. |
| **DSP Config** | Digital Signal Processing Configuration | JSON file (`raphael_dsp.json`) controlling audio post

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 08:43 AM EST.*
