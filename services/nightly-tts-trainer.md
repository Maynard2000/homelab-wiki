# Nightly TTS Trainer Service

## Overview

The Nightly TTS Trainer is an autonomous voice-model optimization pipeline running on the **orin-nano** host. Every night at 03:00, it retrains the GPT-SoVITS text-to-speech model on the latest dataset, evaluates the resulting voice quality against a set of benchmark prompts, and promotes the new weights into production only if they pass quality checks. The entire system is deployed via Ansible and orchestrated by a systemd timer.

---

## 1. What Is Installed and Configured

| Component | Path / Location | Purpose |
|---|---|---|
| **Trainer script** | `/opt/raphael-tts-dataset/train_sage/autonomous_voice_optimizer.py` | Main Python script that drives the nightly retrain-and-evaluate cycle |
| **GPT-SoVITS repo** | `/opt/gpt-sovits/repo/GPT_SoVITS` | The upstream TTS model codebase (v2) |
| **GPT-SoVITS venv** | `/opt/gpt-sovits/venv` | Python virtualenv with PyTorch, CUDA libs, and model dependencies |
| **Dataset venv** | `/opt/raphael-tts-dataset/venv` | Separate venv for data-prep tooling (librosa, etc.) |
| **Training data** | `/opt/raphael-tts-dataset/train_sage/wavs` | Isolated, trimmed WAV clips used as training corpus |
| **Custom weights** | `/opt/gpt-sovits/custom_weights` | Output directory for trained `.ckpt` (S1) and `.pth` (S2) model files |
| **Backup weights** | `/opt/gpt-sovits/custom_weights/backup_prev` | Previous production weights, kept for rollback |
| **Eval artifacts** | `/opt/raphael-tts-dataset/nightly_eval` | Benchmark WAVs, `state.json`, and `history.jsonl` |
| **Sudoers rule** | `/etc/sudoers.d/raphael-tts-train` | Grants user `maynard` passwordless `systemctl` control over two services only |
| **Systemd service** | `/etc/systemd/system/raphael-tts-nightly-train.service` | `oneshot` unit that runs the trainer script |
| **Systemd timer** | `raphael-tts-nightly-train.timer` | Fires the service daily at 03:00 |

---

## 2. What Each Service and Component Does

### The Training Pipeline (`autonomous_voice_optimizer.py`)

The script executes a multi-stage pipeline in a single run:

1. **State tracking** — Reads `state.json` to determine the current epoch count for both model stages (S1 and S2). Each night increments the epoch by one, enabling incremental fine-tuning rather than training from scratch.

2. **Audio preparation** — Raw isolated clips in `/opt/raphael-tts-dataset/isolated` are trimmed and normalized via `ffmpeg` (high-pass filter at 80 Hz, silence removal, resampled to 32 kHz mono PCM) and placed into the training WAV directory.

3. **S1 training (text-to-semantic)** — A YAML config (`s1_raphael.yaml`) is generated from the base `s1longer-v2.yaml` template. Key settings: batch size 2, full 32-bit precision, save-every-epoch, half-weights saved to the custom weights directory. The pretrained S1 checkpoint is loaded as a starting point. Training runs through the GPT-SoVITS venv Python.

4. **S2 training (semantic-to-speech / VITS)** — A JSON config (`s2_raphael.json`) is generated from a base S2 config. Settings mirror S1: batch size 2, no fp16, save-every-epoch, GPU 0 only. Both pretrained S2G and S2D discriminators are loaded. Output weights land in the custom weights directory.

5. **Inference evaluation** — After training, the script writes a temporary `tts_infer.yaml` pointing at the latest S1 and S2 weights. It then calls the GPT-SoVITS backend API at `127.0.0.1:9880` with three benchmark prompts. Each generated WAV is compared against a reference clip using **MFCC profile similarity** (20 coefficients, mean + std concatenated, L2-normalized, cosine similarity).

6. **Promotion decision** — If the new model's average similarity score meets or exceeds the stored baseline in `state.json`, the weights are **promoted**: current production weights are backed up to `backup_prev/`, and the new ones are moved into place. The `raphael-tts` systemd service is restarted to pick up the new model.

7. **History logging** — Every run appends a JSON record to `history.jsonl` with timestamp, epoch counts, promotion status, and metrics.

### Verified Clips

The script maintains a dictionary of eight verified reference clips (IDs `0008`–`0161`) with known-correct transcriptions. These serve as ground-truth references for evaluation, ensuring the model is scored against audio that is confirmed to match its text.

### Benchmark Prompts

Three fixed English-language prompts are synthesized each night to test delivery quality. These are stable across runs so that scores are comparable over time.

---

## 3. How It Is Deployed and Wired Together

### Ansible Playbook (`nightly-tts-train.yml`)

The playbook targets `orin-nano` with `become: true` and performs four tasks:

| Task | Action |
|---|---|
| Remove old script | Deletes the deprecated `nightly_tts_trainer.py` from the training directory |
| Deploy new script | Copies `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/`, owned by `maynard`, mode `0755` |
| Sudoers rule | Writes `/etc/sudoers.d/raphael-tts-train` allowing `maynard` to start/stop/restart `gpt-sovits-backend` and `raphael-tts` without a password |
| Systemd unit | Writes the service file and enables the timer |

### Systemd Unit

```ini
[Unit]
Description=Autonomous Voice & Delivery Optimizer (Orin Nano)
After=network.target

[Service]
Type=oneshot
User=maynard
WorkingDirectory=/opt/raphael-tts-dataset/train_sage
Environment=LD_LIBRARY_PATH=/opt/gpt-sovits/venv/lib/python3.10/site-packages/nvidia/cudss/lib:...
ExecStart=/opt/gpt-sovits/venv/bin/python3 -u /opt/raphael-tts-dataset/train_sage/autonomous_voice_optimizer.py
```

- **Type=oneshot**: Runs once and exits; not a long-running daemon.
- **User=maynard**: Runs as the `maynard` user, not root. The sudoers rule grants just enough privilege to restart the two TTS services.
- **LD_LIBRARY_PATH**: Explicitly includes CUDA 12.6, cuDSS, cuSPARSELt, and NVIDIA driver paths for aarch64 — required for GPU-accelerated training on the Orin Nano's integrated GPU.

### Port and Service Map

| Service | Port | Role |
|---|---|---|
| `gpt-sovits-backend` | **9880** | Inference API — accepts TTS synthesis requests, used by the trainer for evaluation |
| `raphael-tts` | — | Production TTS service that serves the promoted model to downstream consumers |

### Data Flow

```
isolated/ (raw clips)
  → ffmpeg trim/normalize → train_sage/wavs/
  → S1 training → custom_weights/raphael_sage-e*.ckpt
  → S2 training → custom_weights/raphael_sage_e*.pth
  → tts_infer.yaml written → gpt-sovits-backend (port 9880) queried
  → MFCC similarity scored → promote or discard
  → history.jsonl updated
  → raphael-tts restarted (if promoted)
```

The entire cycle is self-contained: no external orchestration, no cron, no manual intervention. The systemd timer fires at 03:00, the script runs to completion, and the next morning the voice model is either improved or unchanged.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 18:02 UTC.*
