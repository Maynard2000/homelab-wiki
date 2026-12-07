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

The optimizer iterates over a combinatorial grid of hyperparameters — GPT weights, SoVITS weights, temperature, top-k, and speed factor — generated via `itertools`. For each candidate combination, it hot-swaps the active weights on the running TTS backend by calling two HTTP endpoints:

- `set_gpt_weights?weights_path=...`
- `set_sovits_weights?weights_path=...`

Both are hit via `urllib.request.urlopen` against `127.0.0.1:9880` with a 30-second timeout.

### 4. Benchmark Evaluation

For each candidate, the script synthesizes three fixed benchmark prompts (technical-sounding sentences chosen to stress pronunciation and pacing) via a POST to the `/tts` endpoint on port 9880. Each request includes the candidate's temperature, top-k, speed factor, and a reference audio path. The returned WAV bytes are saved as `cand_{idx}_{p_idx}.wav` in the nightly eval directory.

Each generated WAV is then scored on three axes:

| Metric | How It's Measured |
|--------|-------------------|
| **Word accuracy** | Whisper transcription of the output WAV is compared to the expected text using a Levenshtein-distance-based word accuracy function (normalized, lowercased, alphanumeric tokens only). |
| **Speaker similarity** | A fingerprint vector is extracted from the reference audio and the candidate output using a log-mel-band energy profile (24 bands, mean + std, L2-normalized). Cosine similarity between fingerprints gives the score. |
| **Real-time factor (RTF)** | Wall-clock time for synthesis divided by audio duration — lower is better. |

These three scores are averaged across all benchmark prompts to produce a composite score for each candidate.

### 5. Promotion Logic

After the full grid sweep, the optimizer reads `history.jsonl` to find the prior best score. If the current best candidate's composite score exceeds that prior best, the run is **promoted**:

1. `best_voice_profile.json` is overwritten with the winning configuration (weights paths, temperature, top-k, speed factor, reference audio path, prompt text, and all scores).
2. The first benchmark sample WAV is saved as `latest_morning_sample.wav` in the eval directory.
3. A JSONL record is appended to `history.jsonl` containing the timestamp, promotion flag, prior best score, new best score, and the full candidate metadata.

This means the TTS backend always serves the best-known configuration, and the history log provides a complete audit trail of nightly improvements.

---

## How It Is Wired Together Under the Hood

### Service Control

The script includes a `svc_ctl` helper that shells out to `sudo /bin/systemctl <action> <unit>`, allowing it to restart or manage systemd units (e.g., the GPT-SoVITS backend) as part of the pipeline.

### Python Environment Isolation

Two separate virtual environments are used:

- **`/opt/gpt-sovits/venv/bin/python3`** — runs GPT-SoVITS inference and training. The `PYTHONPATH` is set to include both the repo root and the `GPT_SoVITS` package directory.
- **`/opt/raphael-tts-dataset/venv/bin/python`** — runs the mining script independently, avoiding dependency conflicts with the inference environment.

### Network Topology

All communication with the TTS backend is over HTTP on localhost (`127.0.0.1:9880`). Three endpoints are used:

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/set_gpt_weights` | GET (query param) | Hot-swap GPT model weights |
| `/set_sovits_weights` | GET (query param) | Hot-swap SoVITS model weights |
| `/tts` | POST (JSON body) | Synthesize speech from text + parameters |

The `/tts` payload includes `text`, `text_lang`, `ref_audio_path`, `prompt_text`, `prompt_lang`, `top_k`, `top_p` (fixed at 0.85), `temperature`, `text_split_method` (`cut1`), `batch_size` (2), `speed_factor`, `media_type` (`wav`), `streaming_mode` (false), and `parallel_infer` (true).

### Data Flow Summary

```
Mining script → WAV files in train_sage/wavs/
                      ↓
              Training (GPT + SoVITS)
                      ↓
         New weight checkpoints in EXP_DIR
                      ↓
    Grid sweep: itertools over (gpt_w, s2_w, temp, top_k, speed)
                      ↓
    Hot-swap weights via HTTP → synthesize 3 benchmark prompts
                      ↓
    Score each candidate (word accuracy, speaker sim, RTF)
                      ↓
    Compare best score vs. history.jsonl prior best
                      ↓
    If improved → promote: write profile JSON + sample WAV + history record
```

The entire pipeline runs as a single script invocation, making it straightforward to schedule via cron or a systemd timer for nightly execution.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 10:27 PM EST.*
