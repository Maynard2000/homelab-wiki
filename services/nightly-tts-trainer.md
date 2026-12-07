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

2. **Audio preparation** — Raw isolated clips in `/opt/raphael-tts-dataset/isolated` are trimmed and normalized via `ffmpeg`: a high-pass filter at 80 Hz removes low-frequency rumble, silence is stripped from both ends using a −40 dB threshold, and the output is resampled to 32 kHz mono PCM S16LE. The resulting duration is measured and logged.

3. **S1 (semantic/token) training** — The script loads the upstream YAML config `s1longer-v2.yaml`, overrides key training parameters (epochs, batch size 2, precision `32-true`, save-every-epoch, pretrained checkpoint path, semantic and phoneme TSV paths), writes a custom config `s1_raphael.yaml`, and invokes the GPT-SoVITS training entry point using the GPT-SoVITS venv.

4. **S2 (VITS/acoustic) training** — Similarly, the S2 JSON config is loaded, overridden (epochs, batch size 2, fp16 disabled, GPU 0, pretrained generator and discriminator paths, output directories), written as `s2_raphael.json`, and executed.

5. **Evaluation** — After training, the script locates the latest S1 `.ckpt` and S2 `.pth` files by modification time. It writes a `tts_infer.yaml` inference config pointing to the new weights and the required BERT/HuBERT pretrained models, then restarts the `gpt-sovits-backend` service. It sends benchmark prompts (hardcoded sentences) to the local TTS API at `127.0.0.1:9880` and collects candidate WAVs.

6. **Quality scoring** — Each candidate WAV is compared against a reference clip using MFCC profile similarity (20 coefficients, mean + std concatenated, L2-normalized cosine comparison via `librosa`). The script also measures WAV duration validity.

7. **Promotion or rollback** — If quality metrics pass, the new weights are promoted to production. The previous weights are backed up to `backup_prev`. The script restarts the `raphael-tts` service to serve the updated model.

8. **History logging** — A JSON record (timestamp, epoch counts, promotion status, metrics) is appended to `history.jsonl` for longitudinal tracking.

### Supporting Services

| Service | Role |
|---|---|
| `gpt-sovits-backend` | The live TTS inference server (listens on port 9880); restarted during evaluation to load new weights |
| `raphael-tts` | The production-facing TTS service that serves synthesized audio; restarted after successful promotion |

---

## 3. How It Is Deployed and Wired Together

### Ansible Playbook (`nightly-tts-train.yml`)

The playbook targets `orin-nano` with `become: true` and performs these steps:

1. Removes the deprecated `nightly_tts_trainer.py`.
2. Copies `autonomous_voice_optimizer.py` to the train directory, owned by `maynard`, mode `0755`.
3. Writes the sudoers rule granting `maynard` passwordless control over `start/stop/restart` for exactly two services: `gpt-sovits-backend` and `raphael-tts`.
4. Installs the systemd oneshot service unit with `User=maynard`, `WorkingDirectory` set to the train directory, and a comprehensive `LD_LIBRARY_PATH` covering CUDA 12.6, cuDSS, cuSPARSE, and NVIDIA driver libraries for aarch64.
5. Reloads systemd and enables/starts the `raphael-tts-nightly-train.timer`.

### Systemd Unit Details

```ini
[Unit]
Description=Autonomous Voice & Delivery Optimizer (Orin Nano)
After=network.target

[Service]
Type=oneshot
User=maynard
WorkingDirectory=/opt/raphael-tts-dataset/train_sage
Environment=LD_LIBRARY_PATH=<CUDA + NVIDIA paths>
ExecStart=/opt/gpt-sovits/venv/bin/python3 -u /opt/raphael-tts-dataset/train_sage/autonomous_voice_optimizer.py
```

The timer fires daily at 03:00. Because the service is `Type=oneshot`, systemd waits for the script to exit before considering the run complete.

### Data Flow Summary

```
isolated/ (raw clips)
  → ffmpeg trim/normalize → train_sage/wavs/
  → S1 training (semantic tokens) → logs/raphael_sage/logs_s1/
  → S2 training (acoustic model)  → logs/raphael_sage/logs_s2/
  → custom_weights/*.ckpt + *.pth
  → tts_infer.yaml written → gpt-sovits-backend restarted
  → benchmark inference via HTTP :9880 → nightly_eval/cand_*.wav
  → MFCC comparison → promote or skip
  → raphael-tts restarted (if promoted)
  → history.jsonl appended
```

### Key Ports and Interfaces

| Interface | Port | Protocol |
|---|---|---|
| GPT-SoVITS inference API | 9880 | HTTP (localhost) |

The trainer communicates with the TTS backend exclusively over loopback HTTP, keeping the evaluation traffic isolated from external networks.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 01:48 AM EST.*
