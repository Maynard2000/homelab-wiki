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

### 2. Benchmark Synthesis & Evaluation

The optimizer synthesizes three fixed benchmark prompts through the GPT-SoVITS backend at `127.0.0.1:9880`. Each run produces WAV files stored in the nightly eval directory. A **fingerprint** function computes a 48-dimensional spectral embedding (24 band means + 24 band standard deviations from a log-mel-style FFT) of each output, enabling cosine-similarity comparison across runs to detect drift or regression.

### 3. Word Accuracy Scoring

A dynamic-programming edit-distance function (`word_accuracy`) compares the expected benchmark text against the STT-transcribed output, producing a 0–1 score. This is the primary quality metric the optimizer uses to rank configurations.

### 4. Hyperparameter Sweep & Promotion

The script iterates over a grid of GPT-SoVITS hyperparameters (via `itertools`), trains each configuration, evaluates it against the benchmark prompts, and promotes the best-scoring weights to `/opt/gpt-sovits/custom_weights`. The winning configuration is saved as `best_voice_profile.json` for reproducibility.

### 5. Service Control

The optimizer manages the GPT-SoVITS inference service via `systemctl` (restart after weight promotion, stop during training to free GPU memory). It uses `sudo /bin/systemctl` for unit lifecycle management.

---

## How It Is Deployed and Wired Together

### Data Flow

```
Source Audio
  → mine_and_align_sage.py (dataset venv)
    → train_sage/wavs/ + sage_train.list
      → GPT-SoVITS training (GPT-SoVITS venv)
        → logs/raphael_sage/ checkpoints
          → nightly_eval/ benchmark WAVs
            → fingerprint + word_accuracy scoring
              → best config promoted to custom_weights/
                → systemctl restart → live at 127.0.0.1:9880
```

### Ports & Services

- **`127.0.0.1:9880`** — GPT-SoVITS inference API (the "Hop 2" neural voice conversion endpoint in the broader voice pipeline). The optimizer reads from and writes to this endpoint.
- The optimizer itself is not a long-running service; it runs as a batch script (likely triggered by a cron job or systemd timer) during nightly maintenance windows.

### Environment & Dependencies

- `PYTHONPATH` is set to include both the repo root and `GPT_SoVITS/` subdirectory so imports resolve correctly.
- NumPy is used for spectral fingerprinting and audio analysis.
- The script uses only stdlib (`urllib`, `wave`, `subprocess`, `json`, `yaml`) plus NumPy — no heavy ML framework imports at the orchestration layer.

### Recent Hardening (from commits)

- **Tool safety invariant** synced with `harness_policy.MUTATING_TOOLS` — ensures the optimizer's mutating actions (weight promotion, service restarts) are gated by an explicit allowlist.
- **2-stage stall abort** in the watchdog — if training hangs, the system first attempts a graceful timeout, then force-kills.
- **Ticket dedup and max-seq IDs** — evaluation failures generate tickets with deduplication to avoid spamming the issue tracker.
- **Secret redaction** — any logs or tickets produced by the optimizer strip credentials before writing.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| TTS | Text-to-Speech | The core capability being optimized — converting text to Raphael's voice |
| STT | Speech-to-Text | Used to transcribe benchmark outputs for word-accuracy scoring |
| GPT-SoVITS | Generative Pre-trained Transformer + SoftVC VITS | The specific TTS model architecture being trained and tuned |
| RVC | Retrieval-based Voice Conversion | Related voice conversion technique used in the pipeline's Hop 2 |
| FFT | Fast Fourier Transform | Mathematical operation used in spectral fingerprinting to compare audio outputs |
| JSONL | JSON Lines | File format for the history log — one JSON object per line, ideal for append-only records |
| API | Application Programming Interface | The HTTP endpoint at port 9880 that the optimizer queries for synthesis |
| WAV | Waveform Audio File Format | The audio container format for all training and evaluation samples |
| RMS | Root Mean Square | Audio energy metric used to filter active speech frames during fingerprinting |
| IaC | Infrastructure as Code | The broader homelab philosophy — this optimizer's config and deployment are version-controlled |
| VRAM | Video RAM | GPU memory constraint — training must stop inference to free VRAM for model updates |
| DP | Dynamic Programming | Algorithm technique used in the word-accuracy edit-distance calculation |
| Cron | Time-based job scheduler | Likely trigger mechanism for nightly optimizer runs |
| Venv | Virtual Environment | Isolated Python environments preventing dependency conflicts between mining and training |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 03:43 AM EST.*
