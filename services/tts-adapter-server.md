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

Before each synthesis request, the adapter checks whether the GPT or SoVITS model weights referenced in the profile have changed since the last request. If a new weight path is detected and the file exists on disk, it calls the GPT-SoVITS backend's `/set_gpt_weights` or `/set_sovits_weights` HTTP endpoints to hot-swap the model. This means you can change the active voice model at runtime by editing the profile JSON — no restart required. The adapter tracks the currently loaded weights in an in-memory dictionary (`_loaded_weights`) and only issues a swap when the path actually differs.

### Cadence Normalizer (`normalize_sage_cadence`)

A lightweight regex pass that cleans up incoming text before synthesis. It collapses whitespace and rewrites leading status words like "Notice." or "Confirmed." into a comma-separated form ("Notice, …") so the TTS model produces a more natural conversational cadence rather than a robotic announcement style.

### Synthesis Endpoint (`/v1/audio/speech`)

The main POST handler. It accepts a `SpeechRequest` Pydantic model with these fields:

| Field | Type | Default | Notes |
|---|---|---|---|
| `input` | `str` | required | Text to synthesize |
| `voice` | `str` | `"great_sage"` | Voice identifier |
| `response_format` | `str` | `"wav"` | Output format |
| `speed` | `float \| None` | `None` | Overrides profile speed if set |
| `stream` | `bool` | `True` | Enable streaming response |

The handler normalizes the text, loads the voice profile, syncs weights, then builds a JSON payload for the GPT-SoVITS backend at `http://{BACKEND_HOST}:{BACKEND_PORT}/tts`. The payload includes all synthesis parameters (`top_k`, `top_p`, `temperature`, `speed_factor`, `text_split_method: "cut1"`, `batch_size: 2`, `parallel_infer: True`). Streaming is enabled unless the voice is `"great_sage_dsp"` — in that case the adapter buffers the full response.

### Streaming Proxy (`_stream_backend_chunks`)

When streaming is active, the adapter opens a connection to the backend and yields 4096-byte chunks as they arrive, wrapping them in a `StreamingResponse`. This gives the client audio progressively rather than waiting for the full synthesis to complete.

### Health Endpoint (`/health`)

A GET endpoint returning a JSON status object with the node name, engine version, active voice, reference audio filename, and current GPT/SoVITS weight basenames. Useful for monitoring and readiness probes.

---

## How It Is Deployed and Wired Together

### Deployment

The Ansible playbook `deploy_tts.yml` targets the `pi4-worker-01` host. It uses a raw task with privilege escalation (`doas` or `sudo`) to write service files and restart the process. The playbook also sets the system clock to a fixed date during deployment, ensuring deterministic timestamp behavior.

### Network Topology

```
Client ──HTTP──▶ TTS Adapter (FastAPI, Orin Nano)
                      │
                      ├── /v1/audio/speech ──▶ GPT-SoVITS v2 (127.0.0.1:9880)
                      │                              └── /tts (synthesis)
                      │                              └── /set_gpt_weights (hot-swap)
                      │                              └── /set_sovits_weights (hot-swap)
                      ├── /health (status)
                      └── reads: best_voice_profile.json, raphael_dsp.json
```

The adapter and GPT-SoVITS backend run on the same node (localhost), communicating over HTTP on port 9880. The adapter itself is the public-facing service that clients hit.

### Data Flow (Request Lifecycle)

1. Client POSTs to `/v1/audio/speech` with text and optional parameters.
2. `normalize_sage_cadence` cleans the text.
3. `load_voice_profile` reads the JSON profile (or falls back to defaults).
4. `sync_backend_weights` hot-swaps model weights if the profile references new paths.
5. A JSON payload is constructed with all synthesis parameters.
6. The adapter POSTs to the backend's `/tts` endpoint.
7. If streaming: chunks are yielded back to the client as a `StreamingResponse`. If not: the full WAV is returned as a single `Response`.

### Key File Paths

| Path | Role |
|---|---|
| `/opt/gpt-sovits/custom_weights/best_voice_profile.json` | Runtime voice configuration |
| `/opt/raphael-multimodal/tts/kokoro/raphael_dsp.json` | DSP post-processing config |
| `/opt/raphael-tts-dataset/train_sage/wavs/sage_0026_trim.wav` | Reference audio for voice cloning |

### Environment Variables

| Variable | Default | Purpose |
|---|---|---|
| `SOVITS_HOST` | `127.0.0.1` | GPT-SoVITS backend hostname |
| `SOVITS_PORT` | `9880` | GPT-SoVITS backend port |

The adapter is designed to be resilient: missing profile files, weight-sync failures (returning 502), and empty inputs (returning 400) are all handled gracefully without crashing the service.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 13:19 UTC.*
