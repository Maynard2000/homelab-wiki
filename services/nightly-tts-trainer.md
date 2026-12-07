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

2. **Audio preparation** — Raw isolated clips in `/opt/raphael-tts-dataset/isolated` are trimmed and normalized via `ffmpeg`: a high-pass filter at 80 Hz removes low-frequency rumble, silence is stripped from both ends using a −40 dB threshold, and the output is resampled to 32 kHz mono PCM. The resulting clips land in `train_sage/wavs`.

3. **S1 (semantic/token) training** — The script generates a custom YAML config (`s1_raphael.yaml`) derived from the upstream `s1longer-v2.yaml`. Key overrides include batch size 2, full 32-bit precision (no mixed-precision), `save_every_n_epoch` set to the current epoch, and paths pointing at the experiment's semantic TSV and phoneme text files. Training runs via the GPT-SoVITS venv Python interpreter.

4. **S2 (VITS/acoustic) training** — A JSON config (`s2_raphael.json`) is generated from a base config with model version pinned to `v2`, batch size 2, `fp16_run` disabled, and GPU 0 selected. Pretrained generator and discriminator weights are injected. Output weights are saved to `custom_weights`.

5. **Evaluation** — After training, the script locates the latest S1 `.ckpt` and S2 `.pth` files by modification time. It writes a `tts_infer.yaml` inference config pointing at those weights plus the BERT and HuBERT base models. It then calls the GPT-SoVITS backend (on `127.0.0.1:9880`) with three benchmark prompts, generates candidate WAVs, and compares each against a reference clip using an MFCC cosine-similarity metric (20 MFCCs, mean + std concatenated, L2-normalized).

6. **Promotion or rollback** — If the quality score passes, the new weights are promoted. The previous production weights are backed up to `backup_prev`. The script then restarts the `gpt-sovits-backend` service (via `sudo systemctl start`) and waits 15 seconds for it to come up.

7. **History logging** — Every run appends a JSON record to `history.jsonl` containing the timestamp, epoch counts for both stages, whether promotion occurred, and the evaluation metrics.

### Benchmark Prompts

Three fixed English-language sentences are used every night to produce candidate audio for quality scoring. These are stable across runs so that scores are comparable over time.

### Verified Clips

A dictionary of eight clip IDs (e.g., `0008`, `0009`, `0021`) maps to their expected transcriptions. These serve as ground-truth references for the MFCC comparison during evaluation.

---

## 3. How It Is Deployed and Wired Together

### Ansible Playbook (`nightly-tts-train.yml`)

The playbook targets `orin-nano` with `become: true` and performs these steps in order:

| Step | Action |
|---|---|
| 1 | Removes the deprecated `nightly_tts_trainer.py` from the train directory |
| 2 | Copies `autonomous_voice_optimizer.py` into `/opt/raphael-tts-dataset/train_sage/`, owned by `maynard`, mode `0755` |
| 3 | Writes `/etc/sudoers.d/raphael-tts-train` granting `maynard` NOPASSWD access to start/stop/restart exactly two services: `gpt-sovits-backend` and `raphael-tts` |
| 4 | Installs the systemd oneshot service unit |
| 5 | Reloads systemd, enables and starts `raphael-tts-nightly-train.timer` |

### Systemd Service Unit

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

The `LD_LIBRARY_PATH` is critical — it points to the NVIDIA CUDA shared libraries inside the venv (cuDSS, cuSPARSE, CUDA 12.6, and the system NVIDIA driver path), ensuring PyTorch can locate GPU kernels on the ARM64 Orin Nano.

### Data Flow Summary

```
isolated/ (raw clips)
  → ffmpeg trim/normalize → train_sage/wavs/
  → S1 training (semantic tokens) → logs_s1/ → .ckpt in custom_weights/
  → S2 training (acoustic model)  → logs_s2/ → .pth in custom_weights/
  → inference via gpt-sovits-backend (port 9880)
  → MFCC evaluation against reference clips
  → promote or rollback weights
  → restart gpt-sovits-backend
  → append to history.jsonl
```

### Port and Service Dependencies

| Service | Role | Port |
|---|---|---|
| `gpt-sovits-backend` | Inference API serving the TTS model | 9880 (localhost) |
| `raphael-tts` | Secondary TTS service (restarted after promotion) | — |
| `raphael-tts-nightly-train.timer` | Triggers the oneshot service at 03:00 daily | — |

The trainer script communicates with the backend over HTTP on `127.0.0.1:9880` to generate candidate audio during evaluation. It uses `sudo systemctl start` to restart the backend after weight promotion, which is why the narrowly-scoped sudoers rule exists.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 06:02 AM EST.*
