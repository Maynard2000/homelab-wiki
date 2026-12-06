# Autonomous Voice Optimizer

## Overview

The Autonomous Voice Optimizer is a self-tuning pipeline that continuously improves the quality of the homelab's TTS voice — "Raphael" — by running nightly evaluation cycles, sweeping hyperparameter grids, retraining models, and promoting the best-performing configuration automatically. It lives in a single Python script (`autonomous_voice_optimizer.py`) and orchestrates multiple services, datasets, and model weights across the lab.

---

## What Is Installed and Configured

| Component | Path | Purpose |
|-----------|------|---------|
| GPT-SoVITS repo | `/opt/gpt-sovits/repo` | Core TTS model code (GPT + SoVITS stages) |
| GPT-SoVITS venv | `/opt/gpt-sovits/venv/bin/python3` | Python environment for inference/training |
| Dataset venv | `/opt/raphael-tts-dataset/venv/bin/python` | Separate environment for dataset mining |
| Mining script | `/opt/raphael-tts-dataset/mine_and_align_sage.py` | Extracts and aligns training audio |
| Training directory | `/opt/raphael-tts-dataset/train_sage` | WAV files, training lists, experiment logs |
| Experiment logs | `/opt/raphael-tts-dataset/train_sage/logs/raphael_sage/` | Per-experiment training checkpoints |
| Custom weights | `/opt/gpt-sovits/custom_weights` | Promoted model weight files |
| Voice profile | `/opt/gpt-sovits/custom_weights/best_voice_profile.json` | JSON snapshot of the current best config |
| Nightly eval dir | `/opt/raphael-tts-dataset/nightly_eval` | Evaluation WAVs and history log |
| History log | `/opt/raphael-tts-dataset/nightly_eval/history.jsonl` | JSONL record of every nightly run |
| TTS backend API | `127.0.0.1:9880` | Running GPT-SoVITS inference server |

---

## What Each Component Does (Plain English)

### 1. Dataset Mining (`mine_and_align_sage.py`)

Before training, the optimizer runs the mining script to extract fresh audio segments from source material and align them with transcripts. This keeps the training data up to date as new reference audio is added.

### 2. Model Training (`prepare_and_train`)

The script invokes GPT-SoVITS training using the dataset venv. It creates experiment directories under `train_sage/logs/raphael_sage/` and writes a training list (`sage_train.list`) pointing to WAV files in `train_sage/wavs/`. Training produces new GPT and SoVITS weight checkpoints.

### 3. TTS Inference via Backend API

The optimizer communicates with the running GPT-SoVITS backend over HTTP on port **9880**. It uses these key endpoints:

- **`/set_gpt_weights`** and **`/set_sovits_weights`** — hot-swap which model weights the backend uses (passed as a `weights_path` query parameter)
- **`/tts`** — synthesize speech from a JSON payload containing text, reference audio, and generation parameters

### 4. Evaluation Scoring

Each candidate configuration is scored on three metrics:

| Metric | How It's Measured |
|--------|-------------------|
| **Word Accuracy** | Whisper transcription of generated WAV is compared to the expected benchmark text using a Levenshtein-based word accuracy formula |
| **Speaker Similarity** | Audio fingerprint vectors (log-mel band means + stds) are compared via cosine similarity against a reference |
| **RTF (Real-Time Factor)** | Wall-clock synthesis time divided by audio duration — lower is better |

These are combined into a single composite score. The optimizer runs three benchmark prompts (sci-fi/assistant-style sentences) per candidate to get stable averages.

### 5. Promotion Logic

After sweeping the hyperparameter grid, the optimizer compares the best candidate's score against the prior best (read from `history.jsonl`). If the new score is higher, it:

1. Writes `best_voice_profile.json` with the winning config (weights paths, temperature, top_k, speed_factor, reference audio)
2. Saves the first benchmark sample as `latest_morning_sample.wav`
3. Appends a record to `history.jsonl`

---

## How It Is Deployed and Wired Together

### Execution Flow

```
┌─────────────────────────────────────────────────────────┐
│  autonomous_voice_optimizer.py (cron / manual)          │
├─────────────────────────────────────────────────────────┤
│  1. prepare_and_train()                                │
│     └─ runs mine_and_align_sage.py (dataset venv)      │
│     └─ runs GPT-SoVITS training (gpt-sovits venv)      │
│  2. Hyperparameter grid sweep                          │
│     └─ itertools.product over weights × temp × top_k  │
│  3. For each candidate:                               │
│     └─ POST /set_gpt_weights + /set_sovits_weights    │
│     └─ POST /tts × 3 benchmark prompts               │
│     └─ Whisper transcribe → word accuracy             │
│     └─ Audio fingerprint → speaker similarity         │
│     └─ Timer → RTF                                    │
│  4. Compare best score vs. history.jsonl              │
│  5. Promote if improved → write profile + sample      │
└─────────────────────────────────────────────────────────┘
```

### Network and Ports

| Service | Address | Protocol |
|---------|---------|----------|
| GPT-SoVITS TTS backend | `127.0.0.1:9880` | HTTP (JSON API) |

All communication is localhost-only — no external exposure.

### Python Environments

| Environment | Used For |
|-------------|----------|
| `/opt/gpt-sovits/venv/bin/python3` | Running training scripts, importing GPT_SoVITS modules |
| `/opt/raphael-tts-dataset/venv/bin/python` | Running the mining/alignment script |

The optimizer sets `PYTHONPATH` to include both the repo root and `GPT_SoVITS/` subdirectory so that model imports resolve correctly.

### Key Data Flows

1. **Source audio → Training WAVs**: The mining script populates `train_sage/wavs/`
2. **Training → Weights**: GPT-SoVITS training writes checkpoints into the experiment log directory
3. **Weights → Backend**: The optimizer hot-swaps weights via the API endpoints
4. **Backend → Evaluation WAVs**: TTS output is written to `nightly_eval/cand_{idx}_{prompt}.wav`
5. **Scores → History**: Each run appends a JSON line to `history.jsonl` with timestamp, promotion status, and all metrics
6. **Best config → Profile**: The winning hyperparameter set is persisted in `best_voice_profile.json` for downstream consumers (e.g., the TTS service reads this at startup)

### Service Control

The script includes a `svc_ctl` helper that wraps `sudo systemctl` for restarting units (e.g., the GPT-SoVITS backend service) when needed during the pipeline.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 11:18 UTC.*
