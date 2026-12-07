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

The optimizer iterates over a combinatorial grid of hyperparameters — GPT weight file, SoVITS weight file, temperature, top-k, and speed factor — generated via `itertools`. For each candidate combination, it hot-swaps the active weights on the running TTS backend by calling two HTTP endpoints:

- `set_gpt_weights?weights_path=<path>`
- `set_sovits_weights?weights_path=<path>`

Both are sent to `127.0.0.1:9880` with a 30-second timeout.

### 4. Benchmark Evaluation

After each weight swap, the script synthesizes three fixed benchmark prompts (technical-sounding sentences chosen to stress pronunciation and pacing) via a POST to the `/tts` endpoint on port 9880. Each request includes the candidate's temperature, top-k, speed factor, and a reference audio path. The resulting WAV bytes are saved to the nightly eval directory as `cand_{idx}_{p_idx}.wav`.

### 5. Scoring Pipeline

Each generated WAV is scored on three axes:

| Metric | How It Works |
|--------|-------------|
| **Word Accuracy** | Whisper transcribes the candidate WAV (with VAD filtering), then a custom edit-distance function computes word-level accuracy against the expected text. |
| **Speaker Similarity** | A fingerprint vector is extracted from the candidate audio using frame-level log-mel band statistics (24 bands, mean + std). Cosine similarity is computed against a reference fingerprint. |
| **RTF (Real-Time Factor)** | Wall-clock synthesis time divided by audio duration — lower is better. |

These three scores are averaged into a composite score per candidate.

### 6. Promotion Logic

The optimizer reads the previous best score from `history.jsonl`. If the current best candidate's composite score exceeds the prior best, it is **promoted**:

- `best_voice_profile.json` is overwritten with the winning config (weights paths, temperature, top-k, speed, reference audio).
- The first benchmark sample WAV is saved as `latest_morning_sample.wav` in the eval directory.
- A new JSONL record is appended to `history.jsonl` with timestamp, promotion flag, prior best, best score, and full candidate details.

---

## How It Is Wired Together Under the Hood

### Service Control

The script uses a helper `svc_ctl(action, unit)` that shells out to `sudo /bin/systemctl` to restart or stop systemd units (e.g., the GPT-SoVITS backend service) when needed during the training or weight-swap phases.

### Python Environment Isolation

Two separate virtual environments are used:

| Venv | Used For |
|------|----------|
| `/opt/gpt-sovits/venv/bin/python3` | Running the optimizer itself, inference, and training subprocesses (with `PYTHONPATH` set to the repo root and `GPT_SoVITS` subdirectory) |
| `/opt/raphael-tts-dataset/venv/bin/python` | Running the mining script only |

The `run_cmd` helper copies the current environment, injects `PYTHONPATH`, and runs subprocesses with `check=True` so failures halt the pipeline immediately.

### Network Flow

```
Optimizer Script
    │
    ├─► HTTP GET  127.0.0.1:9880/set_gpt_weights?weights_path=...
    ├─► HTTP GET  127.0.0.1:9880/set_sovits_weights?weights_path=...
    ├─► HTTP POST 127.0.0.1:9880/tts  (JSON payload → WAV response)
    │
    └─► Local filesystem writes (eval WAVs, history.jsonl, profile JSON)
```

All network calls are localhost-only. The TTS backend must already be running on port 9880 before the optimizer starts its sweep.

### Data Flow Summary

1. **Mine** → fresh WAVs land in `train_sage/wavs/`
2. **Train** → new weight checkpoints appear in `train_sage/logs/raphael_sage/`
3. **Sweep** → each weight pair is loaded into the live backend via HTTP
4. **Synthesize** → benchmark prompts are sent to `/tts`, WAVs saved to `nightly_eval/`
5. **Score** → Whisper transcription + fingerprint similarity + RTF measured
6. **Promote** → best config written to `best_voice_profile.json`; history appended to `history.jsonl`

The entire cycle is designed to run unattended on a nightly schedule, with the promotion gate ensuring only strictly better configurations replace the current production voice.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 07:11 AM EST.*
