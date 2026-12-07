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

2. **Audio preparation** — Raw isolated clips in `/opt/raphael-tts-dataset/isolated` are trimmed and normalized via `ffmpeg`: a high-pass filter at 80 Hz removes low-frequency rumble, silence is stripped from both ends, and the output is resampled to 32 kHz mono PCM. The resulting files land in `train_sage/wavs`.

3. **S1 training (text-to-semantic)** — A YAML config (`s1_raphael.yaml`) is generated from the upstream `s1longer-v2.yaml` template. Key settings: batch size 2, full 32-bit precision, save every epoch, and pretrained S1 weights loaded for incremental training. The script invokes the GPT-SoVITS venv Python to run the training step.

4. **S2 training (semantic-to-speech)** — A JSON config (`s2_raphael.json`) is generated from the S2 base config. Settings include batch size 2, fp16 disabled, GPU 0 only, and pretrained S2 generator/discriminator weights. Output weights are saved to `custom_weights`.

5. **Evaluation** — After training, the script locates the latest `.ckpt` and `.pth` files by modification time, writes a `tts_infer.yaml` inference config pointing to those weights, and then calls the GPT-SoVITS backend over HTTP at `127.0.0.1:9880`. It synthesizes three benchmark prompts and compares the output audio against reference clips using MFCC profile similarity (20 MFCCs, mean + std concatenated and L2-normalized).

6. **Promotion or rollback** — If quality passes, new weights are promoted to production. The previous weights are backed up to `backup_prev`. The script then restarts the `gpt-sovits-backend` service and waits 15 seconds for it to come up.

7. **History logging** — A JSON record (timestamp, epoch counts, promotion status, metrics) is appended to `history.jsonl` for long-term trend tracking.

### Supporting Services

| Service | Role |
|---|---|
| **`gpt-sovits-backend`** | The live TTS inference server that serves synthesized speech using the current production weights |
| **`raphael-tts`** | A companion service (likely the frontend/API layer) that the trainer restarts after weight promotion |

### Sudoers Rule

The file `/etc/sudoers.d/raphael-tts-train` grants user `maynard` passwordless `sudo` access to exactly six commands: `start`, `stop`, and `restart` for both `gpt-sovits-backend` and `raphael-tts`. This is the minimum privilege needed for the trainer to cycle the inference services without granting full root.

---

## 3. How It Is Deployed and Wired Together

### Ansible Playbook (`nightly-tts-train.yml`)

The playbook targets `orin-nano` with `become: true` and performs these steps in order:

1. **Cleanup** — Removes the deprecated `nightly_tts_trainer.py` from the train directory.
2. **Deploy script** — Copies `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/`, owned by `maynard`, mode `0755`.
3. **Sudoers** — Writes the sudoers drop-in file with `visudo` validation.
4. **Systemd unit** — Creates the `oneshot` service unit with `User=maynard`, a working directory of the train folder, and a comprehensive `LD_LIBRARY_PATH` covering NVIDIA CUDA 12.6 libraries for aarch64.
5. **Timer activation** — Reloads the systemd daemon, enables and starts `raphael-tts-nightly-train.timer`.

### Data Flow Diagram

```
[isolated/ raw clips]
        │
        ▼  ffmpeg trim + resample
[train_sage/wavs/ clean clips]
        │
        ▼  S1 training (text→semantic)
[logs_s1/ semantic checkpoints]
        │
        ▼  S2 training (semantic→speech)
[custom_weights/ .ckpt + .pth]
        │
        ▼  HTTP inference @ 127.0.0.1:9880
[nightly_eval/ candidate WAVs]
        │
        ▼  MFCC comparison vs. reference
   ┌────┴────┐
   │ Pass?   │
   ├─ Yes ──► promote weights, backup old, restart backend
   └─ No  ──► keep previous weights, log failure
        │
        ▼
[history.jsonl append]
```

### Key Ports and Paths

| Item | Value |
|---|---|
| Inference API | `http://127.0.0.1:9880` |
| S1 config output | `/opt/raphael-tts-dataset/train_sage/s1_raphael.yaml` |
| S2 config output | `/opt/raphael-tts-dataset/train_sage/s2_raphael.json` |
| Experiment name | `raphael_sage` |
| CUDA version | 12.6 (aarch64) |
| Python (training) | `/opt/gpt-sovits/venv/bin/python3` |
| Python (data prep) | `/opt/raphael-tts-dataset/venv/bin/python3` |

### Verified Reference Clips

The script maintains a dictionary of eight verified clips (`0008`, `0009`, `0021`, `0026`, `0038`, `0113`, `0134`, `0161`) with their exact expected transcriptions. These serve as ground-truth references during evaluation to ensure the model hasn't drifted in pronunciation or clarity.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 10:28 AM EST.*
