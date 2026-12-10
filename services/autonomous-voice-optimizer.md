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

The optimizer synthesizes three benchmark prompts through the live TTS backend (`127.0.0.1:9880`), then scores each output using:

- **Word Accuracy** — a dynamic-programming edit-distance metric comparing expected vs. actual transcription.
- **Fingerprint Similarity** — a 48-dimensional spectral vector (24 log-mel band means + standard deviations) derived from the generated WAV, compared via cosine similarity against a reference fingerprint.

Results are appended to `history.jsonl` for trend tracking.

### 3. Hyperparameter Grid Sweep

The script iterates over combinations of GPT-SoVITS training hyperparameters (learning rate, batch size, epochs, etc.) using `itertools`. Each trial trains a new experiment under `logs/raphael_sage/`, evaluates it, and records the score.

### 4. Model Promotion

When a trial outperforms the current best, the optimizer:

1. Copies the winning checkpoint weights into `/opt/gpt-sovits/custom_weights`.
2. Writes a `best_voice_profile.json` snapshot.
3. Restarts the TTS backend via `systemctl` (`svc_ctl("restart", …)`) so the new weights take effect.

### 5. Kokoro Fallback TTS (Orin Node)

A separate Kokoro-82M engine runs on the Orin node, exposed via a FastAPI service:

- **`GET /health`** — returns engine status, active voice, and DSP config.
- **`POST /v1/audio/speech`** — accepts a `SpeechRequest` (text input, voice name, response format) and returns synthesized WAV audio with peak-normalized stereo output.

This serves as a lightweight fallback or comparison engine alongside the heavier GPT-SoVITS pipeline.

---

## How It Is Deployed and Wired Together

### Deployment

The training pipeline is deployed via the Ansible playbook `deploy_raphael_train_z170n.yml`, which:

- Runs `ffmpeg` to normalize and silence-trim source audio (`loudnorm=I=-16:TP=-1.0`, 22050 Hz mono).
- Installs ECAPA-TDNN speaker verification (SpeechBrain) and `faster-whisper` for transcription-based filtering.
- Sets up the training directory structure and virtualenvs.

The Orin Kokoro engine is deployed via `deploy-orin-kokoro.yml`.

### Service Control

The optimizer manages the TTS backend through systemd:

```python
def svc_ctl(action: str, unit: str) -> None:
    subprocess.run(["sudo", "/bin/systemctl", action, unit], check=True)
```

This allows the script to restart the inference server after promoting new weights without manual intervention.

### Data Flow

1. **Mining** → produces WAVs + `sage_train.list` in `/opt/raphael-tts-dataset/train_sage/`.
2. **Training** → GPT-SoVITS reads the list, writes checkpoints to `logs/raphael_sage/`.
3. **Evaluation** → optimizer calls `127.0.0.1:9880`, synthesizes benchmark prompts, scores outputs.
4. **Promotion** → best weights copied to `custom_weights/`, profile JSON updated, backend restarted.
5. **History** → every run's metrics appended to `nightly_eval/history.jsonl` for longitudinal analysis.

### Key Ports and Paths

- **TTS Inference**: `127.0.0.1:9880` (GPT-SoVITS backend)
- **Kokoro API**: FastAPI on Orin node (`/v1/audio/speech`, `/health`)
- **PYTHONPATH**: set to `/opt/gpt-sovits/repo` + `GPT_SoVITS` subdirectory for all subprocess calls

The entire system runs as a single script with no external scheduler dependency — it can be invoked manually or via cron for nightly cycles.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 09:29 PM EST.*
