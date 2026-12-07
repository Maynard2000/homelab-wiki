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

2. **Audio preparation** — Raw isolated clips in `/opt/raphael-tts-dataset/isolated` are trimmed and normalized via `ffmpeg`: a high-pass filter at 80 Hz removes low-frequency rumble, silence is stripped from both ends, and the output is resampled to 32 kHz mono PCM. The result lands in `WAV_DIR`.

3. **S1 training (text-to-semantic)** — The script loads `configs/s1longer-v2.yaml`, patches it with the current epoch count, batch size of 2, full 32-bit precision, and the path to the pretrained S1 checkpoint. It writes a custom config (`s1_raphael.yaml`) and invokes the GPT-SoVITS training entry point using the GPT-SoVITS venv. Output logs go to `logs_s1/` and weights are saved to `WEIGHTS_DIR`.

4. **S2 training (semantic-to-speech)** — Similarly, the S2 config (a JSON file) is loaded, patched with epoch count, batch size 2, fp16 disabled, GPU 0, and pretrained S2G/S2D checkpoints. The custom config (`s2_raphael.json`) is written and training runs. Weights land in `WEIGHTS_DIR` as `.pth` files.

5. **Evaluation** — After training, the script identifies the latest S1 (`.ckpt`) and S2 (`.pth`) weight files by modification time. It writes a temporary `tts_infer.yaml` pointing to these new weights, then calls the inference backend on `127.0.0.1:9880` with a set of benchmark prompts. Each generated WAV is compared against a reference clip using MFCC profile similarity (20 coefficients, mean + std, L2-normalized). If the cosine similarity meets the quality threshold, the new weights are **promoted**.

6. **Promotion and restart** — On promotion, the script restarts the `gpt-sovits-backend` service via `sudo systemctl start gpt-sovits-backend`, waits 15 seconds, then starts `raphael-tts`. The inference config is rewritten to point at the new weights.

7. **History logging** — Every run appends a JSON record to `history.jsonl` containing the timestamp, epoch counts, promotion status, and metrics.

### Supporting Services

| Service | Role |
|---|---|
| `gpt-sovits-backend` | The live TTS inference server (listens on port 9880); restarted after weight promotion |
| `raphael-tts` | Downstream TTS delivery service; started after backend restart |

### Sudoers Rule

The file `/etc/sudoers.d/raphael-tts-train` grants user `maynard` passwordless execution of exactly six commands: `start`, `stop`, and `restart` for both `gpt-sovits-backend` and `raphael-tts`. This is the minimum privilege needed for the trainer to cycle the services without root access.

---

## 3. How It Is Deployed and Wired Together

### Ansible Playbook (`nightly-tts-train.yml`)

The playbook targets `orin-nano` with `become: true` and performs these steps in order:

1. Removes the deprecated `nightly_tts_trainer.py` (legacy script).
2. Copies `autonomous_voice_optimizer.py` to the train directory, owned by `maynard`, mode `0755`.
3. Writes the sudoers rule with `visudo` validation.
4. Installs the systemd service unit.
5. Reloads systemd and enables/starts the timer.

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

Key details:
- **Type=oneshot** — runs to completion, not a long-running daemon.
- **User=maynard** — runs unprivileged; only uses `sudo` for the two service restarts.
- **LD_LIBRARY_PATH** — explicitly includes CUDA 12.6, cuDSS, cuSPARSE, and NVIDIA driver paths for the Orin Nano's ARM64 GPU stack.
- **`-u` flag** — unbuffered Python output so logs stream to journald in real time.

### Data Flow Summary

```
isolated/ (raw clips)
    │  ffmpeg trim + resample
    ▼
train_sage/wavs/ (clean 32kHz mono)
    │  S1 training (text→semantic)
    ▼
custom_weights/raphael_sage-e*.ckpt
    │  S2 training (semantic→speech)
    ▼
custom_weights/raphael_sage_e*.pth
    │  inference via 127.0.0.1:9880
    ▼
nightly_eval/cand_*.wav  ──►  MFCC comparison vs reference
    │
    ▼ (if quality passes)
promote weights → restart gpt-sovits-backend → start raphael-tts
    │
    ▼
nightly_eval/history.jsonl (append record)
```

### Ports and Network

| Port | Service | Direction |
|---|---|---|
| 9880 | GPT-SoVITS inference backend | Localhost only; trainer calls it for evaluation and production serves TTS requests |

No external network exposure is required — the trainer and backend communicate over loopback.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 08:14 AM EST.*
