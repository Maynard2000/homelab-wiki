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

## 2. What Each Component Does (Plain English)

### Optimizer Script (`autonomous_voice_optimizer.py`)

This is the brain of the operation. It performs a multi-stage pipeline:

1. **Data preparation** — Trims and normalizes raw WAV clips using `ffmpeg` (highpass filter at 80 Hz, silence removal, resample to 32 kHz mono PCM). It also extracts MFCC profiles via `librosa` to fingerprint each reference clip for quality comparison.

2. **Model training** — Invokes GPT-SoVITS training stages (S1 and S2) using the experiment name `raphael_sage`, writing logs to `/opt/raphael-tts-dataset/train_sage/logs/raphael_sage`.

3. **Evaluation** — Synthesizes three benchmark prompts through the running GPT-SoVITS backend (localhost port **9880**), then compares the output MFCC embeddings against the reference profile. Results are recorded in `state.json` and appended to `history.jsonl`.

4. **Promotion or rollback** — If quality passes, new weights are promoted to production. Previous weights are backed up to `backup_prev` for instant rollback.

### Benchmark Prompts

The script uses a fixed set of evaluation phrases (e.g., *"Notice, power distribution across all cluster nodes is stable…"*) to ensure consistent quality scoring night over night.

### Verified Clips

A dictionary of eight known-good reference clips (`0008`, `0009`, `0021`, etc.) with their exact expected transcripts serves as ground truth for training validation.

### Sudoers Rule

Grants user `maynard` passwordless control over exactly two services — `gpt-sovits-backend` and `raphael-tts` — and nothing else. This lets the optimizer restart the inference backend after promoting new weights without exposing broader sudo access.

### Systemd Service & Timer

- **Service** (`raphael-tts-nightly-train.service`): A `oneshot` unit running as `maynard` from the train directory. It sets `LD_LIBRARY_PATH` to include CUDA 12.6 and NVIDIA cuDSS/cusparselt libraries from the venv.
- **Timer** (`raphael-tts-nightly-train.timer`): Triggers the service daily at 03:00.

---

## 3. Deployment & Wiring

### Ansible Playbook: `nightly-tts-train.yml`

| Target | Host |
|---|---|
| **Node** | `orin-nano` |
| **Privilege** | `become: true` (root) |

**Key tasks in order:**

1. **Remove deprecated script** — Deletes the old `nightly_tts_trainer.py` from the train directory (cleaned up in a prior iteration).
2. **Deploy optimizer** — Copies `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/`, owned by `maynard`, mode `0755`.
3. **Install sudoers rule** — Writes `/etc/sudoers.d/raphael-tts-train` with `visudo` validation.
4. **Install systemd service** — Writes the unit file with full `LD_LIBRARY_PATH` for CUDA on aarch64.
5. **Reload & enable timer** — Runs `daemon_reload`, then enables and starts `raphael-tts-nightly-train.timer`.

### Data Flow Summary

```
[Timer 03:00] → systemd service
  → autonomous_voice_optimizer.py (maynard)
    → ffmpeg trims WAVs → librosa extracts MFCCs
    → GPT-SoVITS training (S1/S2) → new weights in custom_weights/
    → HTTP POST to localhost:9880 (gpt-sovits-backend) for eval synthesis
    → Compare MFCC embeddings → promote or rollback
    → systemctl restart gpt-sovits-backend (via sudoers rule)
```

### Legacy Cleanup

The playbook `migrate-raphael-voice.yml` explicitly stops and disables the old `raphael-tts` service on **worker-01**, confirming that TTS inference has been consolidated onto **orin-nano** only.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 03:09 PM EST.*
