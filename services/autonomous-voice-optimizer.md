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

Runs in its own virtualenv and extracts clean speech segments from source audio, aligning them into WAV files and a training list (`sage_train.list`). This is the raw material the model trains on.

### 2. Nightly Evaluation Cycle

The optimizer synthesizes three benchmark prompts through the live TTS backend at `127.0.0.1:9880`, then scores each output using:

- **Word accuracy** — a Levenshtein-distance-based word error rate against the expected text.
- **Audio fingerprinting** — a log-mel-band spectral vector computed via NumPy FFT, used to detect drift or degradation between runs.

Results are appended to `history.jsonl` so trends are tracked over time.

### 3. Hyperparameter Grid Sweep

The script iterates over combinations of training hyperparameters (using `itertools`), launching GPT-SoVITS training runs into the experiment log directory. Each run produces checkpoints under `…/logs/raphael_sage/`.

### 4. Promotion Logic

After evaluation, the best-performing configuration's weights are copied into `/opt/gpt-sovits/custom_weights`, and a `best_voice_profile.json` snapshot is written. The TTS backend picks up the new weights on its next load.

### 5. Kokoro Fallback Engine

A secondary TTS engine (Kokoro-82M) is deployed via the `deploy-orin-kokoro.yml` playbook. It exposes:

- `GET /health` — returns engine status, voice ID (`af_aoede`), and DSP config.
- `POST /v1/audio/speech` — synthesizes speech from text input.

This serves as a lightweight fallback or comparison voice alongside the primary GPT-SoVITS pipeline.

### 6. Training Data Pipeline (Z170N)

The `deploy_raphael_train_z170n.yml` playbook handles advanced data preparation:

- **Audio normalization** — `ffmpeg` with silence removal and loudness normalization (`loudnorm=I=-16:TP=-1.0`), resampled to 22050 Hz mono.
- **Speaker verification** — ECAPA-TDNN classifier (SpeechBrain) filters out non-Raphael speakers.
- **Transcription** — `faster-whisper` generates aligned transcripts for training pairs.

---

## How It Is Deployed and Wired Together

### Service Control

The optimizer manages systemd units directly via `sudo systemctl` calls (the `svc_ctl` helper function). It restarts the TTS backend when new weights are promoted.

### Data Flow

```
Source Audio
  → mine_and_align_sage.py (dataset venv)
    → train_sage/wavs/ + sage_train.list
      → GPT-SoVITS training (gpt-sovits venv)
        → logs/raphael_sage/ checkpoints
          → nightly eval via 127.0.0.1:9880
            → history.jsonl scoring
              → promote best → custom_weights/
```

### Key Ports and Endpoints

- **`127.0.0.1:9880`** — GPT-SoVITS inference API (local only). The optimizer POSTs benchmark text here and receives WAV responses for scoring.
- **Kokoro engine** — deployed on Orin node, exposes `/health` and `/v1/audio/speech` for lightweight synthesis.

### Deployment via Ansible

Playbooks in `homelab-iac/playbooks/` handle infrastructure:

- `deploy-orin-kokoro.yml` — provisions the Kokoro fallback engine.
- `deploy_raphael_train_z170n.yml` — sets up the training data pipeline on the Z170N node, including speaker filtering and transcription tooling.

### Environment and Dependencies

The script sets `PYTHONPATH` to include both the repo root and `GPT_SoVITS` subdirectory, ensuring imports resolve correctly across the two virtual environments. NumPy handles all audio math (FFT, normalization, fingerprinting), while the standard library manages HTTP requests to the backend.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 08:08 PM EST.*
