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

The optimizer iterates over a combinatorial grid of (GPT weights, SoVITS weights, temperature, top_k, speed_factor) tuples generated via `itertools`. For each candidate combination, it hot-swaps the active model weights on the running TTS backend by calling two HTTP endpoints:

- `set_gpt_weights?weights_path=…`
- `set_sovits_weights?weights_path=…`

These are simple GET requests to `127.0.0.1:9880` with a 30-second timeout.

### 4. Benchmark Evaluation

For each candidate, the script synthesizes three fixed benchmark prompts (technical-sounding sentences chosen to stress pronunciation and pacing). It POSTs a JSON payload to the `/tts` endpoint on port 9880 with parameters including `text`, `ref_audio_path`, `prompt_text`, `temperature`, `top_k`, `speed_factor`, and `media_type: "wav"`. The returned WAV bytes are written to `nightly_eval/cand_{idx}_{p_idx}.wav`.

### 5. Scoring Pipeline

Each generated WAV is scored on three axes:

| Metric | Method |
|--------|--------|
| **Word accuracy** | Whisper transcription → Levenshtein-based word accuracy (1 − WER) |
| **Speaker similarity** | Log-mel-band fingerprint comparison against a reference embedding |
| **Real-time factor (RTF)** | Wall-clock synthesis time ÷ audio duration |

The speaker similarity fingerprint (`load_fingerprint`) extracts 25 ms frames with 10 ms hop, applies a Hann window, filters by RMS energy (top 60%), computes a 1024-point FFT, takes log-magnitude, splits into 24 frequency bands, and concatenates band means and standard deviations into a normalized vector. Cosine similarity between this vector and the reference determines the score.

### 6. Promotion Logic

A composite score is computed from the mean word accuracy, speaker similarity, and RTF across all benchmark prompts. If the best candidate's score exceeds the prior best (read from `history.jsonl`), the optimizer:

1. Writes the winning configuration to `best_voice_profile.json`
2. Saves the first benchmark sample as `latest_morning_sample.wav`
3. Appends a JSONL record to `history.jsonl` with timestamp, promotion flag, prior best, best score, and full candidate metadata

### 7. Service Control

The script includes a `svc_ctl` helper that calls `sudo systemctl <action> <unit>`, allowing it to restart or stop services (e.g., the TTS backend) as part of the training or weight-swap cycle.

---

## How It Is Wired Together Under the Hood

### Data Flow

```
Source Audio → mine_and_align_sage.py → train_sage/wavs/
                                              ↓
                                    prepare_and_train() → new checkpoints
                                              ↓
                              Grid sweep over (weights, temp, top_k, speed)
                                              ↓
                          HTTP POST /tts → candidate WAVs in nightly_eval/
                                              ↓
                    Whisper transcription + fingerprint scoring + RTF
                                              ↓
                         best_voice_profile.json  (if score > prior best)
                                              ↓
                         history.jsonl  (append-only audit log)
```

### Network & Ports

| Endpoint | Port | Protocol | Role |
|----------|------|----------|------|
| TTS inference server | 9880 | HTTP | Weight swapping (`set_gpt_weights`, `set_sovits_weights`) and synthesis (`/tts`) |

All communication is localhost-only (`127.0.0.1`). The TTS payload uses `Content-Type: application/json` with a 60-second timeout for synthesis and 30 seconds for weight swaps.

### Environment & Execution

- **PYTHONPATH** is set to include both `/opt/gpt-sovits/repo` and `/opt/gpt-sovits/repo/GPT_SoVITS` for every subprocess call via `run_cmd`.
- Two separate Python virtual environments are used: the GPT-SoVITS venv for model operations and the dataset venv for mining.
- The script uses only standard-library HTTP (`urllib.request`) — no Flask or requests dependency — keeping it lightweight and self-contained.

### Persistence & Auditability

Every nightly run appends one line to `history.jsonl`, creating a complete, queryable history of scores, promotions, and configuration snapshots. The `best_voice_profile.json` file serves as the single source of truth for the currently deployed voice configuration, consumed by downstream TTS services at inference time.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 02:16 PM EST.*
