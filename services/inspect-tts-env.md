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
- Applies custom **Raphael DSP**: a +4% pitch lift (via interpolation resampling) and an 11 ms harmonic shimmer echo at 18% wet mix for a crystalline tone.
- Uses tuned inference scales: `noise_scale=0.25` (deadpan), `length_scale=0.88` (crisp), `noise_w=0.30` (even cadence).
- Outputs 16-bit mono PCM WAV with a hand-crafted RIFF header.
- Exposes a `/health` endpoint for liveness checks.

Deployed via the `deploy_tts.yml` Ansible playbook, which writes `server.py` directly to `/opt/piper/` and restarts the service.

### GPT-SoVITS v2 Pipeline (`orin-nano`)

The heavyweight engine running on the Jetson Orin Nano. Components:

- **GPT-SoVITS backend** listens on `127.0.0.1:9880`, handling model inference with reference-audio voice cloning.
- **TTS Adapter** (`tts_adapter_server.py`) — a FastAPI sidecar that:
  - Exposes an OpenAI-compatible `/v1/audio/speech` endpoint.
  - Normalizes "Great Sage" cadence (e.g., `"Notice."` → `"Notice,"`).
  - Loads voice profile from `/opt/gpt-sovits/custom_weights/best_voice_profile.json`.
  - Syncs GPT and SoVITS weights to the backend via `set_gpt_weights` / `set_sovits_weights` API calls.
  - Streams audio chunks back to the caller.
  - Default reference clip: `sage_0026_trim.wav` ("Confirmed, analysis complete. It is a Hippokite herb…").
  - Applies `speed_factor=1.06` by default.

### Nightly Training Loop (`nightly_tts_trainer.py`)

A Python script on `orin-nano` that:

- Trims and prepares WAV files (highpass filter, silence removal, resample to 32 kHz mono via ffmpeg).
- Extracts MFCC profiles (20 coefficients, mean+std) using **librosa** for quality comparison.
- Evaluates the current model against **8 verified clips** and **3 benchmark prompts** by synthesizing audio through the GPT-SoVITS backend and comparing MFCC similarity.
- Tracks state in `/opt/raphael-tts-dataset/nightly_eval/state.json` and history in `history.jsonl`.
- Backs up previous weights to `/opt/gpt-sovits/custom_weights/backup_prev/`.

### Dataset Curation Scripts

- **`curate_refs.py`** and **`filter_pure_sage.py`** — fetched via `inspect-tts-env.yml` for auditing. These filter and prepare training clips for the Great Sage voice.

---

## 3. How It Is Deployed and Wired Together

### Ansible Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy_tts.yml` | `pi4-worker-01` | Writes Piper `server.py`, restarts service |
| `deploy-orin-kokoro.yml` | `orin-nano` | Deploys Kokoro TTS, restarts `raphael-tts` |
| `migrate-raphael-voice.yml` | `pi4-worker-01` | Retires legacy `raphael-tts` systemd unit |
| `inspect-tts-env.yml` | `orin-nano` | Fetches curation scripts for audit |

### Key Ports and Endpoints

- **Piper server** (`pi4-worker-01`): HTTP server on a configurable port; `/health` for liveness.
- **GPT-SoVITS backend** (`orin-nano`): `127.0.0.1:9880` — internal only, accessed by the adapter.
- **TTS Adapter** (`orin-nano`): FastAPI app exposing `/v1/audio/speech` (POST) and `/health` (GET).
- **Kokoro TTS** (`orin-nano`): Deployed via `deploy-orin-kokoro.yml`; health checked at `http://localhost:{{ tts_port }}/health`.

### Data Flow

1. **Inference path**: Client → TTS Adapter (`/v1/audio/speech`) → normalizes text → syncs weights to GPT-SoVITS backend (`:9880`) → streams WAV chunks back.
2. **Training path**: Nightly trainer → prepares WAVs → calls GPT-SoVITS backend for synthesis → computes MFCC similarity against verified clips → updates `state.json` and promotes/demotes weights.
3. **Legacy retirement**: `migrate-raphael-voice.yml` stops and disables the old `raphael-tts` systemd unit on `pi4-worker-01`, consolidating TTS to the Orin Nano pipeline.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 01:10 PM EST.*
