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

The optimizer iterates over a combinatorial grid of hyperparameters — GPT weights, SoVITS weights, temperature, top_k, and speed factor — generated via `itertools`. For each combination it:

1. Calls the TTS backend's `set_gpt_weights` and `set_sovits_weights` endpoints (via HTTP GET with a `weights_path` query parameter) to hot-swap the active model.
2. Sends a POST to `/tts` with a JSON payload containing the benchmark text, reference audio path, prompt text, and the candidate hyperparameters (temperature, top_k, top_p fixed at 0.85, speed_factor, `text_split_method: cut1`, `parallel_infer: true`).
3. Saves each generated WAV to the nightly eval directory as `cand_{idx}_{p_idx}.wav`.

### 4. Evaluation Scoring

Each generated sample is scored on three axes:

| Metric | Method |
|--------|--------|
| **Word accuracy** | Whisper transcription of the generated WAV, then a Levenshtein-distance-based word accuracy score against the expected benchmark text. Text is normalized to lowercase alphanumeric tokens before comparison. |
| **Speaker similarity** | A fingerprint vector is computed from the reference audio using a log-mel-band energy profile (24 frequency bands, mean + std, L2-normalized). The same fingerprint is computed from the generated sample, and cosine similarity is taken. |
| **RTF (Real-Time Factor)** | Wall-clock time of the TTS call divided by the audio duration. Lower is better. |

A composite score is derived from these three metrics to rank candidates.

### 5. Benchmark Prompts

Three fixed sentences are used as evaluation prompts, chosen to stress-test the voice across different phonetic patterns:

1. *"Notice, all cluster worker nodes are online and operating within nominal thermal thresholds."*
2. *"Answer, the probability of successful packet routing across the primary interface is ninety-nine point four percent."*
3. *"Confirmed, analysis of the target microcontroller firmware is complete. Zero anomalies detected."*

### 6. Promotion Logic

After the full grid sweep, the optimizer compares the best candidate's composite score against the `best_score` recorded in `history.jsonl` (the prior best). If the new candidate beats the prior best:

- `best_voice_profile.json` is overwritten with the winning configuration (weights paths, hyperparameters, reference audio, prompt text).
- The first benchmark sample WAV is saved as `latest_morning_sample.wav` in the eval directory.
- A new JSONL record is appended to `history.jsonl` with the timestamp, promotion flag, prior best score, new best score, and full candidate details.

### 7. Service Control

The script includes a `svc_ctl` helper that wraps `sudo systemctl` calls, allowing it to restart or manage the TTS backend service as needed during the pipeline.

---

## How It Is Wired Together Under the Hood

### Data Flow

```
mine_and_align_sage.py
        │
        ▼
  train_sage/wavs/  ──►  sage_train.list
        │
        ▼
  GPT-SoVITS training  ──►  logs/raphael_sage/ (checkpoints)
        │
        ▼
  Grid sweep: itertools over (gpt_w, s2_w, temp, top_k, speed)
        │
        ├──► HTTP GET  /set_gpt_weights?weights_path=...
        ├──► HTTP GET  /set_sovits_weights?weights_path=...
        ├──► HTTP POST /tts  (JSON payload → WAV bytes)
        │
        ▼
  Whisper transcription + fingerprint similarity + RTF
        │
        ▼
  Score comparison vs. history.jsonl
        │
        ▼
  Promote → best_voice_profile.json + latest_morning_sample.wav
```

### Network and Ports

The optimizer communicates exclusively with the local TTS backend at **`127.0.0.1:9880`** over plain HTTP. Three endpoints are used:

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/set_gpt_weights?weights_path=...` | GET | Hot-swap the GPT model weights |
| `/set_sovits_weights?weights_path=...` | GET | Hot-swap the SoVITS model weights |
| `/tts` | POST | Synthesize speech from a JSON payload |

Timeouts are set to 30 seconds for weight swaps and 60 seconds for TTS synthesis.

### Python Environments

Two separate virtual environments are used to avoid dependency conflicts:

- **`/opt/gpt-sovits/venv/bin/python3`** — runs GPT-SoVITS inference and training code. The `PYTHONPATH` is set to include both the repo root and the `GPT_SoVITS` subdirectory.
- **`/opt/raphael-tts-dataset/venv/bin/python`** — runs the mining script and dataset preparation steps.

### Key Libraries

The script uses `numpy` for audio fingerprinting (FFT, band splitting, cosine similarity), `wave` for reading WAV headers and raw samples, `urllib` for HTTP communication with the backend, `subprocess` for invoking training and system commands, and `json`/`yaml` for configuration and history serialization. Whisper is used for transcription during evaluation scoring.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 11:37 AM EST.*
