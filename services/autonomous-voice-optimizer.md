# Autonomous Voice Optimizer

## Overview

The Autonomous Voice Optimizer is a self-tuning pipeline that continuously improves the quality of the homelab's TTS (text-to-speech) voice — "Raphael" — by running nightly evaluation cycles, sweeping hyperparameter grids, retraining models, and promoting the best-performing configuration automatically. It lives in a single Python script (`autonomous_voice_optimizer.py`) and orchestrates multiple services, datasets, and model weights across the lab.

---

## What Is Installed and Configured

| Component | Path | Purpose |
|-----------|------|---------|
| GPT-SoVITS repo | `/opt/gpt-sovits/repo` | Core TTS model code (GPT + SoVITS stages) |
| GPT-SoVITS venv | `/opt/gpt-sovits/venv/bin/python3` | Python environment for inference/training |
| Dataset venv | `/opt/raphael-tts-dataset/venv/bin/python` | Separate environment for dataset mining |
| Mining script | `/opt/raphael-tts-dataset/mine_and_align_sage.py` | Extracts and aligns training audio |
| Training directory | `/opt/raphael-tts-dataset/train_sage` | WAV files, training lists, experiment logs |
| Custom weights | `/opt/gpt-sovits/custom_weights` | Promoted model weight files |
| Voice profile | `/opt/gpt-sovits/custom_weights/best_voice_profile.json` | JSON snapshot of the current best config |
| Nightly eval dir | `/opt/raphael-tts-dataset/nightly_eval` | Evaluation WAVs and history log |
| History log | `/opt/raphael-tts-dataset/nightly_eval/history.jsonl` | JSONL record of every nightly run |

The TTS backend API is expected at `127.0.0.1:9880`.

---

## What Each Component Does (Plain English)

### 1. Dataset Mining (`mine_and_align_sage.py`)

Before training, the optimizer runs the mining script to extract fresh audio segments from source material and align them with transcripts. This keeps the training data up to date as new reference audio is added.

### 2. Model Training (`prepare_and_train`)

The script invokes GPT-SoVITS training using the dataset venv. It creates experiment directories under `train_sage/logs/raphael_sage/` and writes a training list (`sage_train.list`) pointing to WAV files in `train_sage/wavs/`. Training produces new GPT and SoVITS weight checkpoints.

### 3. TTS Inference via Backend API

The optimizer communicates with the running GPT-SoVITS backend over HTTP on port **9880**. It uses two key endpoints:

- **`/set_gpt_weights`** and **`/set_sovits_weights`** — hot-swap which model weights the backend uses (passed as a `weights_path` query parameter).
- **`/tts`** — synthesize speech from a JSON payload containing text, reference audio, temperature, top-k, speed factor, and other parameters.

### 4. Evaluation & Scoring

For each candidate configuration, the optimizer:

1. Swaps in candidate weights via the API.
2. Synthesizes three benchmark prompts (technical-sounding sentences appropriate for Raphael's voice).
3. Transcribes each output WAV using Whisper (with VAD filtering).
4. Computes **word accuracy** using a Levenshtein-based word error rate (WER) metric.
5. Computes **speaker similarity** using audio fingerprinting (log-mel-band vectors from RMS-filtered frames).
6. Measures **RTF** (real-time factor) — how fast synthesis runs relative to audio duration.

### 5. Hyperparameter Grid Search

The optimizer iterates over a grid of combinations:

| Parameter | Role |
|-----------|------|
| GPT weights | Which GPT checkpoint to use |
| SoVITS weights | Which SoVITS checkpoint to use |
| Temperature | Sampling randomness |
| Top-k | Token selection breadth |
| Speed factor | Speech rate multiplier |

Each combination is scored, and the best overall run is identified.

### 6. Promotion Logic

A composite score is computed from word accuracy, speaker similarity, and RTF. If the best candidate's score exceeds the prior best (read from `history.jsonl`), the optimizer:

- Writes the winning configuration to `best_voice_profile.json`.
- Saves the best sample WAV to `nightly_eval/latest_morning_sample.wav`.
- Appends a record to `history.jsonl` with timestamp, scores, and full candidate details.

This means the voice profile is **self-promoting** — only improvements survive.

---

## How It Is Deployed and Wired Together

### Data Flow

```
Source Audio → mine_and_align_sage.py → train_sage/wavs/
                                              ↓
                                    GPT-SoVITS Training
                                              ↓
                              custom_weights/ (checkpoints)
                                              ↓
              Backend API (port 9880) ← weight swap + TTS requests
                                              ↓
                              nightly_eval/ (WAVs + history.jsonl)
                                              ↓
                              best_voice_profile.json (promoted config)
```

### Ports and Networking

| Service | Address | Protocol |
|---------|---------|----------|
| GPT-SoVITS TTS Backend | `127.0.0.1:9880` | HTTP (JSON API) |

All communication is localhost-only — no external exposure.

### Systemd Interaction

The script uses a helper `svc_ctl(action, unit)` that calls `sudo systemctl` to manage services. This allows the optimizer to restart the TTS backend or training services as needed during its cycle.

### Python Environments

Two separate virtual environments are used to avoid dependency conflicts:

- **`/opt/gpt-sovits/venv`** — inference and training (numpy, torch, GPT-SoVITS deps)
- **`/opt/raphael-tts-dataset/venv`** — dataset mining (Whisper, alignment tools)

### Key Dependencies

- **numpy** — audio fingerprinting and spectral analysis
- **wave** (stdlib) — reading WAV files for speaker similarity
- **urllib** — HTTP communication with the TTS backend
- **subprocess** — invoking training scripts and systemctl
- **yaml** — reading GPT-SoVITS config files

### Execution Model

The script runs as a periodic job (likely via cron or a systemd timer). Each invocation performs the full cycle: mine → train → evaluate grid → score → promote. The `history.jsonl` file serves as persistent memory across runs, ensuring the optimizer only promotes configurations that beat all previous results.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 11:12 UTC.*
