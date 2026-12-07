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

The optimizer iterates over a combinatorial grid of hyperparameters — GPT weights, SoVITS weights, temperature, top_k, and speed factor — generated via `itertools`. For each candidate combination, it hot-swaps the active weights on the running TTS backend by calling the `/set_gpt_weights` and `/set_sovits_weights` endpoints with a URL-encoded `weights_path` query parameter.

### 4. Benchmark Evaluation

For each grid candidate, the script synthesizes three fixed benchmark prompts (technical-sounding sentences chosen to stress pronunciation and pacing) via the `/tts` endpoint at `127.0.0.1:9880`. Each request sends a JSON payload containing the text, reference audio path, prompt text, temperature, top_k, speed factor, and other inference parameters. The returned WAV bytes are written to the nightly eval directory as `cand_{idx}_{p_idx}.wav`.

### 5. Scoring Pipeline

Each synthesized WAV is scored on three axes:

- **Word accuracy** — The audio is transcribed using Whisper (with VAD filtering), then compared against the expected text using a Levenshtein-distance-based word accuracy metric. The result is normalized to a 0–1 score.
- **Speaker similarity** — A fingerprint vector is extracted from each WAV using a custom spectral analysis: the audio is framed (25 ms frames, 10 ms hop), a Hanning window is applied, active frames are selected by RMS percentile, an FFT is computed, log-spectra are split into 24 frequency bands, and mean/std statistics are concatenated into a 48-dimensional L2-normalized vector. Cosine similarity between candidate and reference fingerprints yields the score.
- **Real-time factor (RTF)** — Wall-clock synthesis time divided by audio duration, measuring how fast inference runs.

The three scores are averaged into a composite score per candidate.

### 6. Promotion Logic

After the full grid sweep, the optimizer reads the previous best score from `history.jsonl`. If the current best candidate's composite score exceeds the prior best, it is **promoted**: the winning configuration (weights paths, temperature, top_k, speed factor, reference audio, prompt text) is written to `best_voice_profile.json`, and the first benchmark sample WAV is saved as `latest_morning_sample.wav`. Every run — promoted or not — appends a JSONL record to `history.jsonl` with timestamp, promotion flag, prior best, best score, and full candidate details.

---

## How It Is Deployed and Wired Together

### Service Control

The script manages the TTS backend via systemd using a helper function `svc_ctl(action, unit)` that shells out to `sudo /bin/systemctl`. This allows the optimizer to restart or reload the inference server between training runs or weight swaps.

### Python Environment Wiring

Two separate virtual environments are used:

| Environment | Interpreter | Used For |
|-------------|-------------|----------|
| GPT-SoVITS | `/opt/gpt-sovits/venv/bin/python3` | Running the inference server and training |
| Dataset | `/opt/raphael-tts-dataset/venv/bin/python` | Running the mining script |

The `run_cmd` helper sets `PYTHONPATH` to include both the repo root and the `GPT_SoVITS` subdirectory, ensuring imports resolve correctly regardless of working directory.

### Network Topology

All communication with the TTS backend is over HTTP on localhost (`127.0.0.1:9880`). Three endpoints are used:

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/set_gpt_weights?weights_path=...` | GET | Hot-swap GPT model weights |
| `/set_sovits_weights?weights_path=...` | GET | Hot-swap SoVITS model weights |
| `/tts` | POST (JSON body) | Synthesize speech from text + parameters |

The `/tts` endpoint accepts a JSON payload with fields: `text`, `text_lang`, `ref_audio_path`, `prompt_text`, `prompt_lang`, `top_k`, `top_p`, `temperature`, `text_split_method`, `batch_size`, `speed_factor`, `media_type`, `streaming_mode`, and `parallel_infer`.

### Data Flow Summary

```
Mine audio → Train model → Write weights to disk
                              ↓
              Hot-swap weights via /set_gpt_weights, /set_sovits_weights
                              ↓
              Synthesize benchmark prompts via /tts → Save WAVs
                              ↓
              Transcribe (Whisper) + Score (word acc, speaker sim, RTF)
                              ↓
              Compare against history.jsonl prior best
                              ↓
         Promote? → Write best_voice_profile.json + latest_morning_sample.wav
                              ↓
         Always → Append run record to history.jsonl
```

The entire pipeline is a single script with no external orchestrator — it runs as a periodic job, self-contained, with all state persisted to the filesystem.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 08:20 PM EST.*
