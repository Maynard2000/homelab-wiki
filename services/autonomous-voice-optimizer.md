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

Runs in its own virtualenv and extracts clean speech segments from source audio, aligning them into WAV files and a training list (`sage_train.list`). This produces the raw material the TTS model trains on.

### 2. Nightly Evaluation Cycle

The optimizer synthesizes three benchmark prompts through the live TTS backend at `127.0.0.1:9880`, then scores each output on two axes:

- **Word Accuracy** — A dynamic-programming edit-distance metric comparing the STT transcription of the generated audio against the expected text.
- **Audio Fingerprint** — A 48-dimensional spectral embedding (24 log-mel band means + 24 std-devs, L2-normalized) computed via FFT over 25 ms frames with a 10 ms hop. This fingerprint is compared across runs to detect drift or regression.

Results are appended to `history.jsonl` for longitudinal tracking.

### 3. Hyperparameter Grid Sweep

The script uses `itertools` to iterate over combinations of GPT-SoVITS training hyperparameters (learning rate, batch size, epochs, etc.). For each combination it:

1. Restarts the training service via `systemctl` (`svc_ctl` helper).
2. Runs the GPT-SoVITS training pipeline with `PYTHONPATH` pointed at the repo and `GPT_SoVITS` package.
3. Synthesizes the benchmark prompts with the new checkpoint.
4. Scores them and records results.

### 4. Best-Config Promotion

When a new configuration scores higher than the current best (tracked in `best_voice_profile.json`), the optimizer copies the winning model weights into `/opt/gpt-sovits/custom_weights/` and updates the profile JSON. This makes the improvement live for downstream consumers — specifically the voice pipeline's Hop 2 neural voice conversion stage.

---

## How It Is Deployed and Wired Together

### Service Control

The optimizer manages systemd units directly via `sudo systemctl` calls (restart, stop, start). It does not run as a standalone systemd service itself — it is invoked manually or by a cron/scheduled job for nightly runs.

### Data Flow

```
Source Audio
  → mine_and_align_sage.py (dataset venv)
    → train_sage/wavs/ + sage_train.list
      → GPT-SoVITS training (gpt-sovits venv, repo on PYTHONPATH)
        → logs/raphael_sage/ checkpoints
          → nightly eval synthesis via 127.0.0.1:9880
            → history.jsonl + best_voice_profile.json
              → custom_weights/ (promoted)
```

### Ports and Endpoints

- **`127.0.0.1:9880`** — The GPT-SoVITS inference API. The optimizer hits this endpoint to synthesize benchmark audio during evaluation. This is the same backend that serves the voice pipeline's final output stage.

### Environment Isolation

Two separate Python virtualenvs prevent dependency conflicts:

- `/opt/gpt-sovits/venv/` — GPT-SoVITS inference and training dependencies (PyTorch, CUDA libs, etc.)
- `/opt/raphael-tts-dataset/venv/` — Dataset mining tools (audio processing, alignment libraries)

The optimizer script itself runs under the system Python (`#!/usr/bin/env python3`) and shells out to each venv's interpreter via `subprocess.run`.

### Integration with the Voice Pipeline

The promoted weights in `custom_weights/` feed into the broader Raphael voice pipeline:

1. **Hop 1** (`orin-nano:8880`, `raphael-tts.service`): Kokoro-82M base prosody synthesis at 24 kHz.
2. **Hop 2** (`z170n:8890`, `raphael-rvc.service`): RVC v2 neural voice conversion using `great_sage_en.pth` + `great_sage_en.index` (IVF298, 40 kHz, 400 epochs on 68 verified clips).

The optimizer's nightly cycle ensures these downstream models stay tuned as new training data is mined or hyperparameters are re-evaluated.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| TTS | Text-to-Speech | The core capability being optimized — converting text into Raphael's voice |
| STT | Speech-to-Text | Used in evaluation to transcribe generated audio back to text for word-accuracy scoring |
| RVC | Retrieval-based Voice Conversion | Hop 2's neural conversion model that transforms base prosody into Raphael's target voice |
| FFT | Fast Fourier Transform | The mathematical operation behind the audio fingerprint — converts time-domain audio into frequency bands for comparison |
| JSONL | JSON Lines | The format of `history.jsonl` — one JSON object per line, ideal for append-only logs |
| JSON | JavaScript Object Notation | Format of `best_voice_profile.json` — human-readable config snapshot |
| API | Application Programming Interface | The HTTP interface at `:9880` that the optimizer calls to synthesize test audio |
| venv | Virtual Environment | Python's built-in isolation mechanism — keeps conflicting dependencies separate |
| L2 | L2 Norm (Euclidean) | Normalization applied to the audio fingerprint so comparisons are scale-invariant |
| RMS | Root Mean Square | Used to identify active (non-silent) frames in the fingerprint calculation |
| CUDA | Compute Unified Device Architecture | NVIDIA's GPU computing platform — required for model training and inference |
| IVF | Inverted File Index | The index structure used by the RVC model for efficient audio retrieval during conversion |
| DP | Dynamic Programming | The algorithm behind word-accuracy scoring (Levenshtein/edit-distance matrix) |
| cron | Cron scheduler | Likely the trigger mechanism for nightly runs (time-based job scheduling) |
| systemd | System and Service Manager | Linux init system — the optimizer controls training/inference units via `systemctl` |
| PYTHONPATH | Python Path | Environment variable telling Python where to find modules — set

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 02:59 PM EST.*
