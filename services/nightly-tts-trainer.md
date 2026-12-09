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
| **Systemd timer** | `raphael-tts-nightly-train.timer` | Fires daily at 03:00 to trigger the oneshot service |

---

## 2. What Each Component Does

### Optimizer Script (`autonomous_voice_optimizer.py`)

This is the brain of the nightly pipeline. It performs four phases:

- **Data preparation** — Trims and normalizes raw WAV clips via `ffmpeg` (highpass filter at 80 Hz, silence removal, resample to 32 kHz mono PCM). Each clip's duration is measured and logged.
- **MFCC profiling** — Uses `librosa` to extract 20-dimensional MFCC features from reference clips, producing a normalized 40-element embedding vector (mean + std concatenated). This is used for similarity scoring during evaluation.
- **Model evaluation** — Sends benchmark prompts to the local GPT-SoVITS inference server at `127.0.0.1:9880`, generates candidate WAVs, and compares them against verified reference clips using MFCC cosine similarity.
- **Weight promotion** — If quality thresholds are met, new `.ckpt`/`.pth` files are moved into `/opt/gpt-sovits/custom_weights`; previous weights are backed up to `backup_prev/`.

### Verified Clips & Benchmark Prompts

The script ships with a hardcoded set of **8 verified clips** (IDs `0008`–`0161`) with known-good transcriptions, and **3 benchmark prompts** used for nightly synthesis tests. These serve as ground-truth references for the quality gate.

### Eval Artifacts

- **`state.json`** — Tracks current model version, last successful run timestamp, and quality scores.
- **`history.jsonl`** — Append-only log of every nightly run's metrics (loss, similarity scores, pass/fail).

---

## 3. Deployment & Wiring

### Ansible Playbook: `nightly-tts-train.yml`

The playbook targets `orin-nano` and performs these steps:

1. **Removes** the deprecated `nightly_tts_trainer.py` (old script, now replaced).
2. **Deploys** `autonomous_voice_optimizer.py` from `files/` to `/opt/raphael-tts-dataset/train_sage/`, owned by `maynard`, mode `0755`.
3. **Writes sudoers rule** at `/etc/sudoers.d/raphael-tts-train` — allows `maynard` to start/stop/restart `gpt-sovits-backend` and `raphael-tts` without a password.
4. **Installs systemd service** (`raphael-tts-nightly-train.service`) as a `oneshot` unit running as `maynard` with full CUDA `LD_LIBRARY_PATH` set for Jetson compatibility.
5. **Enables and starts** `raphael-tts-nightly-train.timer` (daily at 03:00).

### Systemd Service Details

```ini
[Unit]
Description=Autonomous Voice & Delivery Optimizer (Orin Nano)
After=network.target

[Service]
Type=oneshot
User=maynard
WorkingDirectory=/opt/raphael-tts-dataset/train_sage
ExecStart=/opt/gpt-sovits/venv/bin/python3 -u /opt/raphael-tts-dataset/train_sage/autonomous_voice_optimizer.py
```

The `LD_LIBRARY_PATH` includes NVIDIA CUDA 12.6 paths specific to the Jetson aarch64 architecture.

### Data Flow Summary

```
Timer (03:00) → systemd oneshot → autonomous_voice_optimizer.py
  → ffmpeg trims WAVs → librosa extracts MFCCs
  → HTTP POST to GPT-SoVITS server (127.0.0.1:9880)
  → Compare candidate WAVs vs verified references
  → Promote weights or rollback
  → Append metrics to history.jsonl
```

### Legacy Cleanup

The `migrate-raphael-voice.yml` playbook explicitly stops and disables the old `raphael-tts` service on `pi4-worker-01`, confirming that TTS inference has been fully migrated to orin-nano.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 12:38 PM EST.*
