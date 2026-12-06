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

Before training, the optimizer runs the mining script to extract fresh audio segments from source material and align them with transcripts. This keeps the training data up to date as new reference audio is added. It is invoked via the dataset venv's Python interpreter and only runs if both the script and interpreter exist on disk.

### 2. Model Training (`prepare_and_train`)

The script invokes GPT-SoVITS training using the dataset venv. It creates experiment directories under `train_sage/logs/raphael_sage/` (including a `logs_s2_v2` subdirectory for the SoVITS stage) and writes a training list (`sage_train.list`) pointing to WAV files in `train_sage/wavs/`. Training produces new GPT and SoVITS weight checkpoints that the optimizer then evaluates.

### 3. Hyperparameter Grid Sweep

The optimizer iterates over a combinatorial grid of hyperparameters — GPT weight file, SoVITS weight file, temperature, top-k, and speed factor — using `itertools` to generate all combinations. For each candidate, it hot-swaps the active weights on the running TTS backend via HTTP calls to `set_gpt_weights` and `set_sovits_weights` endpoints on `127.0.0.1:9880`.

### 4. Benchmark Evaluation

Each candidate configuration is tested against three fixed benchmark prompts (e.g., *"Notice, all cluster worker nodes are online…"*). The optimizer sends a JSON payload to the `/tts` endpoint, receives WAV audio, and measures three metrics:

- **Word accuracy** — computed via a custom Levenshtein-based word accuracy function that normalizes text, builds a dynamic-programming edit-distance matrix, and returns `1 − WER`.
- **Speaker similarity** — computed by comparing audio fingerprints (log-mel-band mean/std vectors derived from FFT frames) of the candidate output against a reference audio clip.
- **Real-time factor (RTF)** — wall-clock synthesis time divided by audio duration, measuring inference speed.

### 5. Scoring and Promotion

Each candidate receives a composite score. The optimizer reads the previous best score from `history.jsonl` and compares. If the new candidate beats the prior best, the optimizer **promotes** it: it writes the winning configuration (weights paths, temperature, top-k, speed factor, reference audio) to `best_voice_profile.json` and saves the first benchmark sample as `latest_morning_sample.wav`. Every run — promoted or not — appends a JSONL record to `history.jsonl` with timestamp, scores, and candidate details.

### 6. Audio Fingerprinting (`load_fingerprint`)

A helper function that reads a WAV file, computes short-time FFT frames with a Hann window, filters for active speech (above the 40th percentile RMS), extracts 24 log-spectral bands, and produces a normalized 48-dimensional vector (24 means + 24 standard deviations × 0.5). This vector enables cosine-similarity comparison between candidate and reference audio for speaker-similarity scoring.

---

## How It Is Wired Together Under the Hood

### Service Control

The script includes a `svc_ctl` helper that calls `sudo /bin/systemctl` with `start`, `stop`, or `restart` actions on named systemd units. This allows the optimizer to restart the TTS backend service between training runs or weight swaps.

### Python Environment and PYTHONPATH

All subprocess calls go through `run_cmd`, which copies the current environment and injects `PYTHONPATH` set to both the repo root (`/opt/gpt-sovits/repo`) and the `GPT_SoVITS` subdirectory. This ensures the GPT-SoVITS modules are importable regardless of the working directory.

### Network Flow

```
┌──────────────────────────┐        HTTP JSON         ┌──────────────────────┐
│ autonomous_voice_optimizer│ ──────────────────────► │ GPT-SoVITS Backend   │
│  (Python script)          │  POST /tts              │ 127.0.0.1:9880       │
│                           │  GET /set_gpt_weights   │                      │
│                           │  GET /set_sovits_weights│                      │
└──────────────────────────┘                          └──────────────────────┘
         │                                                     │
         │  subprocess (training)                             │  WAV bytes
         ▼                                                     ▼
┌──────────────────────────┐                        ┌──────────────────────┐
│ mine_and_align_sage.py   │                        │ nightly_eval/*.wav   │
│ (dataset venv)           │                        │ history.jsonl        │
└──────────────────────────┘                        │ best_voice_profile   │
                                                    └──────────────────────┘
```

### Data Flow Summary

1. **Mine** → `mine_and_align_sage.py` populates `train_sage/wavs/` with fresh audio.
2. **Train** → GPT-SoVITS training writes new checkpoints to `train_sage/logs/raphael_sage/`.
3. **Sweep** → The optimizer loops over the hyperparameter grid, hot-swapping weights via HTTP and synthesizing benchmark prompts.
4. **Score** → Each candidate is scored on word accuracy, speaker similarity, and RTF.
5. **Promote** → If the best candidate beats the historical best, its config is written to `best_voice_profile.json` and a sample WAV is saved.
6. **Log** → Every run appends to `history.jsonl`, creating a persistent audit trail of nightly improvements.

The entire pipeline is self-contained in one script with no external orchestrator — it is designed to be invoked on a schedule (e.g., via cron or a systemd timer) and runs unattended, improving the voice quality incrementally over time.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 19:10 UTC.*
