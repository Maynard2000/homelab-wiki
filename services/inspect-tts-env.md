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
- Applies a custom **Raphael DSP** post-processing chain:
  - **+4% pitch lift** for a youthful, crystalline tone.
  - **11ms harmonic shimmer** (18% wet mix) for a subtle "Voice of the World" echo effect.
- Uses tuned synthesis scales: `noise_scale=0.25` (deadpan), `length_scale=0.88` (crisp), `noise_w=0.30` (even cadence).
- Exposes a `/health` endpoint and returns WAV audio on synthesis requests.

### GPT-SoVITS v2 Backend (`orin-nano`, port 9880)

The heavy-lift neural TTS engine running on the Orin Nano's GPU. It accepts JSON payloads with text, reference audio, and generation parameters (`top_k`, `top_p`, `temperature`). The nightly trainer (`nightly_tts_trainer.py`) drives this backend for evaluation and training.

### TTS Adapter Sidecar (`tts_adapter_server.py` on orin-nano)

A **FastAPI** reverse-proxy that sits in front of the GPT-SoVITS backend. It:

- Normalizes "Great Sage" speech cadence (e.g., `"Notice."` → `"Notice,"`).
- Loads a voice profile from `/opt/gpt-sovits/custom_weights/best_voice_profile.json` with defaults pointing to reference clip `sage_0026_trim.wav`.
- Syncs GPT and SoVITS weights to the backend via `set_gpt_weights` / `set_sovits_weights` endpoints.
- Streams audio chunks back to callers via `/v1/audio/speech`.
- Exposes `/health` reporting engine, voice, and active weight filenames.

### Nightly TTS Trainer (`nightly_tts_trainer.py` on orin-nano)

A Python script that runs a nightly training/evaluation loop:

- **Prepares WAVs** via `ffmpeg` (highpass filter, silence removal, resample to 32kHz mono).
- **Extracts MFCC profiles** using `librosa` for voice similarity scoring.
- **Evaluates** the current model against 8 verified reference clips and 3 benchmark prompts by calling the GPT-SoVITS backend at `127.0.0.1:9880`.
- Manages weight backups in `/opt/gpt-sovits/custom_weights/backup_prev/` and tracks state in `nightly_eval/state.json` and `history.jsonl`.

### Dataset Curation Scripts (`orin-nano`)

- **`curate_refs.py`** and **`filter_pure_sage.py`** — scripts for filtering and curating training reference audio. Retrieved via the `inspect-tts-env.yml` Ansible playbook for inspection.

---

## 3. How It Is Deployed and Wired Together

### Ansible Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy_tts.yml` | `pi4-worker-01` | Writes `server.py`, restarts service |
| `deploy-orin-kokoro.yml` | `orin-nano` | Deploys Kokoro TTS, restarts `raphael-tts` |
| `inspect-tts-env.yml` | `orin-nano` | Fetches curation scripts for audit |
| `migrate-raphael-voice.yml` | `pi4-worker-01` | Retires legacy `raphael-tts` systemd unit |

### Service Details

- **pi4-worker-01**: The legacy `raphael-tts` systemd unit is stopped and disabled via `migrate-raphael-voice.yml`. The Piper server runs standalone via `server.py`.
- **orin-nano**: The `raphael-tts` systemd service is managed by `deploy-orin-kokoro.yml`, which restarts it and verifies health at `http://localhost:<tts_port>/health` with up to 5 retries.

### Data Flow

1. **Training pipeline**: `nightly_tts_trainer.py` → GPT-SoVITS backend (`:9880`) → evaluates against verified clips → updates weights in `custom_weights/`.
2. **Inference pipeline**: Caller → TTS Adapter (`/v1/audio/speech`) → syncs weights → GPT-SoVITS backend (`:9880`) → streams WAV back.
3. **Lightweight fallback**: Caller → Piper server on `pi4-worker-01` → ONNX inference + Raphael DSP → WAV response.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 04:16 PM EST.*
