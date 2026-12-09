# Autonomous Voice Optimizer

## Overview

The Autonomous Voice Optimizer is a self-tuning pipeline that continuously improves the quality of the homelab's TTS voice — "Raphael" — by running nightly evaluation cycles, sweeping hyperparameter grids, retraining models, and promoting the best-performing configuration automatically. It lives in a single Python script (`autonomous_voice_optimizer.py`) and orchestrates multiple services, datasets, and model weights across the lab.

---

## What Is Installed and Configured

| Component | Path / Endpoint | Purpose |
|-----------|----------------|---------|
| GPT-SoVITS repo | `/opt/gpt-sovits/repo` | Core TTS model code |
| GPT-SoVITS venv | `/opt/gpt-sovits/venv/bin/python3` | Inference/training Python env |
| Dataset venv | `/opt/raphael-tts-dataset/venv/bin/python` | Dataset mining environment |
| Mining script | `/opt/raphael-tts-dataset/mine_and_align_sage.py` | Extract & align training audio |
| Training directory | `/opt/raphael-tts-dataset/train_sage` | WAVs, lists, experiment logs |
| Experiment logs | `…/train_sage/logs/raphael_sage/` | Per-experiment checkpoints |
| Custom weights | `/opt/gpt-sovits/custom_weights` | Promoted model weight files |
| Voice profile | `…/custom_weights/best_voice_profile.json` | JSON snapshot of best config |
| Nightly eval dir | `/opt/raphael-tts-dataset/nightly_eval` | Eval WAVs and history |
| History log | `…/nightly_eval/history.jsonl` | JSONL record of every run |
| TTS backend API | `127.0.0.1:9880` | Running GPT-SoVITS inference |

---

## What Each Component Does (Plain English)

### 1. Dataset Mining (`mine_and_align_sage.py`)

Runs in its own virtualenv and extracts clean speech segments from source audio, aligning them into WAV files and a training list (`sage_train.list`) that GPT-SoVITS consumes during fine-tuning.

### 2. Nightly Evaluation Cycle

The optimizer script synthesizes a fixed set of **benchmark prompts** (three technical-sounding sentences) against the live TTS backend at `127.0.0.1:9880`. Each run:

- Generates WAV output for every prompt.
- Computes a **word-accuracy score** using a dynamic-programming edit-distance algorithm (Levenshtein-style) that normalizes casing and strips punctuation.
- Extracts a **spectral fingerprint** of each WAV (24-band log-mel mean + std) to compare timbre consistency across runs.
- Appends the full result set to `history.jsonl` for longitudinal tracking.

### 3. Hyperparameter Sweep & Retraining

When the optimizer detects degradation or a scheduled cycle fires, it:

1. Generates a grid of GPT-SoVITS hyperparameter combinations (learning rate, batch size, epochs, etc.).
2. Invokes training via the GPT-SoVITS venv, writing checkpoints into `…/logs/raphael_sage/`.
3. Evaluates each checkpoint against the same benchmark prompts.
4. Promotes the best-scoring weights to `/opt/gpt-sovits/custom_weights` and snapshots the winning config into `best_voice_profile.json`.

### 4. Service Control

The script manages the TTS backend via `systemctl` calls (`svc_ctl` helper), restarting the inference service after weight promotion so the new model goes live immediately.

---

## How It Is Deployed and Wired Together

### Data Flow

```
Source Audio
  → mine_and_align_sage.py (dataset venv)
    → train_sage/wavs/ + sage_train.list
      → GPT-SoVITS training (GPT-SoVITS venv)
        → logs/raphael_sage/ checkpoints
          → Nightly eval (benchmark prompts → 127.0.0.1:9880)
            → history.jsonl + best_voice_profile.json
              → Promoted weights → custom_weights/
                → systemctl restart → live TTS
```

### Key Ports and Endpoints

- **`127.0.0.1:9880`** — The GPT-SoVITS inference API. The optimizer POSTs synthesis requests here during evaluation. This is a local-only binding; no external exposure.

### Environment and Paths

- `PYTHONPATH` is set to include both `/opt/gpt-sovits/repo` and its `GPT_SoVITS` subdirectory, ensuring the training and inference code can resolve internal imports.
- All subprocess calls use `check=True`, so any failure (training crash, eval timeout) halts the pipeline and surfaces the error rather than silently promoting bad weights.

### Spectral Fingerprinting

The `load_fingerprint` function performs a lightweight DSP pass on each generated WAV:

- Frames the signal at 25 ms windows with 10 ms hop.
- Filters to the top 60% RMS-energy frames (active speech only).
- Computes a 1024-point FFT, takes the log-magnitude, splits into 24 frequency bands, and extracts mean + std per band.
- Returns a normalized 48-dimensional vector for cosine-similarity comparison across runs.

This lets the optimizer detect subtle timbre drift even when word accuracy stays high.

### Word Accuracy Scoring

The `word_accuracy` function implements full dynamic-programming edit distance on lowercased, alphanumeric-only token sequences. It returns a ratio between 0.0 (total mismatch) and 1.0 (perfect match), giving a single scalar per prompt that feeds into the promotion decision.

---

## Related Services

The homelab also runs a **Kokoro TTS** service (deployed via `deploy-orin-kokoro.yml` on Orin nodes) exposing `/v1/audio/speech` with a compatible API shape. While the Autonomous Voice Optimizer currently targets the GPT-SoVITS backend, the Kokoro service serves as a secondary or fallback voice engine with its own DSP pipeline (peak normalization, stereo clipping at 0.96 threshold).

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 11:29 AM EST.*
