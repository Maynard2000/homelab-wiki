# TTS Adapter Server

## Overview

The **TTS Adapter Server** is a FastAPI-based sidecar service running on the **Orin Nano** node. It acts as an intelligent intermediary between OpenAI-compatible speech API clients and a **GPT-SoVITS v2** voice-synthesis backend. The service exposes a `/v1/audio/speech` endpoint that mirrors the OpenAI TTS API shape, making it a drop-in replacement for any client that expects that interface. Its job is to normalize text cadence, manage voice-profile configuration, synchronize model weights on the backend, and proxy synthesis requests — with optional streaming support.

---

## What Is Installed and Configured

| Component | Detail |
|---|---|
| **Framework** | FastAPI (Python), served via Pydantic request models |
| **Backend Engine** | GPT-SoVITS v2 (streaming-capable), reachable at `SOVITS_HOST:SOVITS_PORT` (default `127.0.0.1:9880`) |
| **Voice Profile** | JSON file at `/opt/gpt-sovits/custom_weights/best_voice_profile.json` |
| **DSP Config** | `/opt/raphael-multimodal/tts/kokoro/raphael_dsp.json` |
| **Reference Audio** | `/opt/raphael-tts-dataset/train_sage/wavs/sage_0026_trim.wav` |
| **Deployment Target** | `pi4-worker-01` (per Ansible playbook `deploy_tts.yml`) |
| **Key Python Deps** | `fastapi`, `pydantic`, `numpy`, `urllib.request` |

---

## What Each Component Does

### Voice Profile Loader (`load_voice_profile`)

Reads a JSON file from disk and merges it over a hardcoded `DEFAULT_PROFILE`. The defaults define the "Great Sage" voice character:

| Parameter | Default Value | Purpose |
|---|---|---|
| `ref_audio_path` | `sage_0026_trim.wav` | Reference audio clip the model clones from |
| `prompt_text` | *"Confirmed, analysis complete…"* | Transcript matching the reference clip |
| `top_k` | 5 | Sampling parameter controlling token diversity |
| `top_p` | 0.85 | Nucleus-sampling threshold |
| `temperature` | 0.55 | Controls randomness in generation |
| `speed_factor` | 1.06 | Slight speed-up over natural pace |

If the profile file is missing or malformed, the service silently falls back to defaults — no crash.

### Weight Synchronizer (`sync_backend_weights`)

Before each synthesis request, the adapter checks whether the GPT or SoVITS model weights referenced in the profile have changed since the last request. If a new weight path is detected and the file exists on disk, it calls the GPT-SoVITS backend's `/set_gpt_weights` or `/set_sovits_weights` HTTP endpoints to hot-swap the model. This means you can change the voice model on disk and update the profile JSON without restarting either service. A module-level `_loaded_weights` dict tracks what's currently loaded so redundant swaps are skipped.

### Cadence Normalizer (`normalize_sage_cadence`)

A lightweight regex pass that cleans up incoming text before synthesis. It collapses whitespace and rewrites leading "announcement" words (e.g., *Notice*, *Confirmed*, *Warning*) from a period-delimited prefix to a comma-delimited one, producing more natural speech phrasing. For example, `"Notice. The herb is ready."` becomes `"Notice, the herb is ready."`.

### Synthesis Endpoint (`/v1/audio/speech`)

The main POST handler. It accepts a `SpeechRequest` Pydantic model with these fields:

| Field | Type | Default | Notes |
|---|---|---|---|
| `input` | `str` | — | The text to speak |
| `voice` | `str` | `"great_sage"` | Voice identifier |
| `response_format` | `str` | `"wav"` | Output format |
| `speed` | `float \| None` | `None` | Overrides profile speed if set |
| `stream` | `bool` | `True` | Enable streaming mode |

The handler normalizes the text, loads the voice profile, syncs weights, then builds a JSON payload for the GPT-SoVITS backend at `http://{BACKEND_HOST}:{BACKEND_PORT}/tts`. The payload includes all synthesis parameters (`text`, `ref_audio_path`, `prompt_text`, `top_k`, `top_p`, `temperature`, `speed_factor`, `text_split_method: "cut1"`, `batch_size: 2`, `parallel_infer: true`, `media_type: "wav"`). Streaming is enabled unless the voice is `"great_sage_dsp"` or the client explicitly requests non-streaming.

### Streaming Proxy (`_stream_backend_chunks`)

When streaming is active, the adapter opens a connection to the backend's `/tts` endpoint and yields 4096-byte chunks back to the client as a `StreamingResponse`. The timeout is 90 seconds. For non-streaming requests, the full response is buffered and returned as a single `Response`.

### Health Endpoint (`/health`)

A GET endpoint that returns a JSON status object including the node name (`orin-nano`), engine identifier (`gpt-sovits-v2-streaming`), active voice, and the basenames of the current reference audio and model weights. Useful for monitoring and readiness probes.

---

## How It Is Deployed and Wired Together

### Deployment

The service is deployed via the Ansible playbook **`deploy_tts.yml`**, which targets the **`pi4-worker-01`** host. The playbook uses a `raw` task with privilege escalation (`doas` or `sudo`) to write files and restart services on the target node.

### Network Topology

```
Client ──HTTP──▶ TTS Adapter (FastAPI)
                      │
                      ├── /health          (status probe)
                      ├── /v1/audio/speech (synthesis)
                      │
                      ▼
                 GPT-SoVITS v2 Backend
                 (127.0.0.1:9880)
                   ├── /tts               (synthesis)
                   ├── /set_gpt_weights   (hot-swap GPT model)
                   └── /set_sovits_weights (hot-swap SoVITS model)
```

The adapter and backend communicate over **localhost HTTP** on port **9880** (configurable via `SOVITS_HOST` and `SOVITS_PORT` environment variables). The adapter itself listens on a FastAPI-served port (default FastAPI/uvicorn binding).

### Data Flow for a Synthesis Request

1. Client POSTs to `/v1/audio/speech` with text and optional parameters.
2. `normalize_sage_cadence` cleans the text.
3. `load_voice_profile` reads the on-disk JSON profile (or falls back to defaults).
4. `sync_backend_weights` hot-swaps model weights on the backend if the profile references new paths.
5. A JSON payload is constructed with all synthesis parameters and sent to the backend's `/tts` endpoint.
6. If streaming: chunks are yielded back to the client via `StreamingResponse`. If not: the full WAV is buffered and returned.

### Key File Paths on Disk

| Path | Role |
|---|---|
| `/opt/gpt-sovits/custom_weights/best_voice_profile.json` | Voice profile configuration |
| `/opt/raphael-multimodal/tts/kokoro/raphael_dsp.json` | DSP post-processing config |
| `/opt/raphael-tts-dataset/train_sage/wavs/sage_0026_trim.wav` | Reference audio for voice cloning |

This architecture keeps the adapter stateless and resilient — profile changes take effect on the next request, weight swaps are automatic, and the backend can be restarted independently without touching the adapter.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 19:12 UTC.*
