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

This is the brain of the operation. It performs a full retrain-evaluate-promote cycle:

1. **Data preparation** — Trims and normalizes raw WAV clips from the isolated dataset using `ffmpeg` (high-pass filter at 80 Hz, silence removal, resample to 32 kHz mono PCM). Outputs go to `train_sage/wavs`.
2. **MFCC profiling** — Extracts Mel-frequency cepstral coefficients (20 coefficients, mean + std) from reference clips using `librosa`. These vectors serve as a fingerprint for voice-quality comparison.
3. **Model training** — Invokes GPT-SoVITS training for two stages: S1 (`.ckpt`) and S2 (`.pth`), writing outputs to `custom_weights`.
4. **Evaluation** — Calls the running GPT-SoVITS inference API on `127.0.0.1:9880` with three benchmark prompts. Generated WAVs are compared against reference MFCC profiles to score quality.
5. **Promotion or rollback** — If quality passes, new weights are promoted to production. Previous weights are backed up to `backup_prev`. Results are logged to `state.json` and `history.jsonl`.

The script also maintains a set of **verified clips** (8 specific text-to-clip mappings) that serve as ground-truth references for the voice model.

### The Ansible Playbooks

Two playbooks manage deployment:

- **`nightly-tts-train.yml`** — The primary deployment playbook. It removes the deprecated `nightly_tts_trainer.py`, deploys the new `autonomous_voice_optimizer.py`, installs the sudoers rule, writes the systemd service unit, and enables the 03:00 daily timer.
- **`fix_jetson_units.yml`** — A remediation playbook that creates the systemd drop-in directory and sets `TORCH_FORCE_NO_WEIGHTS_ONLY_LOAD=1` to fix checkpoint loading issues on the Jetson platform. It also reloads systemd and clears any failed state.

### The Sudoers Rule

The optimizer needs to restart the GPT-SoVITS backend service after promoting new weights. Rather than running the entire script as root, a narrowly scoped sudoers rule grants user `maynard` passwordless access to exactly six commands: `start`, `stop`, and `restart` for both `gpt-sovits-backend` and `raphael-tts`.

### The Torch Compatibility Drop-In

The Jetson Orin Nano's ARM64 CUDA stack sometimes fails to load PyTorch checkpoints with the default weights-only loader. The drop-in sets `TORCH_FORCE_NO_WEIGHTS_ONLY_LOAD=1` to force full checkpoint deserialization, ensuring training resumes correctly.

---

## 3. How It Is Deployed and Wired Together

### Deployment Flow

```
Git commit → Ansible playbook → orin-nano
```

The `nightly-tts-train.yml` playbook copies the optimizer script, writes the systemd unit, and enables the timer. The `fix_jetson_units.yml` playbook handles platform-specific fixes.

### Systemd Unit Configuration

The service unit is a `oneshot` type (runs once and exits), configured with:

- **User**: `maynard` (non-root, with scoped sudo for service restarts)
- **Working directory**: `/opt/raphael-tts-dataset/train_sage`
- **LD_LIBRARY_PATH**: Includes paths for CUDA 12.6, cuDSS, cuSPARSE LT, and NVIDIA ARM64 libraries
- **ExecStart**: `/opt/gpt-sovits/venv/bin/python3 -u autonomous_voice_optimizer.py`

The timer fires daily at **03:00**, triggering the service.

### Data Flow

```
Raw WAVs (isolated/) → ffmpeg trim → train_sage/wavs/
                                          ↓
                              GPT-SoVITS training (S1 + S2)
                                          ↓
                              custom_weights/ (new .ckpt + .pth)
                                          ↓
                              Inference API (127.0.0.1:9880)
                                          ↓
                              MFCC comparison vs. benchmarks
                                          ↓
                              Promote or rollback weights
```

### Key Ports and Services

- **9880** — GPT-SoVITS inference API (localhost only), used by the optimizer to generate evaluation samples
- **gpt-sovits-backend** — The production TTS service that serves voice synthesis requests
- **raphael-tts** — The higher-level TTS service that wraps GPT-SoVITS

### Environment Variables

- `TORCH_FORCE_NO_WEIGHTS_ONLY_LOAD=1` — Set via systemd drop-in to fix ARM64 checkpoint loading
- `LD_LIBRARY_PATH` — Set in the service unit to point to CUDA 12.6 and NVIDIA ARM64 libraries on the Jetson Orin Nano

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **TTS** | Text-to-Speech | The core capability — converting text into spoken audio using a trained voice model |
| **MFCC** | Mel-frequency Cepstral Coefficients | A compact numerical representation of audio timbre; used to compare voice quality between model versions |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's GPU computing platform; the Jetson Orin Nano uses CUDA for accelerated model training |
| **PCM** | Pulse-Code Mod

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 08:41 AM EST.*
