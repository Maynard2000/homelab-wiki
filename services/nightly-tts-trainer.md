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

This is the brain of the nightly pipeline. It performs four phases in sequence:

1. **Data preparation** — Trims and normalizes raw WAV clips using `ffmpeg` (highpass filter at 80 Hz, silence removal, resample to 32 kHz mono PCM). Extracted MFCC profiles (20 coefficients, mean + std) are computed via `librosa` for quality fingerprinting.

2. **Model training** — Invokes GPT-SoVITS training for stage S1 (`.ckpt`) and stage S2 (`.pth`) using the GPT-SoVITS venv's Python interpreter. Training logs land in `/opt/raphael-tts-dataset/train_sage/logs/raphael_sage`.

3. **Evaluation** — Generates speech from three fixed benchmark prompts via the local GPT-SoVITS inference API at `127.0.0.1:9880`. Each candidate WAV is compared against verified reference clips using MFCC cosine similarity. A set of eight verified reference clips (IDs `0008`–`0161`) serves as ground truth.

4. **Promotion or rollback** — If quality passes threshold, new weights are moved into `/opt/gpt-sovits/custom_weights` and the previous weights are backed up to `backup_prev`. The TTS backend is restarted via `systemctl` (permitted by the sudoers rule). Results are appended to `history.jsonl` and `state.json` is updated.

### Supporting Services

- **`raphael-tts.service`** — A `ThreadingHTTPServer` on port **8880** that serves synthesized audio. Deployed by `deploy_raphael_tts_ubuntu.yml`. Runs as user `maynard` with `Restart=always`.
- **`gpt-sovits-backend`** — The GPT-SoVITS inference server on port **9880** that the optimizer calls during evaluation.
- **Legacy `raphael-tts` on `pi4-worker-01`** — Explicitly stopped and disabled by `migrate-raphael-voice.yml`; TTS has been fully migrated off the Pi 4 cluster.

### Sudoers Rule

Grants user `maynard` passwordless control over exactly four operations:

- `start`, `stop`, `restart` on `gpt-sovits-backend`
- `start`, `stop`, `restart` on `raphael-tts`

No other sudo privileges are granted.

---

## 3. Deployment and Wiring

### Ansible Playbook: `nightly-tts-train.yml`

Targets **orin-nano** with `become: true`. Key tasks:

1. Removes the deprecated `nightly_tts_trainer.py` (replaced by `autonomous_voice_optimizer.py`).
2. Copies the optimizer script to `/opt/raphael-tts-dataset/train_sage/` with mode `0755`, owned by `maynard`.
3. Writes the sudoers rule to `/etc/sudoers.d/raphael-tts-train` (validated with `visudo -cf`).
4. Installs the systemd oneshot service unit with full CUDA `LD_LIBRARY_PATH` pointing into the GPT-SoVITS venv's NVIDIA packages and system CUDA 12.6.
5. Reloads systemd daemon and enables/starts `raphael-tts-nightly-train.timer`.

### Systemd Unit Details

| Field | Value |
|---|---|
| **Type** | `oneshot` |
| **User** | `maynard` |
| **ExecStart** | `/opt/gpt-sovits/venv/bin/python3 -u autonomous_voice_optimizer.py` |
| **WorkingDirectory** | `/opt/raphael-tts-dataset/train_sage` |
| **Timer schedule** | Daily at 03:00 |

### Data Flow

```
WAV clips (train_sage/wavs)
  → ffmpeg trim + resample (32kHz mono)
  → GPT-SoVITS S1/S2 training
  → Inference via 127.0.0.1:9880 (benchmark prompts)
  → MFCC similarity check vs. verified refs
  → Promote weights or rollback
  → Restart raphael-tts (:8880) + gpt-sovits-backend (:9880)
  → Log to history.jsonl / state.json
```

### Port Summary

| Service | Port | Role |
|---|---|---|
| `gpt-sovits-backend` | 9880 | Inference API (eval + production) |
| `raphael-tts` | 8880 | HTTP audio delivery server |

Both services run on **orin-nano** and are restarted by the optimizer script upon successful weight promotion.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 03:45 PM EST.*
