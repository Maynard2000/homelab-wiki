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

> **Pruned:** The legacy `nightly_tts_trainer.py` script has been explicitly removed by the `nightly-tts-train.yml` playbook. It no longer exists on disk.

---

## 2. What Each Component Does

### Optimizer Script (`autonomous_voice_optimizer.py`)

The core pipeline script. It performs these steps each run:

- **WAV preparation** — Trims silence, applies highpass filtering at 80 Hz, resamples to 32 kHz mono PCM via `ffmpeg`.
- **MFCC profiling** — Extracts 20-bin MFCC features (mean + std) using `librosa` for voice-quality comparison.
- **Model evaluation** — Calls the local GPT-SoVITS inference API at `127.0.0.1:9880` with three benchmark prompts, then compares output MFCC profiles against verified reference clips.
- **Weight promotion** — If quality passes, new `.ckpt`/`.pth` files are moved into `custom_weights`; old weights are backed up to `backup_prev`.
- **State tracking** — Writes `state.json` (current status) and appends to `history.jsonl` (run log).

### Verified Reference Clips

Eight specific clips (`0008`, `0009`, `0021`, `0026`, `0038`, `0113`, `0134`, `0161`) serve as ground-truth references. Each has an exact expected transcription used for alignment scoring.

### Benchmark Prompts

Three fixed English-language prompts are synthesized each night to test voice consistency:

- *"Notice, power distribution across all cluster nodes is stable…"*
- *"Confirmed, analysis of the storage array is complete…"*
- *"Answer, thermal limits on all worker nodes remain well below threshold."*

### Sudoers Rule

Restricts `maynard` to passwordless `systemctl start/stop/restart` for exactly two services: `gpt-sovits-backend` and `raphael-tts`. No other sudo access is granted.

---

## 3. How It Is Deployed and Wired Together

### Deployment via Ansible

The playbook `nightly-tts-train.yml` targets `orin-nano` and performs:

1. Removes the deprecated `nightly_tts_trainer.py`.
2. Copies `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/` (owner: `maynard`, mode `0755`).
3. Writes the sudoers rule with `visudo` validation.
4. Installs the systemd oneshot service unit.
5. Reloads systemd and enables the 03:00 daily timer.

### Systemd Service Configuration

| Setting | Value |
|---|---|
| **Type** | `oneshot` |
| **User** | `maynard` |
| **WorkingDirectory** | `/opt/raphael-tts-dataset/train_sage` |
| **ExecStart** | `/opt/gpt-sovits/venv/bin/python3 -u autonomous_voice_optimizer.py` |

The `LD_LIBRARY_PATH` environment variable is set to include CUDA 12.6 libraries, NVIDIA cuDSS, cuSPARSE, and aarch64 GPU runtime paths — required for PyTorch GPU inference on the Jetson Orin Nano.

### Data Flow

1. **Timer fires** at 03:00 → triggers `raphael-tts-nightly-train.service`.
2. **Optimizer** prepares WAVs, then starts/uses the GPT-SoVITS backend (port `9880`) for inference.
3. **Evaluation** compares candidate outputs against reference MFCC profiles.
4. **Promotion** — passing weights move to `custom_weights`; failures are logged and skipped.
5. **State** is persisted to `nightly_eval/state.json` and `history.jsonl`.

### Legacy TTS Retirement

The `migrate-raphael-voice.yml` playbook explicitly stops and disables the old `raphael-tts` service on `pi4-worker-01`, confirming that TTS serving has been fully migrated to orin-nano.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 06:53 PM EST.*
