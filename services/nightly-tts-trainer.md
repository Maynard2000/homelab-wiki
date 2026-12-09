# Nightly TTS Trainer Service

## Overview

The Nightly TTS Trainer is an autonomous voice-model optimization pipeline running on **orin-nano**. Every night at 03:00, it retrains the GPT-SoVITS text-to-speech model on the latest dataset, evaluates voice quality against benchmark prompts, and promotes new weights into production only if they pass quality checks. The system is deployed via Ansible and orchestrated by a systemd timer.

---

## 1. What Is Installed and Configured

| Component | Path / Location | Purpose |
|---|---|---|
| **Optimizer script** | `/opt/raphael-tts-dataset/train_sage/autonomous_voice_optimizer.py` | Main Python script driving the nightly retrain-and-evaluate cycle |
| **GPT-SoVITS repo** | `/opt/gpt-sovits/repo/GPT_SoVITS` | Upstream TTS model codebase (v2) |
| **GPT-SoVITS venv** | `/opt/gpt-sovits/venv` | Python virtualenv with PyTorch, CUDA libs, model deps |
| **Dataset venv** | `/opt/raphael-tts-dataset/venv` | Separate venv for data-prep tooling (librosa, etc.) |
| **Training data** | `/opt/raphael-tts-dataset/train_sage/wavs` | Isolated, trimmed WAV clips used as training corpus |
| **Custom weights** | `/opt/gpt-sovits/custom_weights` | Output directory for trained `.ckpt` (S1) and `.pth` (S2) model files |
| **Backup weights** | `/opt/gpt-sovits/custom_weights/backup_prev` | Previous production weights kept for rollback |
| **Eval artifacts** | `/opt/raphael-tts-dataset/nightly_eval` | Benchmark WAVs, `state.json`, `history.jsonl` |
| **Sudoers rule** | `/etc/sudoers.d/raphael-tts-train` | Grants `maynard` passwordless `systemctl` over TTS services only |
| **Systemd service** | `/etc/systemd/system/raphael-tts-nightly-train.service` | `oneshot` unit that runs the optimizer script |
| **Systemd timer** | `raphael-tts-nightly-train.timer` | Fires the service daily at 03:00 |

---

## 2. What Each Component Does

### Optimizer Script (`autonomous_voice_optimizer.py`)

This is the brain of the pipeline. It performs four phases each night:

1. **Data preparation** — Trims and normalizes raw WAV clips using `ffmpeg` (highpass filter at 80 Hz, silence removal, resample to 32 kHz mono PCM). Extracts MFCC profiles via `librosa` for quality comparison.
2. **Model training** — Invokes GPT-SoVITS training stages (S1 and S2) using the GPT-SoVITS venv Python interpreter, writing checkpoints into `/opt/gpt-sovits/custom_weights`.
3. **Evaluation** — Runs three benchmark prompts through the TTS backend (localhost port `9880`), generates candidate WAVs, and compares their MFCC embeddings against verified reference clips using cosine similarity.
4. **Promotion or rollback** — If quality passes thresholds, new weights are promoted; previous weights are backed up to `backup_prev`. Results are logged to `state.json` and `history.jsonl`.

### Verified Clips & Benchmark Prompts

The script maintains a hardcoded set of **8 verified reference clips** (IDs `0008`–`0161`) with known-good transcriptions, plus **3 benchmark prompts** used during evaluation. These serve as ground-truth anchors for voice quality scoring.

### Systemd Service & Timer

- **Service type**: `oneshot` — runs once per trigger, not a daemon.
- **User**: `maynard`
- **Environment**: `LD_LIBRARY_PATH` is set to include NVIDIA CUDA 12.6 libraries, cuDSS, cuSPARSE LT, and Tegra-specific paths for Jetson acceleration.
- **Timer**: Enabled and started by the playbook, firing daily at 03:00.

### Sudoers Rule

Grants `maynard` passwordless control over exactly two services:

- `gpt-sovits-backend` (start/stop/restart)
- `raphael-tts` (start/stop/restart)

This allows the optimizer to restart the TTS inference server after promoting new weights, without granting broad sudo access.

---

## 3. How It Is Deployed and Wired Together

### Deployment via Ansible

The playbook `nightly-tts-train.yml` targets `orin-nano` and performs these steps:

1. **Removes** the deprecated `nightly_tts_trainer.py` (old script, now replaced).
2. **Deploys** `autonomous_voice_optimizer.py` to the train directory with `0755` permissions.
3. **Writes** the sudoers rule with `visudo` validation.
4. **Installs** the systemd service unit file.
5. **Reloads** systemd and enables/starts the timer.

### Legacy TTS Retirement

The migration playbook `migrate-raphael-voice.yml` explicitly stops and disables the legacy `raphael-tts` service on `pi4-worker-01`, confirming that TTS inference has been consolidated onto orin-nano.

### Data Flow Summary

```
Raw WAVs → ffmpeg trim → train_sage/wavs/
                              ↓
              GPT-SoVITS training (S1 + S2)
                              ↓
              custom_weights/ (new .ckpt + .pth)
                              ↓
              TTS backend (localhost:9880) generates eval WAVs
                              ↓
              MFCC cosine similarity vs. verified clips
                              ↓
              Pass → promote weights, backup old
              Fail → keep previous weights
```

### Key Ports

- **9880** — GPT-SoVITS inference backend on orin-nano (localhost only, used for evaluation synthesis).
- **8880** — Legacy TTS HTTP server (from the Ubuntu deploy playbook; now retired on pi4-worker-01).

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 09:32 AM EST.*
