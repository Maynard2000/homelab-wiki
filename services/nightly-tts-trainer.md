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

> **Note:** The legacy `nightly_tts_trainer.py` has been explicitly removed by the Ansible playbook. The active script is `autonomous_voice_optimizer.py`.

---

## 2. What Each Component Does

### Optimizer Script (`autonomous_voice_optimizer.py`)

The core pipeline script performs these steps each night:

- **WAV preparation** — Trims silence, applies highpass filtering (80 Hz), resamples to 32 kHz mono PCM via `ffmpeg`.
- **MFCC profiling** — Extracts 20-bin MFCC features (mean + std) from reference clips using `librosa` for quality comparison.
- **Model training** — Invokes GPT-SoVITS training (S1/S2 stages) using the SoVITS venv Python interpreter.
- **Evaluation** — Sends benchmark prompts to the local TTS backend at `127.0.0.1:9880`, generates candidate WAVs, and compares MFCC profiles against verified reference clips.
- **Promotion/rollback** — Promotes new weights to production if quality passes; otherwise retains previous weights from `backup_prev`.
- **State tracking** — Writes results to `state.json` and appends to `history.jsonl` for audit.

### Verified Clips

The script maintains a hardcoded set of verified reference clips (`0008`, `0009`, `0021`, `0026`, `0038`, `0113`, `0134`, `0161`) with known-good transcriptions used as ground truth during evaluation.

### Benchmark Prompts

Three fixed English-language prompts are synthesized each night to test voice consistency:

- "Notice, power distribution across all cluster nodes is stable…"
- "Confirmed, analysis of the storage array is complete…"
- "Answer, thermal limits on all worker nodes remain well below threshold."

### Sudoers Rule

Restricts `maynard` to passwordless `systemctl` commands for exactly two services:

- `gpt-sovits-backend` (start/stop/restart)
- `raphael-tts` (start/stop/restart)

---

## 3. Deployment and Wiring

### Ansible Playbook: `nightly-tts-train.yml`

Targets `orin-nano` with `become: true`. Key tasks:

1. **Removes** the deprecated `nightly_tts_trainer.py`
2. **Deploys** `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/` (owner: `maynard`, mode `0755`)
3. **Writes** the sudoers rule with `visudo` validation
4. **Installs** the systemd oneshot service unit
5. **Enables and starts** `raphael-tts-nightly-train.timer`

### Systemd Service Unit

```ini
[Unit]
Description=Autonomous Voice & Delivery Optimizer (Orin Nano)
After=network.target

[Service]
Type=oneshot
User=maynard
WorkingDirectory=/opt/raphael-tts-dataset/train_sage
ExecStart=/opt/gpt-sovits/venv/bin/python3 -u \
  /opt/raphael-tts-dataset/train_sage/autonomous_voice_optimizer.py
```

The `LD_LIBRARY_PATH` environment variable is set to include CUDA 12.6 libraries, NVIDIA cuDSS/cuSPARSELT paths, and aarch64 NVIDIA drivers — required for GPU-accelerated training on the Jetson Orin Nano.

### Data Flow

1. **Timer fires** at 03:00 → triggers `raphael-tts-nightly-train.service`
2. **Optimizer script** prepares WAVs, trains model, writes new weights to `custom_weights/`
3. **Evaluation phase** calls `gpt-sovits-backend` at `127.0.0.1:9880` to synthesize benchmark audio
4. **MFCC comparison** determines pass/fail; weights are promoted or rolled back
5. **State files** updated for monitoring and history

### Legacy TTS Retirement

The `migrate-raphael-voice.yml` playbook explicitly stops and disables the legacy `raphael-tts` service on `pi4-worker-01`, confirming that TTS serving has migrated away from the Pi 4 cluster node.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 03:20 AM EST.*
