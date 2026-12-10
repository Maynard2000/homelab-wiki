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

This is the brain of the pipeline. It executes a multi-stage loop:

1. **Data preparation** — Trims and normalizes WAV clips via `ffmpeg` (highpass filter at 80 Hz, silence removal, resample to 32 kHz mono PCM). Each clip's duration is recorded.
2. **MFCC profiling** — Extracts 20-bin MFCC features from reference clips using `librosa`, producing a normalized 40-dimensional embedding vector per clip.
3. **Model training** — Invokes GPT-SoVITS training stages (S1 `.ckpt`, S2 `.pth`) using the GPT-SoVITS venv.
4. **Evaluation** — Sends benchmark prompts to the local GPT-SoVITS inference API (`127.0.0.1:9880`) and collects candidate WAVs. Compares output quality against reference embeddings.
5. **Promotion or rollback** — If quality passes, new weights are promoted to production. Previous weights are backed up to `backup_prev/`. Results are logged to `state.json` and `history.jsonl`.

The script uses a hardcoded set of **verified clips** (IDs `0008`–`0161`) as ground-truth references and three **benchmark prompts** for synthesis evaluation.

### Ansible Playbook (`nightly-tts-train.yml`)

Deploys everything to `orin-nano`:

- Removes the deprecated `nightly_tts_trainer.py` (replaced by the autonomous optimizer).
- Copies `autonomous_voice_optimizer.py` into the train directory with `0755` permissions.
- Writes the sudoers rule scoped to only `gpt-sovits-backend` and `raphael-tts` service control.
- Installs the systemd oneshot service unit with the correct `LD_LIBRARY_PATH` for CUDA 12.6 on aarch64.
- Enables and starts the 03:00 daily timer.

### Sudoers Rule

Grants user `maynard` passwordless `systemctl` access **only** for:

- `gpt-sovits-backend` (start/stop/restart)
- `raphael-tts` (start/stop/restart)

This lets the optimizer restart the inference server after promoting new weights without exposing full sudo.

### Systemd Service & Timer

- **Service** (`raphael-tts-nightly-train.service`): Type `oneshot`, runs as `maynard`, executes the optimizer script with the GPT-SoVITS venv Python.
- **Timer** (`raphael-tts-nightly-train.timer`): Triggers daily at 03:00.

---

## 3. How It's Wired Together

### Deployment Flow

```
Ansible playbook (nightly-tts-train.yml)
  └─► orin-nano
        ├─ Copies optimizer script → /opt/raphael-tts-dataset/train_sage/
        ├─ Writes sudoers → /etc/sudoers.d/raphael-tts-train
        ├─ Installs systemd unit → /etc/systemd/system/
        └─ Enables timer → raphael-tts-nightly-train.timer
```

### Nightly Execution Flow

```
03:00 timer fires
  └─► raphael-tts-nightly-train.service (oneshot)
        └─► autonomous_voice_optimizer.py
              ├─ ffmpeg trims WAVs → train_sage/wavs/
              ├─ librosa extracts MFCC profiles
              ├─ GPT-SoVITS training (S1 → S2)
              ├─ Inference eval via 127.0.0.1:9880
              ├─ Promotes weights → custom_weights/
              └─ Logs results → nightly_eval/
```

### Key Ports & Paths

- **Inference API**: `127.0.0.1:9880` (GPT-SoVITS backend, local only)
- **CUDA libs**: `/usr/local/cuda-12.6/` (aarch64 build)
- **Python interpreters**: Two separate venvs — GPT-SoVITS for model work, dataset venv for audio analysis

### Legacy Cleanup

The `migrate-raphael-voice.yml` playbook explicitly stops and disables the legacy `raphael-tts` service on `pi4-worker-01`, confirming TTS has fully migrated off the Pi 4 cluster onto the Orin Nano.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 10:40 PM EST.*
