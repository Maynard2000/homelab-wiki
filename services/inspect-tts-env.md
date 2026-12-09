# TTS Environment Inspector

## Overview

The TTS environment is a multi-node voice synthesis stack spanning two machines: **pi4-worker-01** (a Raspberry Pi 4) and **orin-nano** (an NVIDIA Jetson Orin Nano). It delivers a custom voice called **"Great Sage"** through two independent engines — a lightweight ONNX-based Piper server on the Pi 4 and a heavier GPT-SoVITS v2 pipeline on the Orin Nano — orchestrated entirely through Ansible playbooks and a nightly Python training loop.

---

## 1. What Is Installed and Configured

| Component | Host | Path / Location |
|---|---|---|
| Piper TTS server (custom DSP) | `pi4-worker-01` | `/opt/piper/server.py` |
| Piper voice model | `pi4-worker-01` | `/opt/piper/voices/en_US-amy-medium.onnx` (+ `.json`) |
| GPT-SoVITS repo & venv | `orin-nano` | `/opt/gpt-sovits/repo`, `/opt/gpt-sovits/venv` |
| Raphael TTS dataset & curation venv | `orin-nano` | `/opt/raphael-tts-dataset/` |
| Training WAVs & logs | `orin-nano` | `/opt/raphael-tts-dataset/train_sage/` |
| Custom weights & backups | `orin-nano` | `/opt/gpt-sovits/custom_weights/` |
| Nightly eval outputs & state | `orin-nano` | `/opt/raphael-tts-dataset/nightly_eval/` |
| TTS adapter (FastAPI sidecar) | `orin-nano` | `tts_adapter_server.py` |
| Kokoro TTS deployment | `orin-nano` | Deployed via `deploy-orin-kokoro.yml` |
| Dataset curation scripts | `orin-nano` | `curate_refs.py`, `filter_pure_sage.py` |

---

## 2. What Each Service Does

### Piper TTS Server (`server.py` on pi4-worker-01)

A self-contained Python HTTP server providing text-to-speech using the **Piper ONNX model** (`en_US-amy-medium`). It:

- Converts input text to IPA phonemes via **espeak-ng**, maps them to model IDs using the voice config's `phoneme_id_map`.
- Runs inference through **onnxruntime** with `CPUExecutionProvider`.
- Applies custom **Raphael DSP**: a +4% pitch lift for a crystalline tone, plus an 11 ms harmonic shimmer echo at 18% wet mix.
- Uses tuned inference scales: `noise_scale=0.25` (deadpan), `length_scale=0.88` (crisp), `noise_w=0.30` (even cadence).
- Outputs 16-bit mono PCM wrapped in a WAV header.
- Exposes a `/health` endpoint for liveness checks.

### GPT-SoVITS v2 Backend (`orin-nano`, port 9880)

The heavier synthesis engine running on the Orin Nano's GPU. It accepts JSON payloads with text, reference audio, and generation parameters (`top_k`, `top_p`, `temperature`). It supports hot-swapping GPT and SoVITS weights via `set_gpt_weights` and `set_sovits_weights` endpoints.

### TTS Adapter Sidecar (`tts_adapter_server.py` on orin-nano)

A **FastAPI** reverse-proxy that sits in front of the GPT-SoVITS backend. It:

- Normalizes "Great Sage" cadence (e.g., `"Notice."` → `"Notice,"`).
- Loads a voice profile from `/opt/gpt-sovits/custom_weights/best_voice_profile.json` with defaults (speed 1.06, temperature 0.55).
- Syncs backend weights on each request if they've changed.
- Streams audio chunks back to the caller from `SOVITS_HOST:SOVITS_PORT` (default `127.0.0.1:9880`).
- Exposes `/health` and `/v1/audio/speech` endpoints.

### Nightly Training Loop (`nightly_tts_trainer.py` on orin-nano)

A Python script that runs nightly to fine-tune the Great Sage voice:

- **Prepares** training WAVs via ffmpeg (highpass filter, silence trimming, resample to 32 kHz mono).
- **Evaluates** the current model against benchmark prompts by calling the GPT-SoVITS backend at `127.0.0.1:9880`.
- Extracts **MFCC profiles** (librosa, 20 coefficients) for audio similarity scoring.
- Tracks state in `nightly_eval/state.json` and history in `nightly_eval/history.jsonl`.
- Manages weight backups in `/opt/gpt-sovits/custom_weights/backup_prev/`.
- Uses a set of **verified reference clips** (8 clips with known-correct transcripts) as ground truth.

---

## 3. Deployment & Wiring

### Ansible Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy_tts.yml` | `pi4-worker-01` | Writes `server.py`, restarts service |
| `deploy-orin-kokoro.yml` | `orin-nano` | Deploys Kokoro TTS, restarts `raphael-tts` |
| `migrate-raphael-voice.yml` | `pi4-worker-01` | Retires legacy `raphael-tts` systemd unit |
| `inspect-tts-env.yml` | `orin-nano` | Fetches curation scripts for audit |

### Service Lifecycle

- **pi4-worker-01**: The legacy `raphael-tts` systemd unit is **stopped and disabled** via `migrate-raphael-voice.yml`. The Piper server runs standalone via `deploy_tts.yml`.
- **orin-nano**: The `raphael-tts` systemd unit is **restarted** after Kokoro deployment. The GPT-SoVITS backend listens on port **9880**; the adapter sidecar proxies to it.

### Data Flow

1. **Client request** → TTS Adapter (`/v1/audio/speech`) on orin-nano.
2. Adapter normalizes text, syncs weights, forwards to GPT-SoVITS at `127.0.0.1:9880`.
3. GPT-SoVITS synthesizes audio using current weights + reference clip.
4. Adapter streams WAV response back to client.
5. **Nightly**: trainer evaluates model, updates weights if improved, backs up previous best.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 06:57 AM EST.*
