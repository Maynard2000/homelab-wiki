# TTS Adapter Server

## Overview

The **TTS Adapter Server** is a FastAPI-based sidecar service running on the **Orin Nano** node. It acts as an intelligent intermediary between OpenAI-compatible speech API clients and a **GPT-SoVITS v2** voice-synthesis backend. The service exposes a `/v1/audio/speech` endpoint that mirrors the OpenAI TTS API shape, making it a drop-in replacement for any client that expects that interface. Its job is to normalize text cadence, manage voice-profile configuration, synchronize model weights on the backend, and proxy synthesis requests — with optional streaming support.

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
| `prompt_text` | *"Confirmed, analysis complete…"* | Seed text matching reference audio |
| `top_k` | `5` | Sampling parameter for synthesis |
| `top_p` | `0.85` | Nucleus sampling threshold |
| `temperature` | `0.55` | Creativity/randomness control |
| `speed_factor` | `1.06` | Slight speed-up for natural cadence |

If the profile file exists on disk, its keys override the defaults. This allows runtime voice changes without code edits.

### Weight Synchronizer (`sync_backend_weights`)

Before each synthesis call, the adapter checks whether the GPT or SoVITS weight paths in the profile have changed since the last request. If a new weight file is detected on disk, it calls the GPT-SoVITS backend's `/set_gpt_weights` or `/set_sovits_weights` endpoint via HTTP GET with a `weights_path` query parameter. This hot-swaps model weights without restarting either service.

### Cadence Normalizer (`normalize_sage_cadence`)

Applies regex-based text cleanup to match the Great Sage's speech patterns:

- Collapses multiple whitespace into single spaces.
- Converts leading keywords like `Notice.`, `Confirmed.`, `Warning.` into comma-separated form (`Notice, …`) for smoother prosody.

### Synthesis Endpoint (`POST /v1/audio/speech`)

Accepts a `SpeechRequest` (Pydantic model) with fields:

- `input` — text to synthesize
- `voice` — defaults to `"great_sage"`
- `response_format` — defaults to `"wav"`
- `speed` — optional override
- `stream` — defaults to `True`

The handler normalizes the text, syncs weights, then proxies the request to the GPT-SoVITS backend at `127.0.0.1:9880`. When `stream=True`, it returns a `StreamingResponse` that yields 4096-byte chunks from the backend. Otherwise it buffers the full response and returns a single `audio/wav` payload.

### Health Endpoint (`GET /health`)

Returns a JSON status object including the node name, engine version, active voice profile, and current weight filenames. Used by the deployment playbook for post-deploy verification.

---

## How It Is Deployed and Wired Together

### Deployment Playbook

The service is deployed via **`deploy-orin-kokoro.yml`**, an Ansible playbook targeting the Orin Nano. Key tasks:

1. Writes the `tts_adapter_server.py` source to disk.
2. Restarts the `raphael-tts` systemd unit.
3. Polls `http://localhost:<tts_port>/health` (up to 5 retries, 1s delay) until HTTP 200 is returned.
4. Prints the health JSON for confirmation.

### Systemd Unit

The service runs as **`raphael-tts`** — a systemd unit that manages the FastAPI process lifecycle (start, restart, stop). The playbook uses `ansible.builtin.systemd` with `state: restarted` to apply changes.

### Network Topology

```
Client → Orin Nano :<tts_port> → GPT-SoVITS v2 @ 127.0.0.1:9880
```

The adapter listens on a configurable port (set via environment or playbook variable `tts_port`). It communicates with the GPT-SoVITS backend over loopback, keeping inference traffic local to the Orin Nano.

### Legacy Retirement

The `migrate-raphael-voice.yml` playbook explicitly targets `pi4-worker-01` to stop and disable the old `raphael-tts` service there, ensuring no duplicate TTS instances remain in the cluster.

### Environment Variables

| Variable | Default | Purpose |
|---|---|---|
| `SOVITS_HOST` | `127.0.0.1` | Backend synthesis host |
| `SOVITS_PORT` | `9880` | Backend synthesis port |

These allow the adapter to be pointed at a remote GPT-SoVITS instance if needed, though the default configuration keeps everything on-node.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 08:26 AM EST.*
