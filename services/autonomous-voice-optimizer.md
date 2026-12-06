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

The script invokes GPT-SoVITS training using the dataset venv. It creates experiment directories under `train_sage/logs/raphael_sage/` (including a `logs_s2_v2` subdirectory for the SoVITS stage) and writes a training list (`sage_train.list`) pointing to WAV files in `train_sage/wavs/`. Training produces new GPT and SoVITS weight files that become candidates for evaluation.

### 3. Hyperparameter Grid Sweep

The optimizer iterates over a combinatorial grid of candidate configurations — varying GPT weights, SoVITS weights, temperature, top-k sampling, and speed factor. For each candidate, it hot-swaps the active weights on the running TTS backend via HTTP calls to `/set_gpt_weights` and `/set_sovits_weights` endpoints on port 9880.

### 4. Benchmark Evaluation

Each candidate is scored by synthesizing three fixed benchmark prompts (technical-sounding sentences designed to stress pronunciation and pacing). The script:

- Sends a JSON payload to the `/tts` endpoint with the candidate's hyperparameters.
- Saves the resulting WAV to the nightly eval directory.
- Transcribes the output using Whisper (with VAD filtering).
- Computes **word accuracy** via a Levenshtein-based word error rate against the expected text.
- Computes **speaker similarity** using a log-mel-band fingerprint comparison (`load_fingerprint`).
- Measures **real-time factor (RTF)** from wall-clock synthesis time.

### 5. Scoring and Promotion

A composite score is calculated from word accuracy, speaker similarity, and RTF. The optimizer reads the prior best score from `history.jsonl`. If the current candidate's score exceeds the prior best, it is **promoted**: the winning hyperparameters and weight paths are written to `best_voice_profile.json`, and the first benchmark sample WAV is saved as `latest_morning_sample.wav`.

### 6. History Logging

Every nightly run appends a JSON record to `history.jsonl` containing the timestamp, whether promotion occurred, the prior best score, the best candidate score, and the full candidate configuration dict.

---

## How It Is Deployed and Wired Together

### Execution Model

The script is a standalone Python 3 program. It uses `subprocess.run` for shell commands and `urllib.request` for HTTP communication with the TTS backend. A helper `run_cmd` sets `PYTHONPATH` to include the GPT-SoVITS repo and its `GPT_SoVITS` subdirectory, ensuring imports resolve correctly.

### Service Control

The `svc_ctl` helper wraps `sudo /bin/systemctl` to restart or manage systemd units (e.g., the TTS backend service) during the pipeline.

### Network Topology

| Endpoint | Port | Role |
|----------|------|------|
| `127.0.0.1:9880/tts` | 9880 | Synthesis — accepts JSON with text, weights, and sampling params; returns WAV bytes |
| `127.0.0.1:9880/set_gpt_weights` | 9880 | Hot-swap GPT model weights |
| `127.0.0.1:9880/set_sovits_weights` | 9880 | Hot-swap SoVITS model weights |

All communication is localhost HTTP (no TLS). Timeouts are 30 s for weight swaps and 60 s for synthesis.

### Data Flow

```
mine_and_align_sage.py
        │
        ▼
  train_sage/wavs/ ──► sage_train.list ──► GPT-SoVITS Training
                                                │
                                                ▼
                              logs/raphael_sage/ (new weights)
                                                │
                                                ▼
                    Grid sweep: iterate (gpt_w, s2_w, temp, top_k, speed)
                                                │
                              ┌─────────────────┼─────────────────┐
                              ▼                 ▼                 ▼
                     set_gpt_weights    POST /tts (×3 prompts)   set_sovits_weights
                              │                 │
                              ▼                 ▼
                     Backend loads new    Whisper transcription
                       model weights         │
                                             ▼
                                    Score: word_acc, speaker_sim, RTF
                                             │
                                             ▼
                              Compare vs. history.jsonl best
                                             │
                              ┌──────────────┴──────────────┐
                              ▼                             ▼
                        Promote (write profile)      No change
                              │
                              ▼
                   best_voice_profile.json
                   latest_morning_sample.wav
```

### Key Design Decisions

- **Two venvs**: Training uses the dataset venv (which has audio-processing dependencies), while inference uses the GPT-SoVITS venv. This avoids dependency conflicts.
- **Hot-swap over restart**: Rather than restarting the TTS server for each candidate, the script calls weight-set endpoints, keeping the server warm and reducing cycle time.
- **Fingerprint-based speaker similarity**: Uses a 24-band log-spectrum mean+std vector (36-dimensional) with cosine similarity — lightweight but effective for detecting voice drift.
- **Word accuracy via edit distance**: A full DP-based Levenshtein implementation on normalized tokens (lowercased alphanumeric only) gives a robust WER proxy without external dependencies.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 21:06 UTC.*
