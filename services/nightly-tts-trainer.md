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

The script is the brain of the nightly cycle. It performs these steps in sequence:

1. **WAV preparation** — Runs `ffmpeg` on raw clips from the isolated dataset directory, applying a high-pass filter at 80 Hz, silence trimming at both ends (−40 dB threshold), resampling to 32 kHz mono PCM. Output lands in `train_sage/wavs`.

2. **MFCC profiling** — Uses `librosa` to extract 20-dimensional MFCC features from each reference WAV, concatenating mean and standard deviation into a 40-element normalized vector. This profile is used to compare candidate output against the reference voice.

3. **Model evaluation** — Sends benchmark prompts to the local GPT-SoVITS inference server at `127.0.0.1:9880` via HTTP. Three fixed benchmark prompts are synthesized, and the resulting WAVs are compared against reference embeddings using cosine similarity.

4. **Promotion logic** — If quality scores meet thresholds, new weights are promoted from the training output into `/opt/gpt-sovits/custom_weights`. Previous weights are backed up to `backup_prev/`. Results are appended to `history.jsonl` and `state.json` is updated.

### Verified Clips

The script maintains a hardcoded dictionary of eight verified reference clips (IDs `0008` through `0161`) with their exact expected transcriptions. These serve as ground-truth anchors for evaluation.

### Benchmark Prompts

Three fixed English-language prompts are used every night to generate candidate audio for quality scoring:

- *"Notice, power distribution across all cluster nodes is stable…"*
- *"Confirmed, analysis of the storage array is complete…"*
- *"Answer, thermal limits on all worker nodes remain well below threshold."*

### Sudoers Rule

The file `/etc/sudoers.d/raphael-tts-train` grants user `maynard` passwordless `systemctl` access scoped to exactly two services:

- `gpt-sovits-backend` (start/stop/restart)
- `raphael-tts` (start/stop/restart)

This allows the optimizer to restart the inference server during weight promotion without granting broader sudo privileges.

---

## 3. How It Is Deployed and Wired Together

### Ansible Playbook: `nightly-tts-train.yml`

The playbook targets **orin-nano** with `become: true` and performs these tasks:

1. **Removes** the deprecated `nightly_tts_trainer.py` from `train_dir`.
2. **Deploys** `autonomous_voice_optimizer.py` from `../files/` to `/opt/raphael-tts-dataset/train_sage/`, owned by `maynard`, mode `0755`.
3. **Writes** the sudoers rule with `visudo` validation.
4. **Installs** the systemd oneshot service unit.
5. **Reloads** systemd and enables/starts `raphael-tts-nightly-train.timer`.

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

Key details:

- **`Type=oneshot`** — runs to completion, not a long-lived daemon.
- **`LD_LIBRARY_PATH`** — explicitly set to include NVIDIA CUDA shared libraries (cudss, cusparselt, CUDA 12.6, CUPTI) required for GPU-accelerated training on the Jetson Orin Nano.
- **`-u` flag** — unbuffered Python output so logs stream directly to journald.

### Data Flow

```
[03:00 timer fires]
       │
       ▼
autonomous_voice_optimizer.py
       │
       ├─► ffmpeg trims raw WAVs → train_sage/wavs/
       ├─► librosa extracts MFCC profiles
       ├─► HTTP POST to 127.0.0.1:9880 (GPT-SoVITS inference)
       │         with benchmark prompts + reference audio
       ├─► cosine similarity scoring against reference embeddings
       │
       ├─► [pass] promote weights → custom_weights/
       │         backup old → custom_weights/backup_prev/
       │         restart gpt-sovits-backend via sudo systemctl
       │
       └─► [fail] log to history.jsonl, leave weights unchanged
```

### Legacy Service Retirement

The `migrate-raphael-voice.yml` playbook explicitly stops and disables the legacy `raphael-tts` service on `pi4-worker-01`, confirming that TTS training has been fully migrated off the Pi 4 cluster node onto the Orin Nano's GPU. The `deploy_raphael_tts_ubuntu.yml` playbook still deploys the lightweight `raphael-tts` inference server (a `ThreadingHTTPServer` on port **8880**) as a separate `simple` systemd service — this is the production serving endpoint, distinct from the nightly training pipeline on port **9880**.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 06:26 AM EST.*
