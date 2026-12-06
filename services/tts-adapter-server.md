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

Before each synthesis request, the adapter checks whether the GPT or SoVITS model weights referenced in the profile have changed since the last request. If a new weight path is detected and the file exists on disk, it calls the GPT-SoVITS backend's `/set_gpt_weights` or `/set_sovits_weights` HTTP endpoints to hot-swap the model. This means you can change the active voice model at runtime by editing the profile JSON — no restart required. A module-level `_loaded_weights` dict tracks what is currently loaded so redundant calls are skipped.

### Cadence Normalizer (`normalize_sage_cadence`)

A lightweight regex pass that cleans up incoming text before synthesis. It collapses whitespace and rewrites leading "announcement" words (e.g., *Notice*, *Confirmed*, *Warning*) from a period-delimited style to a comma-delimited style, producing more natural prosody. For example, `"Notice. The herb is ready."` becomes `"Notice, the herb is ready."`

### Synthesis Endpoint (`/v1/audio/speech`)

The main POST handler. It accepts a `SpeechRequest` Pydantic model with these fields:

| Field | Type | Default | Notes |
|---|---|---|---|
| `input` | `str` | *(required)* | Text to synthesize |
| `voice` | `str` | `"great_sage"` | Voice identifier |
| `response_format` | `str` | `"wav"` | Output format |
| `speed` | `float \| None` | `None` | Overrides profile speed if set |
| `stream` | `bool` | `True` | Enable streaming mode |

The handler normalizes the text, loads the profile, syncs weights, then builds a JSON payload for the GPT-SoVITS backend. Streaming is enabled when `req.stream` is true **and** the voice is not `"great_sage_dsp"` (a special DSP-tuned voice that requires post-processing). The payload includes `text_split_method: "cut1"`, `batch_size: 2`, and `parallel_infer: True` for throughput.

### Streaming Proxy (`_stream_backend_chunks`)

When streaming is active, the adapter opens a connection to the backend's `/tts` endpoint and yields 4096-byte chunks as they arrive, wrapping them in a `StreamingResponse`. The backend connection has a 90-second timeout.

### Health Endpoint (`/health`)

A GET endpoint returning a JSON status object with the node name (`orin-nano`), engine identifier (`gpt-sovits-v2-streaming`), active voice, reference audio filename, and current GPT/SoVITS weight filenames. Useful for monitoring and readiness probes.

---

## How It Is Deployed and Wired Together

### Deployment

The Ansible playbook `deploy_tts.yml` targets the `pi4-worker-01` host. It uses a `raw` task with privilege escalation (`doas` or `sudo`) to write service files and restart the process. The playbook also sets the system clock to a fixed date during deployment, ensuring deterministic timestamps.

### Network Topology

```
Client ──HTTP──▶ TTS Adapter (FastAPI, Orin Nano)
                       │
                       ├──▶ GPT-SoVITS v2 backend (127.0.0.1:9880)
                       │       ├── /tts              (synthesis)
                       │       ├── /set_gpt_weights  (hot-swap GPT model)
                       │       └── /set_sovits_weights (hot-swap SoVITS model)
                       │
                       └──▶ DSP config file (local disk)
```

The adapter and backend communicate over plain HTTP on localhost. The adapter is the only externally-facing component; the GPT-SoVITS backend is not exposed directly.

### Data Flow (Single Request)

1. **Client** POSTs to `/v1/audio/speech` with text and optional parameters.
2. **Adapter** normalizes cadence via regex.
3. **Adapter** loads the voice profile from disk (merged over defaults).
4. **Adapter** checks if backend weights need hot-swapping; if so, calls the backend's weight-set endpoints.
5. **Adapter** constructs the synthesis payload and sends it to `http://127.0.0.1:9880/tts`.
6. **Backend** returns audio (WAV). If streaming, the adapter relays chunks; otherwise it buffers and returns the full response.

### Key File Paths on Disk

| Path | Role |
|---|---|
| `/opt/gpt-sovits/custom_weights/best_voice_profile.json` | Runtime voice profile (editable without restart) |
| `/opt/raphael-multimodal/tts/kokoro/raphael_dsp.json` | DSP tuning parameters |
| `/opt/raphael-tts-dataset/train_sage/wavs/sage_0026_trim.wav` | Reference audio for voice cloning |
| `/opt/piper/server.py` | Secondary TTS server (Piper-based, deployed alongside) |

The adapter is designed for zero-downtime voice changes: edit the profile JSON, and the next request automatically picks up new weights or parameters without restarting the service.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 23:06 UTC.*
