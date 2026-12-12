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

The optimizer synthesizes three benchmark prompts through the live GPT-SoVITS backend on port `9880`. Each prompt is a technical-sounding sentence chosen to stress-test prosody, pacing, and clarity. The generated WAVs are scored using:

- **Word Accuracy** — a dynamic-programming edit-distance metric comparing the expected text against what a STT engine transcribes back from the synthesized audio.
- **Audio Fingerprint** — a 24-band log-mel-spectrum vector (mean + std) extracted via framing, Hanning windowing, and FFT. This fingerprint is compared across runs to detect drift or regression.

Results are appended to `history.jsonl` as a JSONL record per run.

### 3. Hyperparameter Grid Sweep

The script uses `itertools` to generate a combinatorial grid of hyperparameters (e.g., learning rate, batch size, epochs). Each combination triggers a training run via `subprocess` calls into the GPT-SoVITS training pipeline, with `PYTHONPATH` set to include both the repo root and the `GPT_SoVITS` package directory.

### 4. Model Promotion

After evaluation, the best-scoring configuration's weights are copied into `/opt/gpt-sovits/custom_weights`, and a `best_voice_profile.json` is written as a machine-readable snapshot. The TTS backend service is then restarted via `sudo systemctl restart` to pick up the new weights.

### 5. Service Control

The `svc_ctl` helper wraps `systemctl` calls (start, stop, restart) for the relevant systemd units, ensuring the inference backend reloads with fresh model files after promotion.

---

## How It Is Deployed and Wired Together

### Data Flow

1. **Mining** → `mine_and_align_sage.py` produces WAVs + `sage_train.list` in `/opt/raphael-tts-dataset/train_sage/`.
2. **Training** → GPT-SoVITS training script consumes the list, writes checkpoints to `…/logs/raphael_sage/`.
3. **Evaluation** → Optimizer hits `127.0.0.1:9880` (GPT-SoVITS API), synthesizes benchmark prompts, scores output.
4. **Promotion** → Best weights copied to `custom_weights/`, profile JSON updated, service restarted.
5. **History** → Every run's scores appended to `history.jsonl` for longitudinal tracking.

### Ports and Services

- **Port 9880** — GPT-SoVITS inference API on localhost. The optimizer connects here for synthesis during evaluation.
- **systemd units** — The optimizer calls `systemctl` to restart the TTS backend after weight promotion.

### Environment Isolation

Two separate Python virtualenvs are used:
- `/opt/gpt-sovits/venv/` — for model training and inference (heavy ML dependencies).
- `/opt/raphael-tts-dataset/venv/` — for dataset mining (audio processing, alignment tools).

This prevents dependency conflicts between the training stack and the data-prep tooling.

### Recent Hardening (from Git history)

Recent commits show the optimizer's surrounding harness has been hardened: a 4-phase state machine (`PLAN → VALIDATE → EXECUTE → UPDATE_STATE`), 2-stage stall abort in the watchdog, ticket deduplication, and secret redaction in logs. The `TOOL SAFETY INVARIANT` is synced with `harness_policy.MUTATING_TOOLS` to prevent unsafe operations.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| TTS | Text-to-Speech | The core capability being optimized — converting text into Raphael's voice |
| STT | Speech-to-Text | Used in reverse to verify TTS output quality via transcription accuracy |
| GPT-SoVITS | Generative Pre-trained Transformer + SoftVC VITS | The TTS model architecture powering Raphael's voice synthesis |
| RVC | Retrieval-based Voice Conversion | A secondary voice conversion model (`great_sage_en.pth`) used in the pipeline |
| JSONL | JSON Lines | File format for `history.jsonl` — one JSON object per line, ideal for append-only logs |
| FFT | Fast Fourier Transform | Mathematical operation used to extract frequency-domain audio fingerprints |
| RMS | Root Mean Square | Audio energy metric used to identify active speech frames |
| API | Application Programming Interface | The HTTP endpoint on port 9880 that the optimizer queries for synthesis |
| venv | Virtual Environment | Isolated Python environments preventing dependency conflicts |
| systemd | System and Service Manager | Linux init system managing service lifecycle (start/stop/restart) |
| prosody | — | The rhythm, stress, and intonation of speech — a key quality dimension |
| checkpoint | — | A saved snapshot of model weights at a point during training |
| hyperparameter | — | A configurable training setting (learning rate, batch size) swept by the optimizer |
| edit distance | — | Minimum number of edits to transform one string into another; basis of word accuracy scoring |
| log-mel spectrum | — | A perceptually-motivated frequency representation of audio used for fingerprinting |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 07:28 AM EST.*
