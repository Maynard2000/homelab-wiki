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

- **`/set_gpt_weights?weights_path=...`** — loads a GPT checkpoint
- **`/set_sovits_weights?weights_path=...`** — loads a SoVITS checkpoint

Both are called against `127.0.0.1:9880` with a 30-second timeout.

### 4. Benchmark Evaluation

For each candidate, the script synthesizes three fixed benchmark prompts (technical-sounding sentences chosen to stress pronunciation and pacing) via the `/tts` endpoint. Each request sends a JSON payload with the text, reference audio path, prompt text, temperature, top-k, top-p (fixed at 0.85), speed factor, and other inference parameters. The resulting WAV bytes are saved to the nightly eval directory as `cand_{idx}_{p_idx}.wav`.

Each generated WAV is then scored on three metrics:

| Metric | How It's Measured |
|--------|-------------------|
| **Word Accuracy** | Whisper transcription of the output WAV is compared to the expected text using a custom edit-distance (Levenshtein) implementation. The score is `1 − WER`, clamped to ≥ 0. |
| **Speaker Similarity** | A fingerprint vector is extracted from each WAV using a log-mel-band spectral analysis (24 bands, mean + std, L2-normalized). Cosine similarity is computed against a reference fingerprint. |
| **RTF (Real-Time Factor)** | Wall-clock synthesis time divided by audio duration. Lower is better. |

The three scores are averaged across all benchmark prompts to produce a composite score for each candidate.

### 5. Promotion Logic

The optimizer reads `history.jsonl` to find the prior best score. If the current best candidate's composite score exceeds the prior best, it is **promoted**:

- `best_voice_profile.json` is overwritten with the winning configuration (weights paths, temperature, top-k, speed factor, reference audio, prompt text).
- The first benchmark WAV from the winning candidate is saved as `latest_morning_sample.wav` in the eval directory.
- A new JSONL record is appended to `history.jsonl` with the timestamp, promotion flag, prior best, best score, and full candidate details.

### 6. Service Control

The script includes a `svc_ctl` helper that wraps `sudo systemctl` calls, allowing it to restart or manage systemd units (such as the TTS backend) as part of the pipeline lifecycle.

---

## How It Is Wired Together Under the Hood

### Data Flow

```
Source Audio
    │
    ▼
mine_and_align_sage.py ──► train_sage/wavs/*.wav + sage_train.list
    │
    ▼
GPT-SoVITS Training ──► train_sage/logs/raphael_sage/ (checkpoints)
    │
    ▼
Grid Sweep (itertools over weights × temp × top_k × speed)
    │
    ├──► /set_gpt_weights + /set_sovits_weights  (hot-swap on :9880)
    ├──► /tts  (synthesize 3 benchmark prompts)
    ├──► Whisper transcription → word accuracy
    ├──► Spectral fingerprint → speaker similarity
    └──► Wall-clock timing → RTF
    │
    ▼
Composite Score ──► Compare to history.jsonl prior best
    │
    ▼ (if improved)
Promote: write best_voice_profile.json + latest_morning_sample.wav
Append to history.jsonl
```

### Network and Ports

| Endpoint | Address | Role |
|----------|---------|------|
| TTS inference | `127.0.0.1:9880/tts` | Synthesizes speech from JSON payload |
| Weight swap (GPT) | `127.0.0.1:9880/set_gpt_weights` | Hot-loads a GPT checkpoint |
| Weight swap (SoVITS) | `127.0.0.1:9880/set_sovits_weights` | Hot-loads a SoVITS checkpoint |

All communication is localhost HTTP — no external network calls.

### Python Environments

Two separate virtual environments are used to avoid dependency conflicts:

- **`/opt/gpt-sovits/venv/bin/python3`** — runs the GPT-SoVITS inference server and training code. The `PYTHONPATH` is set to include both the repo root and the `GPT_SoVITS` package directory.
- **`/opt/raphael-tts-dataset/venv/bin/python`** — runs the mining script and dataset preparation, isolated from the model's dependencies.

### Key Files Written Each Cycle

| File | Content |
|------|---------|
| `cand_{idx}_{p_idx}.wav` | Raw TTS output for each candidate/prompt pair |
| `best_voice_profile.json` | Winning hyperparameters and weight paths |
| `latest_morning_sample.wav` | First benchmark sample from the winning candidate |
| `history.jsonl` | One JSON line per nightly run with scores and promotion status |

The entire pipeline is idempotent and self-referential: each night's run compares against the previous night's best, ensuring the voice only improves or stays the same — never regresses.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 05:04 AM EST.*
