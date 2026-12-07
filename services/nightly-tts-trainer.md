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

2. **Audio preparation** — Raw isolated clips in `/opt/raphael-tts-dataset/isolated` are trimmed and normalized via `ffmpeg`: a high-pass filter at 80 Hz removes low-frequency rumble, silence is stripped from both ends, and the output is resampled to 32 kHz mono PCM. The function returns the duration of each clip in seconds.

3. **S1 training (semantic/token model)** — The script loads the upstream YAML config (`s1longer-v2.yaml`), overrides key parameters (epochs, batch size 2, precision `32-true`, pretrained checkpoint path, semantic/phoneme TSV paths), writes a custom `s1_raphael.yaml`, and invokes the GPT-SoVITS training entry point using the GPT-SoVITS venv. Output weights land in `/opt/gpt-sovits/custom_weights`.

4. **S2 training (VITS acoustic model)** — Similarly, the S2 JSON config is loaded, patched (version `v2`, epochs, batch size 2, `fp16_run: false`, GPU `0`, pretrained generator/discriminator paths, checkpoint and weight directories), written as `s2_raphael.json`, and executed. This produces the `.pth` VITS weights.

5. **Evaluation** — After training, the script stops the production TTS backend (`gpt-sovits-backend`), writes a new `tts_infer.yaml` pointing at the freshly trained S1 `.ckpt` and S2 `.pth` weights, then restarts the backend. It waits 15 seconds for the service to come up, then sends HTTP requests to `127.0.0.1:9880` with three benchmark prompts. Each generated WAV is compared against a reference clip using MFCC profile similarity (20 coefficients, mean + std concatenated, L2-normalized).

6. **Promotion or rollback** — If the cosine similarity of the MFCC profiles meets the quality threshold, the new weights are promoted. The previous production weights are backed up to `backup_prev`. If quality is insufficient, the old weights remain in place.

7. **History logging** — A JSON record (timestamp, epoch counts, promotion status, metrics) is appended to `history.jsonl` for long-term trend tracking.

### Supporting Services

| Service | Role |
|---|---|
| **`gpt-sovits-backend`** | The live TTS inference server (port 9880). The trainer stops it during evaluation to swap weights, then restarts it. |
| **`raphael-tts`** | A secondary TTS service also restarted by the trainer script via `sudo systemctl start raphael-tts`. |

### Sudoers Rule

The file `/etc/sudoers.d/raphael-tts-train` grants user `maynard` passwordless execution of exactly six `systemctl` commands — start, stop, and restart for both `gpt-sovits-backend` and `raphael-tts`. This is the minimum privilege needed for the trainer to cycle services without a full root shell.

---

## 3. How It Is Deployed and Wired Together

### Ansible Playbook (`nightly-tts-train.yml`)

The playbook targets `orin-nano` with `become: true` and performs four tasks:

| Task | What It Does |
|---|---|
| Remove deprecated script | Deletes the old `nightly_tts_trainer.py` from `train_dir` |
| Deploy trainer | Copies `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/`, owned by `maynard`, mode `0755` |
| Install sudoers rule | Writes the sudoers file with `visudo` validation, mode `0440` |
| Install systemd service | Writes the `.service` unit file, then reloads systemd and enables/starts the timer |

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
- **Type=oneshot** — runs once and exits; the timer re-triggers it nightly.
- **User=maynard** — runs as the non-root user, relying on the sudoers rule for the two service-control commands.
- **LD_LIBRARY_PATH** — explicitly includes CUDA 12.6, cuDSS, cuSPARSE, and NVIDIA driver paths so PyTorch can find GPU libraries on the ARM64 Orin Nano.
- **`-u` flag** — unbuffered Python output so logs appear in `journalctl` in real time.

### Data Flow Summary

```
isolated/ (raw clips)
  → ffmpeg trim/normalize → train_sage/wavs/
    → S1 training (semantic) → custom_weights/raphael_sage-e*.ckpt
    → S2 training (acoustic) → custom_weights/raphael_sage_e*.pth
      → stop gpt-sovits-backend
      → write tts_infer.yaml (pointing at new weights)
      → start gpt-sovits-backend (port 9880)
      → HTTP eval requests with benchmark prompts
      → MFCC similarity check
      → promote or keep old weights
      → append to history.jsonl
```

The entire loop is self-contained: no external CI/CD, no manual intervention. The timer fires, the script runs, quality is checked, and the result is logged — all before morning.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 03:14 PM EST.*
