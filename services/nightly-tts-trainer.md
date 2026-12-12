# Nightly TTS Trainer Service

## Overview

The Nightly TTS Trainer is an autonomous voice-model optimization pipeline running on **orin-nano**. Every night at **03:00**, it retrains the GPT-SoVITS text-to-speech model on the latest dataset, evaluates voice quality against benchmark prompts, and promotes new weights into production only if they pass quality checks. The system is deployed via Ansible and orchestrated by a systemd timer.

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
| **Torch compat drop-in** | `/etc/systemd/system/raphael-tts-nightly-train.service.d/torch-compat.conf` | Sets `TORCH_FORCE_NO_WEIGHTS_ONLY_LOAD=1` for checkpoint loading |

---

## 2. What Each Component Does (Plain English)

### The Optimizer Script (`autonomous_voice_optimizer.py`)

This is the brain of the operation. It performs a full retrain-and-evaluate cycle:

1. **Data preparation** — Trims and normalizes raw WAV clips using `ffmpeg` (highpass filter at 80 Hz, silence removal, resample to 32 kHz mono PCM). It also extracts MFCC (Mel-frequency cepstral coefficients) profiles from reference clips to build a voice fingerprint for quality comparison.

2. **Model training** — Invokes GPT-SoVITS training in two stages: S1 (`.ckpt` semantic model) and S2 (`.pth` acoustic model), writing output into `/opt/gpt-sovits/custom_weights`.

3. **Evaluation** — Calls the running GPT-SoVITS inference API at `127.0.0.1:9880` with a set of benchmark prompts. It synthesizes speech from the new weights and compares the output's MFCC profile against verified reference clips using cosine similarity.

4. **Promotion or rollback** — If the new model scores above the quality threshold, it's promoted to production. The previous weights are backed up to `backup_prev` for instant rollback. Results are logged to `state.json` and `history.jsonl`.

### The Ansible Playbooks

Two playbooks manage deployment:

- **`nightly-tts-train.yml`** — The primary setup playbook. It deploys the optimizer script, installs the sudoers rule, creates the systemd service unit, and enables the 03:00 timer. It also cleans up the deprecated `nightly_tts_trainer.py`.

- **`fix_jetson_units.yml`** — A targeted fix playbook for orin-nano. It creates a systemd drop-in directory and sets `TORCH_FORCE_NO_WEIGHTS_ONLY_LOAD=1` to resolve PyTorch checkpoint-loading compatibility issues on the Jetson platform. It also resets any failed service state.

### The Sudoers Rule

The script needs to restart the GPT-SoVITS backend service after promoting new weights. Rather than running the entire training pipeline as root, a narrowly scoped sudoers rule grants the `maynard` user passwordless access to exactly six commands: `start`, `stop`, and `restart` for both `gpt-sovits-backend` and `raphael-tts`.

### The Torch Compatibility Drop-in

The Jetson's ARM64 CUDA stack sometimes fails to load PyTorch checkpoints with the default loader. The drop-in file sets `TORCH_FORCE_NO_WEIGHTS_ONLY_LOAD=1`, forcing a weights-only load path that bypasses the issue.

---

## 3. How It's Deployed and Wired Together

### Deployment Flow

```
Ansible control node
  └─ playbook: nightly-tts-train.yml
       ├─ copies autonomous_voice_optimizer.py → orin-nano
       ├─ writes /etc/sudoers.d/raphael-tts-train
       ├─ writes systemd service unit
       └─ enables raphael-tts-nightly-train.timer
```

### Runtime Data Flow

1. **Timer fires at 03:00** → systemd starts `raphael-tts-nightly-train.service` (type `oneshot`, user `maynard`).
2. **Service runs** the optimizer script via `/opt/gpt-sovits/venv/bin/python3` with `LD_LIBRARY_PATH` pointing to CUDA 12.6 and NVIDIA driver libraries on aarch64.
3. **Script prepares data** from `/opt/raphael-tts-dataset/train_sage/wavs`, then invokes GPT-SoVITS training.
4. **Script evaluates** by calling the GPT-SoVITS inference API on `127.0.0.1:9880` with benchmark prompts.
5. **Script promotes or rolls back** weights in `/opt/gpt-sovits/custom_weights`, then restarts the backend via `sudo systemctl restart gpt-sovits-backend`.
6. **Results logged** to `state.json` (current state) and `history.jsonl` (append-only run history).

### Key Ports and Services

- **`9880`** — GPT-SoVITS inference API (localhost only), used for evaluation synthesis
- **`gpt-sovits-backend`** — The production TTS service that serves synthesized speech
- **`raphael-tts`** — The higher-level TTS wrapper service

### Environment Details

The service unit sets a comprehensive `LD_LIBRARY_PATH` covering:
- NVIDIA cuDSS and cuSPARSELt libraries from the GPT-SoVITS venv
- CUDA 12.6 runtime and target libraries (`/usr/local/cuda-12.6/`)
- ARM64 NVIDIA driver libraries (`/usr/lib/aarch64-linux-gnu/nvidia`)

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **TTS** | Text-to-Speech | The core capability — converting text into spoken audio using a trained voice model |
| **MFCC** | Mel-frequency Cepstral Coefficients | Audio feature representation used to compare voice quality between model outputs and reference clips |
| **PCM** | Pulse-Code Modulation | Raw digital audio format; the training WAVs are encoded as 16-bit PCM at 32 kHz |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's GPU computing platform; required for

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 12:26 PM EST.*
