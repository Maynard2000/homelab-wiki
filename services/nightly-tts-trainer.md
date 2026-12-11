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
| **Torch compat drop-in** | `/etc/systemd/system/raphael-tts-nightly-train.service.d/torch-compat.conf` | Sets `TORCH_FORCE_NO_WEIGHTS_ONLY_LOAD=1` for safe checkpoint loading |

---

## 2. What Each Component Does (Plain English)

**Autonomous Voice Optimizer** — The brain of the operation. It runs a full retrain-evaluate-promote loop:

1. **Data preparation** — Trims and normalizes raw WAV clips (highpass filter at 80 Hz, silence removal, resample to 32 kHz mono PCM) using `ffmpeg`.
2. **MFCC profiling** — Extracts Mel-frequency cepstral coefficients (20 coefficients) from reference clips via `librosa` to build a voice-quality fingerprint.
3. **Model training** — Invokes GPT-SoVITS training for the experiment named `raphael_sage`, producing S1 (`.ckpt`) and S2 (`.pth`) weight files.
4. **Evaluation** — Calls the local GPT-SoVITS inference API at `127.0.0.1:9880` with three benchmark prompts, then compares the generated audio against reference embeddings using cosine similarity.
5. **Promotion or rollback** — If quality passes, new weights are promoted to production; previous weights are backed up to `backup_prev`. If quality fails, the old weights stay in place.
6. **State tracking** — Writes results to `state.json` and appends a record to `history.jsonl` for long-term trend analysis.

**Verified Clips** — A curated set of 8 reference clips (IDs `0008`–`0161`) with known-good transcriptions, used as ground-truth for evaluation.

**Benchmark Prompts** — Three fixed English sentences synthesized each night to test voice consistency and clarity.

**Sudoers Rule** — Restricts `maynard` to passwordless control of only two services: `gpt-sovits-backend` and `raphael-tts`. This lets the optimizer restart inference after weight promotion without granting broad root access.

**Torch Compat Drop-in** — Sets `TORCH_FORCE_NO_WEIGHTS_ONLY_LOAD=1` to prevent PyTorch from attempting full pickle deserialization of checkpoints, which can fail on certain GPT-SoVITS weight formats.

---

## 3. How It Is Deployed and Wired Together

### Deployment via Ansible

The playbook `nightly-tts-train.yml` targets `orin-nano` and performs:

- Removes the deprecated `nightly_tts_trainer.py`
- Copies `autonomous_voice_optimizer.py` to the train directory (owned by `maynard`, mode `0755`)
- Installs the sudoers rule with `visudo` validation
- Writes the systemd `oneshot` service unit with full `LD_LIBRARY_PATH` for CUDA 12.6 on aarch64
- Enables and starts the `raphael-tts-nightly-train.timer`

A separate fix playbook (`fix_jetson_units.yml`) ensures the `torch-compat.conf` drop-in exists and resets any failed state.

### Systemd Wiring

- **Service** (`raphael-tts-nightly-train.service`): `Type=oneshot`, runs as `maynard`, executes the optimizer script with the GPT-SoVITS venv Python.
- **Timer** (`raphael-tts-nightly-train.timer`): Triggers daily at 03:00.

### Data Flow

```
WAV clips (train_sage/wavs)
  → ffmpeg trim/normalize
  → GPT-SoVITS training (logs in train_sage/logs/raphael_sage)
  → new weights → custom_weights/
  → inference API (127.0.0.1:9880) with benchmark prompts
  → MFCC comparison against verified clips
  → promote or rollback
  → state.json + history.jsonl updated
```

### Key Ports

- **9880** — GPT-SoVITS inference API (localhost only), used for evaluation synthesis.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **TTS** | Text-to-Speech | The core capability — converting text to spoken audio using a trained voice model |
| **MFCC** | Mel-frequency Cepstral Coefficients | Audio fingerprint used to compare voice quality between reference and generated clips |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's GPU computing platform; required for model training on the Orin Nano |
| **PCM** | Pulse-Code Modulation | Raw audio format (s16le = 16-bit little-endian) used for all WAV files |
| **S1 / S2** | Stage 1 / Stage 2 | GPT-SoVITS two-stage training: S1 produces `.ckpt`, S2 produces `.pth` |
| **IaC** | Infrastructure as Code | Ansible playbooks ensure the entire setup is reproducible and version-controlled |
| **oneshot** | (systemd unit type) | A service that runs once and exits — ideal for batch jobs like nightly training |
| **venv** | Virtual Environment | Isolated Python environments prevent dependency conflicts between training and data-prep tooling |
| **LD_LIBRARY_PATH** | (environment variable) | Tells the dynamic linker where to find CUDA shared libraries at runtime |
| **cosine similarity** | (metric) | Measures how close two vectors (MFCC profiles) are — higher = better voice match |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 02:25 AM EST.*
