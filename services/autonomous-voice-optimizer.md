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

Runs in its own virtualenv and extracts clean speech segments from source audio, aligning them into WAV files and a training list (`sage_train.list`). This produces the raw material the model trains on.

### 2. Benchmark Prompts & Evaluation

The optimizer uses three fixed benchmark prompts — technical-sounding sentences designed to stress-test pronunciation of numbers, jargon, and cadence. Each nightly cycle synthesizes these prompts through the running TTS backend at `127.0.0.1:9880`, then scores the output.

### 3. Audio Fingerprinting (`load_fingerprint`)

A custom DSP function computes a 48-dimensional spectral fingerprint from each generated WAV:

- Frames the signal at 25 ms windows with 10 ms hop
- Applies a Hann window, filters to the top 60% RMS energy frames
- Runs a 1024-point FFT, takes the log-magnitude spectrum
- Splits into 24 frequency bands, computes mean and std per band
- L2-normalizes the resulting vector

This fingerprint enables cosine-similarity comparison across runs to detect drift or improvement without needing a full reference transcript.

### 4. Word Accuracy Scoring (`word_accuracy`)

Implements a classic Levenshtein distance (edit distance) between the expected benchmark text and the STT-transcribed output. Returns a 0–1 score. This is the primary quality metric the optimizer uses to decide whether a new model checkpoint is better than the current one.

### 5. Service Control (`svc_ctl`)

Wraps `sudo systemctl` to restart or reload the GPT-SoVITS inference service after promoting new weights, ensuring the live TTS endpoint picks up the latest model without manual intervention.

### 6. Hyperparameter Sweep & Promotion

The script iterates over a grid of training hyperparameters (learning rate, batch size, epochs, etc.), trains each configuration, evaluates against the benchmark prompts, and promotes the best-scoring weights to `/opt/gpt-sovits/custom_weights/`. The winning configuration is saved as `best_voice_profile.json` for reproducibility.

---

## How It Is Deployed and Wired Together

### Execution Model

The optimizer runs as a standalone Python script — not a long-running systemd service. It is invoked (likely via cron or a systemd timer) on a nightly schedule. Each invocation:

1. **Mines** fresh or cached training data via `mine_and_align_sage.py`
2. **Trains** multiple model variants using the GPT-SoVITS venv
3. **Synthesizes** benchmark audio through the live TTS API at `127.0.0.1:9880`
4. **Scores** each variant using word accuracy and spectral fingerprinting
5. **Promotes** the best variant's weights and restarts the inference service

### Key Data Flows

- **Training data**: Source audio → `mine_and_align_sage.py` → `/opt/raphael-tts-dataset/train_sage/wavs/` + `sage_train.list`
- **Model weights**: Training output → `/opt/raphael-tts-dataset/train_sage/logs/raphael_sage/` → promoted to `/opt/gpt-sovits/custom_weights/`
- **Evaluation audio**: TTS API (`127.0.0.1:9880`) → `/opt/raphael-tts-dataset/nightly_eval/` → scored and logged to `history.jsonl`
- **Profile snapshot**: Best config → `best_voice_profile.json` (consumed by the TTS service on restart)

### Ports and Services

- **`127.0.0.1:9880`** — The GPT-SoVITS inference API. The optimizer hits this endpoint to generate benchmark audio. After promoting new weights, it restarts the underlying systemd unit to load them.
- **`PYTHONPATH`** — Set to include both `/opt/gpt-sovits/repo` and the `GPT_SoVITS` subdirectory so that training scripts can import model internals.

### Environment Isolation

Two separate virtualenvs prevent dependency conflicts:

- `/opt/gpt-sovits/venv` — GPT-SoVITS inference and training (PyTorch, CUDA, model code)
- `/opt/raphael-tts-dataset/venv` — Dataset mining (audio processing, alignment tools)

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **TTS** | Text-to-Speech | The core capability being optimized — converting text into Raphael's voice |
| **STT** | Speech-to-Text | Used to transcribe generated audio back to text for word-accuracy scoring |
| **DSP** | Digital Signal Processing | The fingerprinting function applies DSP techniques (FFT, framing, windowing) |
| **FFT** | Fast Fourier Transform | Converts audio frames from time domain to frequency domain for spectral analysis |
| **RMS** | Root Mean Square | Measures signal energy per frame; used to filter silence from active speech |
| **JSONL** | JSON Lines | One JSON object per line — used for `history.jsonl` so each eval run is append-only |
| **API** | Application Programming Interface | The TTS backend exposes an HTTP API at port 9880 |
| **GPU** | Graphics Processing Unit | Required for GPT-SoVITS training and inference acceleration |
| **WAV** | Waveform Audio File Format | The audio container format for training data and eval outputs |
| **L2** | L2 Norm (Euclidean) | Normalization applied to fingerprint vectors for cosine-similarity comparison |
| **Hann** | Hann Window | A taper function applied before FFT to reduce spectral leakage |
| **IaC** | Infrastructure as Code | The homelab uses Ansible playbooks (e.g., `deploy-orin-kokoro.yml`) to deploy related services |
| **Levenshtein** | Edit Distance Algorithm | Measures minimum edits between two strings; basis of the word-accuracy metric |
| **JSON** | JavaScript Object Notation | Used for `

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 11:13 AM EST.*
