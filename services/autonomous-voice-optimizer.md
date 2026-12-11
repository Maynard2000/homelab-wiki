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

### 2. Benchmark Synthesis & Evaluation

The optimizer uses a fixed set of **benchmark prompts** — three technical sentences covering cluster status, probability reporting, and firmware analysis. Each nightly cycle:

1. **Synthesizes** each benchmark prompt through the running GPT-SoVITS backend at `127.0.0.1:9880`.
2. **Computes a spectral fingerprint** of each output WAV using a 25 ms frame / 10 ms hop windowed FFT, producing a 48-dimensional vector (24 band means + 24 band standard deviations) normalized to unit length.
3. **Scores word accuracy** via a dynamic-programming edit-distance algorithm (Levenshtein-style) comparing the expected text against the STT transcription of the synthesized audio.
4. **Appends results** to `history.jsonl` for longitudinal tracking.

### 3. Hyperparameter Grid Sweep

The script uses `itertools` to generate a combinatorial grid of hyperparameter combinations (e.g., learning rate, batch size, epochs). For each combination it:

- Restarts the GPT-SoVITS training process via `subprocess.run` with `PYTHONPATH` set to the repo root.
- Monitors experiment logs in `…/logs/raphael_sage/`.
- Evaluates the resulting checkpoint against the benchmark suite.

### 4. Model Promotion

When a new configuration scores higher than the current best (tracked in `best_voice_profile.json`), the optimizer:

- Copies the winning checkpoint weights into `/opt/gpt-sovits/custom_weights/`.
- Writes a new `best_voice_profile.json` snapshot.
- Restarts the TTS backend service via `sudo systemctl restart` to load the new weights.

### 5. Service Control

The script manages systemd units directly through `svc_ctl()`, which wraps `sudo /bin/systemctl` with actions like `restart` and `stop`. This ensures the TTS backend picks up new weights without manual intervention.

---

## How It Is Deployed and Wired Together

### Data Flow

```
Source Audio
    │
    ▼
mine_and_align_sage.py ──► sage_train.list + wavs/
    │                              │
    │         ┌────────────────────┘
    │         ▼
    │   GPT-SoVITS Training ◄── hyperparameter grid
    │         │
    │         ▼
    │   Experiment Checkpoints (logs/raphael_sage/)
    │         │
    │         ▼
    │   Nightly Eval ──► history.jsonl
    │         │
    │         ▼
    │   best_voice_profile.json ──► custom_weights/
    │         │
    │         ▼
    │   systemctl restart ──► TTS backend :9880
    │         │
    │         ▼
    │   Live Raphael Voice
```

### Key Ports and Services

- **`127.0.0.1:9880`** — The GPT-SoVITS inference API. The optimizer hits this endpoint to synthesize benchmark audio. The downstream voice pipeline (Kokoro on `orin-nano:8880` → RVC on `z170n:8890`) ultimately serves user-facing speech, but the optimizer tunes the underlying GPT-SoVITS model that feeds into the voice conversion chain.

### Environment Isolation

Two separate Python virtualenvs prevent dependency conflicts:

- **`/opt/gpt-sovits/venv/`** — Houses the GPT-SoVITS inference and training stack (PyTorch, CUDA bindings, model code).
- **`/opt/raphael-tts-dataset/venv/`** — Houses audio processing libraries (librosa, alignment tools) for dataset mining.

The optimizer script itself runs under the system Python but invokes both venvs via absolute paths (`PY_BIN`, `DATASET_PY`).

### Recent Hardening (from Git history)

Recent commits show the optimizer's surrounding harness has been hardened:

- **2-stage stall abort** in the watchdog prevents hung training runs from blocking the nightly cycle indefinitely.
- **Ticket dedup and max-seq IDs** ensure that failure reports don't flood the issue tracker.
- **Secret redaction** strips sensitive values (e.g., `F0_UP_KEY` parameters) from logs and tickets.
- **4-phase state machine** (`PLAN → VALIDATE → EXECUTE → UPDATE_STATE`) governs the harness execution flow, making each optimization cycle auditable and resumable.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **TTS** | Text-to-Speech | The core capability being optimized — converting text into Raphael's spoken voice |
| **STT** | Speech-to-Text | Used in evaluation to transcribe synthesized audio back to text for word-accuracy scoring |
| **WAV** | Waveform Audio File | The raw audio format used for both training data and evaluation output |
| **FFT** | Fast Fourier Transform | The mathematical operation behind spectral fingerprinting — converts time-domain audio into frequency-domain features |
| **RMS** | Root Mean Square | Used to identify active (non-silent) frames in the fingerprinting algorithm |
| **JSONL** | JSON Lines | The format of `history.jsonl` — one JSON object per line, ideal for append-only logs |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's GPU computing platform — required for GPT-SoVITS training and inference |
| **RVC** | Retrieval-based Voice Conversion | The neural voice conversion model (`great_sage_en.pth`) that transforms base TTS prosody into Raphael's target voice timbre |
| **IVF** | Inverted File Index | The search structure used by the RVC model's `.index` file for efficient voice similarity retrieval |
| **VRAM**

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 04:14 PM EST.*
