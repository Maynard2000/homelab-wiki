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
| `prompt_text` | *"Confirmed, analysis complete…"* | Transcript matching the reference clip |
| `top_k` | `5` | Sampling breadth for token selection |
| `top_p` | `0.85` | Nucleus sampling threshold |
| `temperature` | `0.55` | Randomness of synthesis |
| `speed_factor` | `1.06` | Slight speed-up for natural cadence |

If the profile file exists on disk, its keys override the defaults. This allows runtime voice changes without restarting the service.

### Weight Synchronizer (`sync_backend_weights`)

Before each synthesis request, the adapter checks whether the GPT or SoVITS weight paths in the current profile differ from what the backend has loaded. If they differ, it calls the GPT-SoVITS backend's `/set_gpt_weights` or `/set_sovits_weights` endpoint (on port `9880`) with the new path. This enables **hot-swapping** voice models without a backend restart.

### Cadence Normalizer (`normalize_sage_cadence`)

Applies two regex transformations to incoming text:

- Collapses all whitespace runs into single spaces.
- Replaces a leading keyword period (e.g., `Notice.`) with a comma (`Notice,`), producing the characteristic "Great Sage" speech pattern — a flowing, declarative tone rather than staccato announcements.

### Synthesis Endpoint (`/v1/audio/speech`)

Accepts a `SpeechRequest` (Pydantic model) with fields:

- `input` — the text to speak (required)
- `voice` — defaults to `"great_sage"`
- `response_format` — defaults to `"wav"`
- `speed` — optional override
- `stream` — defaults to `True`

The endpoint normalizes the text, syncs weights if needed, then proxies the request to the GPT-SoVITS backend. When `stream=True`, it uses `_stream_backend_chunks` to yield 4096-byte chunks as they arrive, returning a `StreamingResponse`. Otherwise it buffers the full response.

### Health Endpoint (`/health`)

Returns a JSON status object including the node name (`orin-nano`), engine identifier (`gpt-sovits-v2-streaming`), active voice profile, and current weight filenames. Used by the deployment playbook for post-deploy verification.

---

## How It Is Deployed and Wired Together

### Deployment via Ansible

The service is deployed to the Orin Nano using the **`deploy-orin-kokoro.yml`** Ansible playbook. Key steps:

1. Writes the `tts_adapter_server.py` source to the target node.
2. Restarts the `raphael-tts` systemd unit.
3. Polls `http://localhost:<tts_port>/health` (up to 5 retries, 1-second delay) until a `200` response is received.
4. Prints the health JSON for confirmation.

### Systemd Unit

The `raphael-tts` service runs as a systemd unit on the Orin Nano. It manages the FastAPI process lifecycle (start, restart, stop).

### Network Topology

- **Client → Adapter:** Callers (e.g., `lab-runner/multimodal.py`) send POST requests to the adapter's `/v1/audio/speech` endpoint.
- **Adapter → Backend:** The adapter proxies to GPT-SoVITS at `127.0.0.1:9880` (configurable via `SOVITS_HOST` / `SOVITS_PORT` env vars).
- **Weight Sync:** Adapter calls `127.0.0.1:9880/set_gpt_weights` and `/set_sovits_weights` with query-string parameters.

### Caller Integration

The `lab-runner/multimodal.py` module calls the TTS service via `synthesize_speech_with_meta()`, which sends a JSON payload with `input`, `voice`, `speed`, and `response_format` fields. It first attempts an **RVC** (Retrieval-based Voice Conversion) pass on the output; if that fails, it falls back to the raw Kokoro output.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **TTS** | Text-to-Speech | The core capability — converting written text into spoken audio for the Sage's voice output. |
| **RVC** | Retrieval-based Voice Conversion | A post-processing step that converts the synthesized voice into a target timbre; used as a primary path with Kokoro fallback. |
| **DSP** | Digital Signal Processing | The `raphael_dsp.json` config controls audio post-processing (EQ, normalization) applied to synthesized output. |
| **API** | Application Programming Interface | The adapter exposes a standardized HTTP API so any OpenAI-compatible client can use it without modification. |
| **JSON** | JavaScript Object Notation | Used for voice profiles, request payloads, and health responses — the universal data interchange format across the stack. |
| **IaC** | Infrastructure as Code | The entire deployment is defined in Ansible playbooks (`deploy-orin-kokoro.yml`), making it reproducible and version-controlled. |
| **DSP Config** | — | A JSON file specifying signal-processing parameters; referenced by the adapter for audio shaping. |
| **Hot-swap** | — | The ability to change model weights at runtime without restarting the backend, enabled by `sync_backend_weights`. |
| **Streaming** | — | Returning audio data in chunks as it's generated, reducing time-to-first-byte for the caller. |
| **Sidecar** | — | An architectural pattern where a lightweight service runs alongside the main backend to add functionality (here, API

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 12:31 PM EST.*
