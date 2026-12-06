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

The optimizer iterates over a combinatorial grid of hyperparameters — GPT weights, SoVITS weights, temperature, top-k, and speed factor — generated via `itertools`. For each candidate combination, it hot-swaps the active weights on the running TTS backend by calling two HTTP endpoints:

- `set_gpt_weights?weights_path=…`
- `set_sovits_weights?weights_path=…`

Both are sent to `127.0.0.1:9880` with a 30-second timeout.

### 4. Benchmark Evaluation

For each candidate, the script synthesizes three fixed benchmark prompts (technical-sounding sentences chosen to stress pronunciation and pacing) via the `/tts` endpoint on port 9880. Each request includes the candidate's temperature, top-k, speed factor, and a reference audio path. The resulting WAV files are saved to the nightly eval directory as `cand_{idx}_{p_idx}.wav`.

### 5. Scoring Pipeline

Each synthesized sample is scored on three axes:

| Metric | How It Works |
|--------|-------------|
| **Word Accuracy** | Whisper transcribes the candidate WAV; a Levenshtein-distance-based word accuracy function compares the transcription to the expected text. |
| **Speaker Similarity** | A fingerprint function (`load_fingerprint`) extracts a 48-dimensional spectral vector (24 band means + 24 band standard deviations) from the candidate and reference audio using frame-level FFT, RMS gating, and log-mel-style band splitting. Cosine similarity between fingerprints yields the score. |
| **Real-Time Factor (RTF)** | Wall-clock synthesis time divided by audio duration — lower is better. |

These are averaged across all benchmark prompts to produce a composite score for each candidate.

### 6. Promotion Logic

The optimizer reads the previous best score from `history.jsonl` (the `best_score` field of the most recent entry). If the current best candidate's score exceeds the prior best, it is **promoted**:

- `best_voice_profile.json` is overwritten with the winning configuration (weights paths, temperature, top-k, speed, reference audio, prompt text).
- The first benchmark sample WAV is saved as `latest_morning_sample.wav` in the eval directory.
- A new JSONL record is appended to `history.jsonl` with timestamp, promotion flag, prior best, new best score, and full candidate details.

---

## How It Is Wired Together Under the Hood

### Network and Ports

The optimizer communicates exclusively with the GPT-SoVITS inference server at **`127.0.0.1:9880`** over HTTP. Three endpoints are used:

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/set_gpt_weights?weights_path=…` | GET | Hot-swap the GPT stage weights |
| `/set_sovits_weights?weights_path=…` | GET | Hot-swap the SoVITS stage weights |
| `/tts` | POST (JSON body) | Synthesize speech; returns raw WAV bytes |

The `/tts` payload includes `text`, `text_lang`, `ref_audio_path`, `prompt_text`, `prompt_lang`, `top_k`, `top_p` (fixed at 0.85), `temperature`, `text_split_method` (`cut1`), `batch_size` (2), `speed_factor`, `media_type` (`wav`), `streaming_mode` (false), and `parallel_infer` (true).

### Service Control

The script includes a `svc_ctl` helper that shells out to `sudo /bin/systemctl <action> <unit>`, allowing it to restart or manage systemd units (e.g., the TTS backend) as part of the pipeline.

### Python Environment Isolation

Two separate virtual environments are used:

- **`/opt/gpt-sovits/venv/bin/python3`** — runs GPT-SoVITS inference and training code. The `PYTHONPATH` is set to include both the repo root and the `GPT_SoVITS` subdirectory.
- **`/opt/raphael-tts-dataset/venv/bin/python`** — runs the dataset mining script, keeping dataset tooling dependencies isolated from the model environment.

### Data Flow Summary

```
Source Audio → mine_and_align_sage.py → train_sage/wavs/ + sage_train.list
                                              ↓
                                    GPT-SoVITS Training
                                              ↓
                              logs/raphael_sage/ (new weight files)
                                              ↓
                        Grid Sweep (weights × temp × top_k × speed)
                                              ↓
                    Hot-swap via set_*_weights → /tts synthesis
                                              ↓
                    Whisper transcription + fingerprint scoring
                                              ↓
                    best_voice_profile.json  ← promotion decision
                    history.jsonl            ← audit trail
```

The entire pipeline is self-contained in one script, requires no external orchestrator, and uses the filesystem plus a local HTTP API as its integration surface.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 17:03 UTC.*
