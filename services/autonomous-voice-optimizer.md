# Autonomous Voice Optimizer

## Overview

The Autonomous Voice Optimizer is a self-tuning pipeline that continuously improves the quality of the homelab's TTS voice — "Raphael" — by running nightly evaluation cycles, sweeping hyperparameter grids, retraining models, and promoting the best-performing configuration automatically. It lives in a single Python script (`autonomous_voice_optimizer.py`) and orchestrates multiple services, datasets, and model weights across the lab.

---

## What Is Installed and Configured

| Component | Path / Endpoint | Purpose |
|-----------|----------------|---------|
| GPT-SoVITS repo | `/opt/gpt-sovits/repo` | Core TTS model code |
| GPT-SoVITS venv | `/opt/gpt-sovits/venv/bin/python3` | Inference/training Python env |
| Dataset venv | `/opt/raphael-tts-dataset/venv/bin/python` | Dataset mining environment |
| Mining script | `/opt/raphael-tts-dataset/mine_and_align_sage.py` | Extract & align training audio |
| Training directory | `/opt/raphael-tts-dataset/train_sage` | WAVs, lists, experiment logs |
| Experiment logs | `…/train_sage/logs/raphael_sage/` | Per-experiment checkpoints |
| Custom weights | `/opt/gpt-sovits/custom_weights` | Promoted model weight files |
| Voice profile | `…/custom_weights/best_voice_profile.json` | JSON snapshot of best config |
| Nightly eval dir | `/opt/raphael-tts-dataset/nightly_eval` | Eval WAVs and history |
| History log | `…/nightly_eval/history.jsonl` | JSONL record of every run |
| TTS backend API | `127.0.0.1:9880` | Running GPT-SoVITS inference |

---

## What Each Component Does (Plain English)

### 1. Dataset Mining (`mine_and_align_sage.py`)

Runs in its own virtualenv and extracts clean speech segments from source audio, aligning them into WAV files and a training list (`sage_train.list`) that GPT-SoVITS consumes during fine-tuning.

### 2. Nightly Evaluation Cycle

The optimizer script synthesizes three benchmark prompts via the TTS backend at `127.0.0.1:9880`, then scores each output using:

- **Word accuracy** — a dynamic-programming edit-distance metric comparing expected vs. actual transcription.
- **Audio fingerprinting** — a log-mel-band spectral vector computed from the generated WAV, compared against a reference fingerprint to detect drift or degradation.

Results are appended to `history.jsonl` for longitudinal tracking.

### 3. Hyperparameter Sweep & Retraining

When evaluation detects a regression or a new opportunity, the optimizer launches a grid search over GPT-SoVITS training hyperparameters (learning rate, batch size, epochs, etc.). Each experiment writes checkpoints under `…/logs/raphael_sage/`. The best-performing run's weights are promoted to `/opt/gpt-sovits/custom_weights` and a `best_voice_profile.json` snapshot is saved.

### 4. Service Control

The script manages the GPT-SoVITS inference service via `systemctl` (through a `svc_ctl` helper), restarting it after weight promotion so the new model goes live immediately.

---

## How It Is Deployed and Wired Together

### Data Flow

1. **Mining** → produces WAVs + `sage_train.list` in `/opt/raphael-tts-dataset/train_sage/`.
2. **Training** → GPT-SoVITS reads the list, writes checkpoints to `logs/raphael_sage/`.
3. **Evaluation** → optimizer hits `127.0.0.1:9880` (GPT-SoVITS inference API), synthesizes benchmark prompts, scores outputs.
4. **Promotion** → best weights copied to `custom_weights/`, profile JSON updated, service restarted.

### Key Ports & Endpoints

- **`127.0.0.1:9880`** — GPT-SoVITS inference backend. The optimizer POSTs synthesis requests here during nightly eval.

### Environment & Dependencies

- The script sets `PYTHONPATH` to include both the repo root and `GPT_SoVITS/` subdirectory so imports resolve correctly.
- Two separate virtualenvs are used: one for GPT-SoVITS inference/training (`/opt/gpt-sovits/venv`) and one for dataset mining (`/opt/raphael-tts-dataset/venv`), preventing dependency conflicts.
- Audio fingerprinting uses NumPy for FFT-based spectral analysis (25ms frames, 10ms hop, 24 log-mel bands).

### Related: Kokoro TTS on Orin

The homelab also runs a **Kokoro-82M** TTS engine deployed via `deploy-orin-kokoro.yml`. It exposes:

- `GET /health` — returns engine status and DSP config.
- `POST /v1/audio/speech` — OpenAI-compatible synthesis endpoint accepting `input`, `voice`, and `response_format` fields.

This is a separate service from the GPT-SoVITS pipeline and serves as an alternative/fallback voice engine.

### Related: Training Pipeline on Z170N

The `deploy_raphael_train_z170n.yml` playbook handles the heavier training workload, including:

- Audio preprocessing via `ffmpeg` (silence removal, loudness normalization to -16 LUFS, mono 22050 Hz).
- Speaker verification using **ECAPA-TDNN** (SpeechBrain) to filter non-Raphael audio.
- Transcription alignment via **faster-whisper** for accurate text-audio pairing.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 05:17 AM EST.*
