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

The optimizer iterates over a grid of combinations: GPT weight file, SoVITS weight file, temperature, top_k, and speed factor. For each combination it:

1. Calls the TTS backend's `set_gpt_weights` and `set_sovits_weights` endpoints to hot-swap the model weights in memory.
2. Synthesizes audio for three benchmark prompts (technical-sounding sentences chosen to stress pronunciation and pacing).
3. Measures **word accuracy** (via Whisper transcription + Levenshtein-based WER), **speaker similarity** (via log-mel fingerprint cosine distance), and **real-time factor** (wall-clock time vs. audio duration).

### 4. Scoring and Promotion

Each candidate run receives a composite score. The optimizer reads `history.jsonl` to find the prior best score. If the new candidate beats it, the optimizer:

- Writes the winning configuration to `best_voice_profile.json` (weights paths, temperature, top_k, speed factor, reference audio path).
- Saves the first benchmark sample as `latest_morning_sample.wav` in the eval directory.
- Appends a JSONL record to `history.jsonl` with timestamp, promotion flag, prior best, and new best score.

### 5. Evaluation Metrics in Detail

| Metric | How It's Measured |
|--------|-------------------|
| Word Accuracy | Whisper transcribes the generated WAV; a custom Levenshtein distance function compares normalized tokens against the expected text. Returns `1 - WER`. |
| Speaker Similarity | A log-mel fingerprint (24 frequency bands, mean + std) is extracted from reference and generated audio; cosine similarity is computed. |
| Real-Time Factor | Wall-clock synthesis time divided by audio duration (lower is better). |

---

## How It Is Deployed and Wired Together

### Network and Ports

The optimizer communicates with the GPT-SoVITS inference server at `127.0.0.1:9880` over HTTP. It uses two types of requests:

- **Weight swap**: `GET /set_gpt_weights?weights_path=...` and `GET /set_sovits_weights?weights_path=...` — these reload model weights into the running server without restart.
- **Synthesis**: `POST /tts` with a JSON payload containing text, language, reference audio path, prompt text, temperature, top_k, top_p, speed factor, and media type. The response is raw WAV bytes.

### Service Control

The script includes a `svc_ctl` helper that calls `sudo systemctl <action> <unit>`, allowing it to restart or manage systemd units (e.g., the TTS backend) as part of the pipeline.

### Python Environment and PYTHONPATH

All subprocess calls inject `PYTHONPATH` pointing to both the repo root (`/opt/gpt-sovits/repo`) and the `GPT_SoVITS` package directory, ensuring imports resolve correctly regardless of working directory.

### Data Flow (Nightly Cycle)

```
┌─────────────────┐     ┌──────────────────────┐     ┌─────────────────────┐
│  Mining Script   │────▶│  Training (GPT-SoVITS)│────▶│  New Weight Files    │
│  (dataset venv)  │     │  (dataset venv)       │     │  (experiment logs)   │
└─────────────────┘     └──────────────────────┘     └──────────┬──────────┘
                                                                 │
                                                                 ▼
┌─────────────────┐     ┌──────────────────────┐     ┌─────────────────────┐
│  history.jsonl   │◀────│  Promotion Decision   │◀────│  Grid Sweep Eval    │
│  (JSONL append)  │     │  (score > prior best) │     │  (backend :9880)    │
└─────────────────┘     └──────────┬───────────┘     └─────────────────────┘
                                   │
                                   ▼
                     ┌──────────────────────────┐
                     │  best_voice_profile.json  │
                     │  latest_morning_sample.wav│
                     └──────────────────────────┘
```

### Key Design Decisions

- **No external orchestrator**: The entire pipeline is a single Python script — no Airflow, no cron wrappers visible in the code. It is self-contained and idempotent.
- **Hot-swap weights**: Rather than restarting the TTS server for each candidate, the optimizer uses the backend's weight-loading endpoints, making the sweep fast.
- **Separate venvs**: Dataset mining uses its own Python environment to avoid dependency conflicts with the inference/training stack.
- **Fingerprint-based similarity**: The speaker similarity metric uses a lightweight log-mel band approach (24 bands, 25ms frames, 10ms hop) rather than a heavy speaker-verification model, keeping evaluation fast.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 09:29 AM EST.*
