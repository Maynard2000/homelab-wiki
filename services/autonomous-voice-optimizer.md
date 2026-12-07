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

The script invokes GPT-SoVITS training using the dataset venv. It creates experiment directories under `train_sage/logs/raphael_sage/` (including a `logs_s2_v2` subdirectory for the SoVITS stage) and writes a training list (`sage_train.list`) pointing to WAV files in `train_sage/wavs/`. Training produces new GPT and SoVITS weight checkpoints that become candidates for evaluation.

### 3. Hyperparameter Grid Sweep

The optimizer iterates over a combinatorial grid of hyperparameters — GPT weights, SoVITS weights, temperature, top-k, and speed factor — generated via `itertools`. For each candidate combination, it hot-swaps the active weights on the running TTS backend by calling two HTTP endpoints:

- `set_gpt_weights?weights_path=<path>`
- `set_sovits_weights?weights_path=<path>`

These are simple GET requests to `127.0.0.1:9880` with a 30-second timeout.

### 4. Benchmark Evaluation

For each candidate, the script synthesizes three fixed benchmark prompts (technical-sounding sentences chosen to stress pronunciation and pacing) via a POST to the `/tts` endpoint. The payload includes the candidate's temperature, top-k, speed factor, and a reference audio clip. Each synthesis is timed for real-time factor (RTF) measurement.

### 5. Scoring Pipeline

Each generated WAV is scored on three axes:

| Metric | Method |
|--------|--------|
| **Word accuracy** | Whisper transcription of the output WAV, then a custom Levenshtein-based word accuracy score against the expected text |
| **Speaker similarity** | A fingerprint vector (log-mel-band mean + std) is extracted from both the reference audio and the candidate output; cosine similarity is computed |
| **RTF** | Wall-clock synthesis time divided by audio duration |

These are averaged across all benchmark prompts to produce a composite score for each candidate.

### 6. Promotion Logic

The optimizer reads `history.jsonl` to find the prior best score. If the current best candidate exceeds it, the run is **promoted**: `best_voice_profile.json` is overwritten with the winning configuration (weights paths, temperature, top-k, speed factor, reference audio), and the best sample WAV is saved as `latest_morning_sample.wav`. Every run — promoted or not — appends a JSONL record to `history.jsonl` with timestamp, scores, and candidate details.

---

## How It Is Wired Together Under the Hood

### Service Control

The script uses a `svc_ctl` helper that shells out to `sudo systemctl <action> <unit>`, allowing it to restart or manage the TTS backend service during the pipeline.

### Python Environment Isolation

Two separate virtual environments are used:

- **`/opt/gpt-sovits/venv/bin/python3`** — runs inference and training via the GPT-SoVITS repo. The `PYTHONPATH` is set to include both the repo root and the `GPT_SoVITS` subdirectory.
- **`/opt/raphael-tts-dataset/venv/bin/python`** — runs the mining script independently, keeping dataset tooling isolated from model dependencies.

### Network Flow

All communication with the TTS backend goes over HTTP to `127.0.0.1:9880`:

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/set_gpt_weights?weights_path=...` | GET | Hot-swap GPT model weights |
| `/set_sovits_weights?weights_path=...` | GET | Hot-swap SoVITS model weights |
| `/tts` | POST (JSON body) | Synthesize speech; returns raw WAV bytes |

### Data Flow Summary

```
Mining script → WAV files in train_sage/wavs/
                      ↓
              Training (GPT + SoVITS)
                      ↓
          New weight checkpoints in EXP_DIR
                      ↓
     Grid sweep: hot-swap weights via HTTP
                      ↓
     Benchmark synthesis via /tts endpoint
                      ↓
     Whisper transcription + scoring
                      ↓
     Compare against history.jsonl best
                      ↓
     Promote → best_voice_profile.json
```

The entire pipeline is self-contained in one script with no external orchestrator — it runs as a periodic job, evaluates, trains, and promotes in a single pass.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 02:57 AM EST.*
