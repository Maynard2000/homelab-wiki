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

The optimizer script synthesizes three benchmark prompts through the TTS backend at `127.0.0.1:9880`, then scores each output using:

- **Word Accuracy** — a dynamic-programming edit-distance metric comparing expected vs. actual transcribed words.
- **Audio Fingerprinting** — a log-mel-band spectral vector (24 bands, mean + std) computed via short-time FFT with Hann windowing, used to detect drift or degradation between runs.

Results are appended to `history.jsonl` for longitudinal tracking.

### 3. Hyperparameter Sweep & Retraining

The script iterates over a grid of GPT-SoVITS training hyperparameters (learning rate, batch size, epochs, etc.), launching training runs via the GPT-SoVITS venv. Each experiment writes checkpoints to `…/logs/raphael_sage/`. After training, the optimizer evaluates each candidate and promotes the best weights to `/opt/gpt-sovits/custom_weights`, updating `best_voice_profile.json`.

### 4. Service Control

The script manages the TTS backend systemd unit via `sudo systemctl` calls (`svc_ctl` helper), restarting the service after weight promotion so the new model goes live immediately.

---

## How It Is Deployed and Wired Together

### Data Flow

```
Source Audio
  → mine_and_align_sage.py (dataset venv)
    → train_sage/wavs/ + sage_train.list
      → GPT-SoVITS training (GPT-SoVITS venv)
        → logs/raphael_sage/ checkpoints
          → Nightly eval (benchmark prompts → 127.0.0.1:9880)
            → Score: word accuracy + fingerprint drift
              → Promote best → custom_weights/
                → systemctl restart → live TTS
```

### Key Ports & Endpoints

- **TTS Backend**: `127.0.0.1:9880` — the running GPT-SoVITS inference server. The optimizer hits this locally for synthesis during evaluation.
- **Kokoro TTS (Orin node)**: Deployed via `deploy-orin-kokoro.yml`, exposing `/health` and `/v1/audio/speech` endpoints with the `kokoro-82m` engine and `af_aoede` voice. Includes DSP peak normalization (clipping at 0.96) and stereo-to-int16 conversion.

### Training Pipeline (Z170N)

The `deploy_raphael_train_z170n.yml` playbook handles the full training data preparation:

- **Audio normalization** via `ffmpeg` — silence removal (`-32dB` threshold), loudness normalization (`I=-16 LUFS`, `TP=-1.0`), resampled to mono 22050 Hz.
- **Speaker verification** using SpeechBrain's ECAPA-TDNN (`spkrec-ecapa-voxceleb`) to filter out non-Raphael speakers.
- **Transcription** via `faster-whisper` for alignment and quality scoring.

### Environment & Dependencies

- `PYTHONPATH` is set to include both `REPO_ROOT` and `GPT_SoVITS` subdirectory for module resolution.
- All subprocess calls use `check=True` — any failure halts the pipeline.
- The script uses only standard library + `numpy` + `pyyaml`, keeping the dependency footprint minimal for reliability.

### Orchestration Model

The optimizer is a single-pass script (not a daemon). It is invoked on a schedule (cron or systemd timer), runs one full cycle — mine → train → evaluate → promote — and exits. The `history.jsonl` file serves as the persistent state across runs, enabling trend analysis and regression detection over time.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 08:23 AM EST.*
