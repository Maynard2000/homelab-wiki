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

The optimizer iterates over a combinatorial grid of hyperparameters — GPT weights, SoVITS weights, temperature, top_k, and speed factor — using `itertools` to generate all combinations. For each candidate, it hot-swaps the active weights on the running TTS backend via HTTP calls to `set_gpt_weights` and `set_sovits_weights` endpoints on port 9880.

### 4. Benchmark Evaluation

Each candidate is tested against three fixed benchmark prompts (e.g., *"Notice, all cluster worker nodes are online…"*). The script sends a JSON payload to the `/tts` endpoint, receives a WAV response, and measures three metrics:

- **Word accuracy** — computed via a custom Levenshtein-based word error rate against the expected text, after transcription with Whisper (VAD-filtered).
- **Speaker similarity** — derived from a log-mel-band fingerprint (24 frequency bands, mean + std) of the generated audio compared to a reference fingerprint.
- **Real-time factor (RTF)** — wall-clock synthesis time divided by audio duration.

These are averaged across all prompts and all grid candidates.

### 5. Promotion Logic

The optimizer reads the prior best score from `history.jsonl`. If the current best candidate's composite score exceeds the prior best, it is **promoted**: the winning hyperparameter set (weights paths, temperature, top_k, speed, reference audio) is written to `best_voice_profile.json`, and the first benchmark sample WAV is saved as `latest_morning_sample.wav`. Every run — promoted or not — appends a JSONL record to `history.jsonl` with timestamp, scores, and candidate details.

### 6. Audio Fingerprinting (`load_fingerprint`)

A helper function that converts a WAV file into a fixed-length feature vector: it applies a Hann-windowed frame decomposition, filters to active frames by RMS percentile, computes an FFT magnitude spectrum, splits it into 24 log-frequency bands, and returns a normalized concatenation of per-band mean and standard deviation. This vector is used for cosine-similarity scoring of speaker timbre.

---

## How It Is Deployed and Wired Together

### Service Control

The script manages the TTS backend via `sudo systemctl` commands through the `svc_ctl` helper, which wraps `systemctl start/stop/restart` calls against named systemd units. This allows the optimizer to restart the inference server between training runs or weight swaps.

### Network Topology

All communication is local. The optimizer talks to the GPT-SoVITS inference server at `127.0.0.1:9880` over HTTP. Key endpoints used:

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/set_gpt_weights?weights_path=…` | GET | Hot-load a GPT checkpoint |
| `/set_sovits_weights?weights_path=…` | GET | Hot-load a SoVITS checkpoint |
| `/tts` | POST (JSON) | Synthesize speech from text + parameters |

### Data Flow

```
Source Audio → mine_and_align_sage.py → train_sage/wavs/
                                              ↓
                                    prepare_and_train() → new weights in logs/raphael_sage/
                                              ↓
                              Grid sweep over weight × hyperparameter combos
                                              ↓
                          HTTP POST to 127.0.0.1:9880/tts → candidate WAVs
                                              ↓
                    Whisper transcription + fingerprint comparison → scores
                                              ↓
                    best_voice_profile.json  ←  promotion decision
                    history.jsonl            ←  every run logged
```

### Python Environment Isolation

Two separate virtual environments are used: the GPT-SoVITS venv (`/opt/gpt-sovits/venv/bin/python3`) for model training and inference, and the dataset venv (`/opt/raphael-tts-dataset/venv/bin/python`) for audio mining. The optimizer script itself runs under the system Python with `PYTHONPATH` set to include the repo root and `GPT_SoVITS` package directory, ensuring imports resolve correctly.

### Persistence and Idempotency

State is tracked entirely on disk. The `history.jsonl` file serves as the single source of truth for the prior best score — the script parses every line to find the maximum `best_score` value. This means the optimizer is stateless between runs and can be restarted or re-invoked without losing context. Experiment directories are created with `mkdir(parents=True, exist_ok=True)` for safe re-entry.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 15:05 UTC.*
