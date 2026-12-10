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

Runs in its own virtualenv and extracts clean speech segments from source audio, aligning them into WAV files and a training list (`sage_train.list`). This is the raw material the model trains on.

### 2. Hyperparameter Grid Sweep

The optimizer iterates over combinations of training hyperparameters (learning rate, batch size, epochs, etc.) using `itertools`. Each combination produces a new experiment under `…/logs/raphael_sage/`.

### 3. Nightly Evaluation & Benchmarking

Three fixed benchmark prompts are synthesized each night via the TTS backend at `127.0.0.1:9880`. The resulting WAVs are scored using:

- **Word accuracy** — a dynamic-programming edit-distance metric comparing expected vs. actual transcription.
- **Audio fingerprinting** — a 48-dimensional log-spectral band vector (mean + std across 24 bands) is computed from each WAV to detect drift or degradation over time.

Results are appended to `history.jsonl` for longitudinal tracking.

### 4. Model Promotion

When a new experiment scores higher than the current best, the optimizer promotes its weights to `/opt/gpt-sovits/custom_weights` and updates `best_voice_profile.json` — a JSON snapshot of the winning hyperparameter configuration.

### 5. Service Control

The script manages the GPT-SoVITS inference service via `systemctl` (restart, reload) to pick up new weights without manual intervention.

---

## How It Is Deployed and Wired Together

### Data Flow

```
Source Audio
  → mine_and_align_sage.py (dataset venv)
    → train_sage/wavs/ + sage_train.list
      → GPT-SoVITS training (GPT-SoVITS venv)
        → logs/raphael_sage/<experiment>/
          → Nightly eval via 127.0.0.1:9880
            → history.jsonl + fingerprint scoring
              → Promote best → custom_weights/
```

### Key Ports & Endpoints

- **`127.0.0.1:9880`** — GPT-SoVITS inference API. The optimizer POSTs benchmark text here and receives synthesized WAV for scoring.

### Python Environments

Two isolated venvs prevent dependency conflicts:

- `/opt/gpt-sovits/venv/bin/python3` — runs training and inference (heavy ML deps: PyTorch, etc.)
- `/opt/raphael-tts-dataset/venv/bin/python` — runs mining/alignment (lighter audio tooling)

### Environment Variables

The optimizer sets `PYTHONPATH` to include both the repo root and `GPT_SoVITS` subdirectory so that model imports resolve correctly during subprocess calls.

### Systemd Integration

Service restarts are handled via `sudo systemctl <action> <unit>`, ensuring the inference backend reloads with new weights after promotion.

---

## Recent Changes (from Git)

Recent commits have focused on hardening the tooling around the optimizer's ecosystem:

- **`reset_sandbox` tool** added with a confirmation gate and boot-timestamp verification via `homelab-iac` inventory — ensures sandbox resets are intentional and validated.
- **Hang-watchdog** (180s timeout) wired into task heartbeats and the ticket engine for reliability.
- **Node rename**: `pi4-worker-01` → `worker-01` across telemetry, triage, and inventory files.
- **Tool fence/think stripping** hardened with syntax retry logic for more robust automated tool invocations.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 02:47 AM EST.*
