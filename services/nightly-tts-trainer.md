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

3. **S1 training (text-to-semantic)** — The script loads `configs/s1longer-v2.yaml`, patches it with the next epoch count, batch size of 2, 32-bit precision, and the paths to the semantic TSV and phoneme text files. It writes a custom config (`s1_raphael.yaml`) and invokes the GPT-SoVITS training entry point using the GPT-SoVITS venv. The S1 model learns the mapping from text to semantic tokens.

4. **S2 training (semantic-to-speech)** — Similarly, the S2 config (JSON) is loaded, patched with epoch count, batch size 2, fp16 disabled, GPU 0, and the pretrained S2 generator/discriminator paths. A custom `s2_raphael.json` is written and the S2 training step runs. S2 converts semantic tokens into actual audio waveforms.

5. **Evaluation** — After training, the script locates the latest `.ckpt` and `.pth` weight files, writes a `tts_infer.yaml` pointing to them, and calls the GPT-SoVITS inference API on `127.0.0.1:9880`. It synthesizes three benchmark prompts and compares the output against reference audio using MFCC profile similarity (cosine distance of mean+std feature vectors extracted via librosa).

6. **Promotion or rollback** — If quality passes, new weights are promoted to production. The previous weights are backed up to `backup_prev`. The script then restarts the `gpt-sovits-backend` service (via `sudo systemctl`) and waits 15 seconds for it to come up. A JSON record with timestamp, epoch counts, promotion status, and metrics is appended to `history.jsonl`.

### Supporting Services

| Service | Role |
|---|---|
| **`gpt-sovits-backend`** | The live TTS inference server that serves synthesized speech using the current production weights |
| **`raphael-tts`** | A companion service (likely the frontend/API layer) that the trainer also restarts after promotion |

### Sudoers Rule

The file `/etc/sudoers.d/raphael-tts-train` grants user `maynard` passwordless execution of exactly six `systemctl` commands — start, stop, and restart for `gpt-sovits-backend` and `raphael-tts`. This is a tight least-privilege boundary: the trainer can cycle the production services but cannot touch anything else on the system.

---

## 3. How It Is Deployed and Wired Together

### Deployment via Ansible

The playbook `nightly-tts-train.yml` targets `orin-nano` with `become: true` and performs four tasks:

1. **Cleanup** — Removes the deprecated `nightly_tts_trainer.py` from the train directory.
2. **Script deploy** — Copies `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/`, owned by `maynard`, mode `0755`.
3. **Sudoers** — Writes the sudoers drop-in with `visudo` validation.
4. **Systemd unit + timer** — Installs the oneshot service unit and enables/starts the timer.

### Systemd Unit Details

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

Key points:
- **`Type=oneshot`** — runs to completion, no lingering process.
- **`User=maynard`** — runs as the non-root user; sudoers handles the two privileged service restarts.
- **`LD_LIBRARY_PATH`** — explicitly sets CUDA and NVIDIA library paths for the Orin Nano's ARM64 GPU stack (CUDA 12.6).
- **`-u` flag** — unbuffered Python output so logs stream to journald in real time.

### Data Flow Diagram

```
isolated/ (raw clips)
    │
    ▼  ffmpeg trim + resample
train_sage/wavs/ (clean 32kHz mono)
    │
    ▼  S1 training (text→semantic)
logs/raphael_sage/logs_s1/
    │
    ▼  S2 training (semantic→speech)
custom_weights/raphael_sage_e*.pth + .ckpt
    │
    ▼  inference eval on 127.0.0.1:9880
nightly_eval/cand_*.wav  →  MFCC comparison
    │
    ▼  promote or rollback
custom_weights/ (production)  +  backup_prev/
    │
    ▼  sudo systemctl restart
gpt-sovits-backend  +  raphael-tts
```

### Port and Network

The inference evaluation hits `127.0.0.1:9880` — the GPT-SoVITS backend's local API port. No external network access is required during training; everything is loopback.

### State and History

- **`state.json`** — persists epoch counters across runs so each night continues from where the last one left off.
- **`history.jsonl`** — append-only log of every nightly run with timestamp, epochs, promotion flag, and quality metrics. Useful for trend analysis and debugging regressions.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 12:35 PM EST.*
