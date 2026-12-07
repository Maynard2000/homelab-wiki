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

The optimizer iterates over a combinatorial grid of hyperparameters — GPT weights, SoVITS weights, temperature, top-k, and speed factor — generated via `itertools`. For each candidate combination, it hot-swaps the active weights on the running TTS backend by calling two REST endpoints:

- `set_gpt_weights?weights_path=<path>`
- `set_sovits_weights?weights_path=<path>`

These are simple HTTP GET requests to `127.0.0.1:9880` with a 30-second timeout, telling the inference server to load a different checkpoint without restarting.

### 4. Benchmark Evaluation

For each candidate, the script synthesizes three fixed benchmark prompts (e.g., *"Notice, all cluster worker nodes are online…"*) via a POST to the `/tts` endpoint on port 9880. Each request includes the candidate's hyperparameters (temperature, top_k, speed_factor, etc.) and a reference audio clip. The resulting WAV files are saved as `cand_{idx}_{p_idx}.wav` in the nightly eval directory.

Each generated sample is then scored on three metrics:

| Metric | How It's Measured |
|--------|-------------------|
| **Word Accuracy** | Whisper transcription of the output WAV is compared against the expected text using a Levenshtein-distance-based word accuracy formula (1 − WER). |
| **Speaker Similarity** | A fingerprint vector (log-mel-band mean + std, L2-normalized) is extracted from both the reference audio and the generated sample; cosine similarity is computed. |
| **Real-Time Factor (RTF)** | Wall-clock synthesis time divided by audio duration — lower is better. |

The three scores are averaged across all benchmark prompts to produce a composite score for each candidate.

### 5. Promotion Logic

After the full grid sweep, the optimizer compares the best candidate's composite score against the prior best score (read from `history.jsonl`). If the new candidate beats the prior best, it is **promoted**:

- `best_voice_profile.json` is overwritten with the winning configuration (weights paths, hyperparameters, reference audio, prompt text).
- The first benchmark sample WAV is saved as `latest_morning_sample.wav` in the eval directory.

Every run — promoted or not — appends a JSONL record to `history.jsonl` containing the timestamp, promotion flag, prior best score, best score, and full candidate details.

---

## How It Is Wired Together Under the Hood

### Service Control

The script uses a `svc_ctl` helper that shells out to `sudo /bin/systemctl <action> <unit>`, allowing it to restart or manage systemd units (such as the TTS backend) as needed during the pipeline.

### Python Environment Isolation

Two separate virtual environments are used:

| Environment | Interpreter | Used For |
|-------------|-------------|----------|
| GPT-SoVITS | `/opt/gpt-sovits/venv/bin/python3` | Model training, inference server |
| Dataset | `/opt/raphael-tts-dataset/venv/bin/python` | Audio mining, alignment |

The `run_cmd` helper sets `PYTHONPATH` to include both the repo root and the `GPT_SoVITS` subdirectory, ensuring imports resolve correctly regardless of which venv is active.

### Network Flow

All inference communication is local HTTP on `127.0.0.1:9880`:

```
Optimizer Script
  ├─ GET  /set_gpt_weights?weights_path=...    (30s timeout)
  ├─ GET  /set_sovits_weights?weights_path=... (30s timeout)
  └─ POST /tts  {text, ref_audio_path, temperature, ...}  (60s timeout)
```

No external network calls are made — everything stays on localhost.

### Data Flow Summary

```
Source Audio → mine_and_align_sage.py → train_sage/wavs/
                                              ↓
                                    prepare_and_train() → new checkpoints
                                              ↓
                                    Grid sweep via HTTP to :9880
                                              ↓
                                    Benchmark WAVs → Whisper transcription
                                              ↓
                                    Score (word_acc, speaker_sim, RTF)
                                              ↓
                                    Promote? → best_voice_profile.json
                                              ↓
                                    history.jsonl (append)
```

The entire pipeline is idempotent and self-referential: each night's best score becomes the baseline the next night must beat, creating a monotonic improvement loop over time.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 12:50 AM EST.*
