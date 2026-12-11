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

Runs in its own virtualenv and extracts clean speech segments from source audio, aligning them into WAV files and a training list (`sage_train.list`). This produces the raw material for model fine-tuning.

### 2. Benchmark Prompts

The optimizer uses three fixed benchmark sentences — technical, formal-sounding lines — to score every candidate model. These are spoken by the TTS backend and then transcribed back for comparison.

### 3. Audio Fingerprinting (`load_fingerprint`)

Each generated WAV is converted into a compact numerical fingerprint: the script computes a log-mel-style band energy vector (24 bands, mean + std) from active speech frames. This fingerprint enables fast similarity comparisons between candidate outputs without re-running full perceptual evaluation.

### 4. Word Accuracy Scoring (`word_accuracy`)

A dynamic-programming edit-distance function compares the expected benchmark text against the transcribed output, returning a 0–1 accuracy score. This is the primary quality metric driving promotion decisions.

### 5. Service Control (`svc_ctl`)

The script manages systemd units via `sudo systemctl`, restarting the TTS backend after weight promotion so the new model is served immediately.

### 6. Hyperparameter Grid Sweep

The optimizer iterates over combinations of training hyperparameters (learning rate, epochs, batch size, etc.) using `itertools`, trains a model for each combination, evaluates it against the benchmark prompts, and records results in `history.jsonl`.

### 7. Weight Promotion

When a candidate outperforms the current best, its weights are copied into `/opt/gpt-sovits/custom_weights` and the voice profile JSON is updated. The TTS service is restarted to pick up the new weights.

---

## How It Is Deployed and Wired Together

### Data Flow

1. **Mining** → `mine_and_align_sage.py` produces WAVs + `sage_train.list` in `/opt/raphael-tts-dataset/train_sage/`.
2. **Training** → GPT-SoVITS training scripts (invoked via `run_cmd`) consume the training list and produce experiment checkpoints in `…/logs/raphael_sage/`.
3. **Evaluation** → The optimizer sends `BENCHMARK_PROMPTS` to the TTS backend at `127.0.0.1:9880`, captures output WAVs, computes fingerprints and word-accuracy scores, and appends results to `history.jsonl`.
4. **Promotion** → Best weights are copied to `custom_weights/`; `best_voice_profile.json` is written; the systemd TTS unit is restarted.

### Ports & Services

- **`127.0.0.1:9880`** — GPT-SoVITS inference API (the TTS backend the optimizer queries for evaluation).
- The optimizer itself is not a long-running service; it is invoked as a batch job (cron or manual) and exits after completing its sweep.

### Environment & Dependencies

- `PYTHONPATH` is set to include both the repo root and the `GPT_SoVITS` subdirectory so imports resolve correctly.
- Two separate virtualenvs are used: one for GPT-SoVITS inference/training (`/opt/gpt-sovits/venv`) and one for dataset mining (`/opt/raphael-tts-dataset/venv`), isolating dependency conflicts.
- NumPy is used for audio fingerprinting and signal processing; `wave` (stdlib) reads WAV headers and frame data.

### Recent Hardening (from Git history)

- **2-stage stall abort** in the watchdog prevents hung training runs from blocking the pipeline indefinitely.
- **Ticket dedup and max-seq IDs** ensure evaluation results are not double-counted.
- **Secret redaction** prevents sensitive paths or tokens from leaking into logs.
- **4-phase state machine** (`PLAN → VALIDATE → EXECUTE → UPDATE_STATE`) in the harness ensures each optimization cycle follows a safe, auditable sequence.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| TTS | Text-to-Speech | The core capability being optimized — converting text to Raphael's voice |
| STT | Speech-to-Text | Used in evaluation to transcribe TTS output back to text for scoring |
| GPT-SoVITS | Generative Pre-trained Transformer + SoftVC VITS | The specific TTS model architecture used for Raphael's voice |
| RVC | Retrieval-based Voice Conversion | A secondary voice-conversion stage (Hop 2) that further shapes the voice |
| WAV | Waveform Audio File Format | The audio container format for all training and evaluation samples |
| JSONL | JSON Lines | One JSON object per line — used for append-friendly evaluation history |
| RMS | Root Mean Square | Audio energy metric used to identify active speech frames |
| FFT | Fast Fourier Transform | Converts time-domain audio to frequency bands for fingerprinting |
| DP | Dynamic Programming | Algorithm behind the word-accuracy edit-distance scorer |
| CUDA | Compute Unified Device Architecture | NVIDIA GPU platform used for model training and inference |
| VRAM | Video RAM | GPU memory — the optimizer must fit within available VRAM alongside other services |
| systemd | System and Service Manager | Linux init system; the optimizer restarts TTS units via `systemctl` |
| venv | Virtual Environment | Isolated Python package environments to avoid dependency conflicts |
| JSON | JavaScript Object Notation | Structured data format for voice profiles and configuration |
| MiB | Mebibyte | Binary unit of memory (1024 bytes) — relevant for VRAM budgeting |
| IaC | Infrastructure as Code | The homelab uses Ansible playbooks (e.g., `deploy-orin-kokoro.yml`) to deploy and configure these components |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 04:56 AM EST.*
