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
| `prompt_text` | *"Confirmed, analysis complete…"* | Transcription of reference audio |
| `top_k` | `5` | Sampling diversity (token selection) |
| `top_p` | `0.85` | Nucleus sampling threshold |
| `temperature` | `0.55` | Output randomness control |
| `speed_factor` | `1.06` | Slight speed-up for natural cadence |

If the profile file exists on disk, its keys override the defaults. This allows runtime voice tuning without code changes.

### Cadence Normalizer (`normalize_sage_cadence`)

Applies two regex passes to incoming text:

1. **Whitespace collapse** — strips multiple spaces/newlines into single spaces.
2. **Prefix punctuation** — converts leading status words like `Notice.` or `Confirmed.` into a comma-separated form (`Notice, …`) to match the Sage's characteristic speech rhythm.

This ensures synthesized audio sounds consistent with the character voice regardless of how the upstream LLM formats its output.

### Backend Weight Sync (`sync_backend_weights`)

Before each synthesis request, the adapter checks whether the GPT or SoVITS weight paths in the current profile differ from what's loaded in the backend. If they differ, it calls the GPT-SoVITS REST API endpoints (`/set_gpt_weights`, `/set_sovits_weights`) with the new file path. This enables **hot-swapping** voice models without restarting the backend.

### Synthesis Endpoint (`POST /v1/audio/speech`)

The main entry point. It:

1. Normalizes the input text via the cadence function.
2. Loads the voice profile and syncs weights if needed.
3. Constructs a JSON payload for the GPT-SoVITS backend at `127.0.0.1:9880`.
4. Streams the response back in 4096-byte chunks (or buffers it for non-streaming requests).
5. Returns `audio/wav` content.

### Health Endpoint (`GET /health`)

Returns a JSON status object including the node name, engine version, active voice profile name, and current weight filenames. Used by the deployment playbook for post-deploy verification.

---

## How It Is Deployed and Wired Together

### Deployment via Ansible

The service is deployed to the Orin Nano using the **`deploy-orin-kokoro.yml`** Ansible playbook. Key steps:

- Writes the `tts_adapter_server.py` source to the target node.
- Restarts the `raphael-tts` systemd unit.
- Polls `http://localhost:<tts_port>/health` (up to 5 retries, 1s delay) until a `200` response confirms the service is live.

### Systemd Unit: `raphael-tts`

Runs the FastAPI app as a long-lived process. The unit name is consistent across both the legacy worker node and the current Orin Nano deployment.

### Network Topology

| Service | Host | Port | Role |
|---|---|---|---|
| TTS Adapter | `orin-nano` | (configured via `tts_port`) | API gateway |
| GPT-SoVITS v2 | `orin-nano` | `9880` | Synthesis backend |

The adapter communicates with the backend over **localhost** (`127.0.0.1:9880`), keeping inference traffic off the network. Environment variables `SOVITS_HOST` and `SOVITS_PORT` allow override if the backend moves.

### Data Flow

```
Client (OpenAI-compatible)
  → POST /v1/audio/speech (TTS Adapter, Orin Nano)
    → normalize text
    → sync weights if changed
    → POST to GPT-SoVITS backend (127.0.0.1:9880)
    → stream WAV chunks back to client
```

### Integration with Lab-Runner

The `lab-runner/multimodal.py` module calls the TTS service for voice output. It sends a JSON payload with `input`, `voice`, `speed`, and `response_format` fields, then optionally applies RVC (Retrieval-based Voice Conversion) post-processing. If RVC fails, it falls back to the raw Kokoro output.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **TTS** | Text-to-Speech | Core function of this service — converts text to spoken audio |
| **DSP** | Digital Signal Processing | The `raphael_dsp.json` config tunes audio quality parameters |
| **API** | Application Programming Interface | The service exposes a REST API mimicking OpenAI's shape |
| **WAV** | Waveform Audio File Format | Output audio format returned by the synthesis endpoint |
| **RVC** | Retrieval-based Voice Conversion | Optional post-processing step applied after TTS synthesis |
| **JSON** | JavaScript Object Notation | Used for voice profiles, request payloads, and health responses |
| **DSP** | Digital Signal Processing | Audio post-processing configuration lives in a DSP JSON file |
| **IaC** | Infrastructure as Code | The service is deployed declaratively via Ansible playbooks |
| **DSP** | Digital Signal Processing | Referenced in the Kokoro DSP config path |
| **STT** | Speech-to-Text | Complementary service (Whisper-based) that handles the reverse direction |
| **MoE** | Mixture of Experts | Not used here, but relevant to the broader LLM stack this TTS serves |
| **TTL** | Time to Live | Not directly used, but relevant to caching strategies in API middleware |
| **OOM** | Out

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 04:59 AM EST.*
