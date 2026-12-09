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

- **Word Accuracy** — a dynamic-programming edit-distance metric comparing expected vs. actual transcribed words.
- **Audio Fingerprinting** — a log-mel-band spectral vector computed from the generated WAV, used to detect drift or degradation between model versions.

Results are appended to `history.jsonl` for longitudinal tracking.

### 3. Hyperparameter Sweep & Retraining

The script iterates over a grid of GPT-SoVITS training hyperparameters (learning rate, batch size, epochs, etc.), invoking training via the GPT-SoVITS venv. Each experiment writes checkpoints to `…/logs/raphael_sage/`. After training completes, the best-performing checkpoint's weights are copied into `/opt/gpt-sovits/custom_weights` and a `best_voice_profile.json` snapshot is written.

### 4. Service Control

The script uses `sudo systemctl` to restart the TTS backend service after promoting new weights, ensuring the live inference endpoint picks up the latest model without manual intervention.

### 5. Kokoro TTS Engine (Orin Node)

Deployed via `deploy-orin-kokoro.yml`, a FastAPI service runs the Kokoro-82M model on the Orin node. It exposes:

- `GET /health` — returns engine status, active voice, and DSP config.
- `POST /v1/audio/speech` — accepts a `SpeechRequest` (text input, voice name, response format) and returns synthesized WAV audio with peak-normalized stereo output.

This serves as a lightweight, low-latency TTS option alongside the heavier GPT-SoVITS pipeline.

### 6. Training Data Pipeline (Z170N Node)

Deployed via `deploy_raphael_train_z170n.yml`, this playbook runs a multi-stage audio preparation pipeline:

- **Normalization** — ffmpeg applies silence removal (`-32dB` threshold), loudness normalization (`-16 LUFS`), and resamples to mono 22050 Hz.
- **Speaker Filtering** — ECAPA-TDNN (SpeechBrain) classifies speaker embeddings to isolate the target voice.
- **Transcription** — faster-whisper generates aligned text for training pairs.

---

## How It Is Deployed and Wired Together

### Data Flow

```
Source Audio → mine_and_align_sage.py → sage_train.list + wavs/
                                              ↓
                              GPT-SoVITS Training (venv)
                                              ↓
                              logs/raphael_sage/ checkpoints
                                              ↓
                    autonomous_voice_optimizer.py evaluates
                                              ↓
                    custom_weights/ + best_voice_profile.json
                                              ↓
                    systemctl restart → 127.0.0.1:9880 live
```

### Key Ports and Endpoints

- **`127.0.0.1:9880`** — GPT-SoVITS inference API on the training node. The optimizer script calls this to synthesize benchmark prompts during evaluation.
- **Orin Kokoro API** — FastAPI service on the Orin node exposing `/v1/audio/speech` for lightweight synthesis requests.

### Deployment Mechanism

- **GPT-SoVITS stack** — managed directly on the training node; the optimizer script invokes `subprocess.run` with the appropriate venv Python binary and sets `PYTHONPATH` to include both the repo root and `GPT_SoVITS` subdirectory.
- **Kokoro (Orin)** — deployed via Ansible playbook `deploy-orin-kokoro.yml`.
- **Training pipeline (Z170N)** — deployed via Ansible playbook `deploy_raphael_train_z170n.yml`, which installs dependencies and runs the audio preparation stages.

### Environment and Dependencies

The optimizer script imports `numpy`, `yaml`, and standard library modules (`wave`, `urllib`, `subprocess`, `itertools`). It relies on two separate virtualenvs — one for GPT-SoVITS inference/training and one for dataset mining — keeping dependency trees isolated. The `run_cmd` helper propagates `PYTHONPATH` and optional extra environment variables into each subprocess invocation, ensuring the correct module resolution regardless of the caller's working directory.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 05:43 PM EST.*
