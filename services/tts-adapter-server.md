# TTS Adapter Server

## Overview

The **TTS Adapter Server** is a FastAPI-based sidecar service running on the **Orin Nano** node. It acts as an intelligent intermediary between OpenAI-compatible speech API clients and a **GPT-SoVITS v2** voice-synthesis backend. The service exposes a `/v1/audio/speech` endpoint that mirrors the OpenAI TTS API shape, making it a drop-in replacement for any client expecting that interface. Its job is to normalize text cadence, manage voice-profile configuration, synchronize model weights on the backend, and proxy synthesis requests — with optional streaming support.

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
| `prompt_text` | *"Confirmed, analysis complete…"* | Transcription of reference audio |
| `top_k` | `5` | Sampling top-k for synthesis |
| `top_p` | `0.85` | Nucleus sampling threshold |
| `temperature` | `0.55` | Creativity/randomness control |
| `speed_factor` | `1.06` | Slight speed-up for natural cadence |

If the profile file exists on disk, its keys override the defaults. This allows runtime voice changes without code edits.

### Cadence Normalizer (`normalize_sage_cadence`)

A regex-based text cleaner that:
- Collapses multiple whitespace into single spaces.
- Replaces the period after status-prefix words (e.g., `Notice.`, `Confirmed.`, `Warning.`) with a comma, producing a smoother spoken cadence: `Confirmed, analysis complete.` instead of `Confirmed. Analysis complete.`

This ensures the synthesized speech sounds natural rather than staccato.

### Weight Sync (`sync_backend_weights`)

Before each synthesis request, the adapter checks whether the GPT or SoVITS weight paths in the current profile differ from what's already loaded in the backend. If they differ, it calls the GPT-SoVITS REST API endpoints:

- `GET /set_gpt_weights?weights_path=…`
- `GET /set_sovits_weights?weights_path=…`

This hot-swaps model weights without restarting the backend, enabling seamless voice-model switching.

### Synthesis Endpoint (`POST /v1/audio/speech`)

The main API surface. Accepts a `SpeechRequest` body:

- **`input`** — text to speak (max ~320 chars in practice)
- **`voice`** — defaults to `"great_sage"`
- **`response_format`** — `"wav"`
- **`speed`** — optional override
- **`stream`** — boolean (default `true`)

Flow:
1. Normalize text via `normalize_sage_cadence`.
2. Load voice profile and sync weights.
3. Build a JSON payload and POST it to the GPT-SoVITS backend at `127.0.0.1:9880`.
4. If `stream=true`, yield 4096-byte chunks back to the client via `StreamingResponse`. Otherwise, buffer the full WAV and return it as a single `Response`.

### Health Endpoint (`GET /health`)

Returns a JSON status object including the node name (`orin-nano`), engine type (`gpt-sovits-v2-streaming`), active voice profile, and current weight filenames. Used by monitoring and the orchestrator's readiness checks.

---

## How It Is Deployed and Wired Together

### Deployment

The service is deployed to the Orin Nano via the Ansible playbook **`deploy-orin-kokoro.yml`**, which:

- Copies `tts_adapter_server.py` and supporting assets to the target node.
- Ensures the `raphael-tts` systemd unit is enabled and running.
- Verifies the GPT-SoVITS backend is reachable on port `9880`.

### Network Topology

| Node | Role |
|---|---|
| `orin-nano` (`192.168.1.103`) | Hosts both the TTS Adapter and GPT-SoVITS backend |

- **TTS Adapter** listens on its configured FastAPI port (default `9881` or similar, set by the systemd unit).
- **GPT-SoVITS backend** listens on `127.0.0.1:9880` (localhost only — not exposed externally).
- The adapter communicates with the backend over loopback, keeping latency minimal.

### Data Flow

1. **Client** (e.g., orchestrator voice pipeline) → `POST /v1/audio/speech` on the adapter.
2. **Adapter** normalizes text, loads profile, syncs weights to backend.
3. **Adapter** → `POST` JSON payload to `127.0.0.1:9880` (GPT-SoVITS).
4. **GPT-SoVITS** synthesizes audio and returns WAV bytes (streamed or buffered).
5. **Adapter** relays audio back to the client as `audio/wav`.

### RVC Post-Processing (Optional)

From the RAG transcripts, a downstream RVC (Retrieval-based Voice Conversion) step can be applied. The RVC service runs on `192.168.1.103:8890` and accepts a WAV file via multipart POST to `/convert`. If RVC conversion fails, the system falls back to the raw Kokoro/GPT-SoVITS output. This is handled client-side in the voice pipeline, not within the adapter itself.

### Systemd Integration

The `raphael-tts` systemd unit manages the FastAPI process lifecycle — ensuring it starts on boot, restarts on failure, and logs to journald. The unit file references the Python entrypoint and sets environment variables (`SOVITS_HOST`, `SOVITS_PORT`) for backend connectivity.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 09:32 PM EST.*
