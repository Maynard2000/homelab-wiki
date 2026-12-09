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

### 2. Evaluation & Benchmarking

The optimizer synthesizes three fixed benchmark prompts via the TTS backend at `127.0.0.1:9880`. Each generated WAV is scored using:

- **Word accuracy** — a dynamic-programming edit-distance metric comparing expected vs. actual transcription.
- **Audio fingerprinting** — a 24-band log-spectral mean/std vector computed from the output WAV, used to detect drift or regression against a reference fingerprint.

Results are appended to `history.jsonl` for longitudinal tracking.

### 3. Hyperparameter Sweep & Retraining

The script iterates over a grid of GPT-SoVITS training hyperparameters (learning rate, batch size, epochs, etc.), invoking the training pipeline via `subprocess.run` with the GPT-SoVITS venv. Each experiment writes checkpoints to `…/logs/raphael_sage/`.

### 4. Promotion Logic

After scoring all experiments, the optimizer promotes the best-performing weights to `/opt/gpt-sovits/custom_weights` and writes `best_voice_profile.json` — a JSON snapshot capturing the winning hyperparameters and model paths.

---

## How It Is Deployed and Wired Together

### Execution Model

The optimizer is a standalone Python 3 script invoked (typically via cron or a systemd timer). It manages service lifecycle internally using `sudo systemctl` calls through the `svc_ctl` helper, restarting the TTS backend between experiments as needed.

### Key Data Flows

- **Source audio** → `mine_and_align_sage.py` → `train_sage/wavs/` + `sage_train.list`
- **Training** → GPT-SoVITS repo via `/opt/gpt-sovits/venv/bin/python3` → experiment checkpoints in `logs/raphael_sage/`
- **Evaluation** → HTTP POST to `127.0.0.1:9880` (TTS backend) → WAV output → fingerprint + word-accuracy scoring
- **Promotion** → best weights copied to `custom_weights/` → `best_voice_profile.json` updated

### Environment & Dependencies

- `PYTHONPATH` is set to include both the repo root and `GPT_SoVITS/` subdirectory for every subprocess call.
- The script uses only standard-library modules (`subprocess`, `json`, `wave`, `urllib`) plus `numpy` and `yaml` — no heavy ML frameworks at the orchestration layer.
- Audio fingerprinting operates on raw PCM via Python's `wave` module, avoiding external audio libraries.

### Related Services

The Kokoro TTS engine (deployed via `deploy-orin-kokoro.yml`) exposes a compatible `/v1/audio/speech` endpoint with a `/health` check, serving as an alternative or fallback synthesis backend. The training pipeline on Z170N (`deploy_raphael_train_z170n.yml`) handles dataset preparation including ECAPA-TDNN speaker filtering and faster-whisper transcription for quality control.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 02:35 PM EST.*
