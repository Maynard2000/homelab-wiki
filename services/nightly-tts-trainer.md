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

### The Optimizer Script (`autonomous_voice_optimizer.py`)

This is the brain of the operation. It performs a full retrain-and-evaluate cycle:

1. **Data preparation** — Trims and normalizes raw WAV clips using `ffmpeg` (highpass filter at 80 Hz, silence removal, resample to 32 kHz mono PCM).
2. **MFCC profiling** — Extracts Mel-frequency cepstral coefficients from reference clips using `librosa` to build a 40-dimensional voice fingerprint (20 mean + 20 std, L2-normalized).
3. **Model training** — Invokes GPT-SoVITS training for two stages: S1 (`.ckpt`) and S2 (`.pth`).
4. **Evaluation** — Calls the GPT-SoVITS inference API at `127.0.0.1:9880` with three benchmark prompts, then compares cosine similarity of MFCC profiles between reference and generated audio.
5. **Promotion or rollback** — If quality passes threshold, new weights are promoted; previous weights are backed up to `backup_prev/`. Results are logged to `state.json` and `history.jsonl`.

### Verified Clips

The script maintains a hardcoded dictionary of 8 verified reference clips (IDs `0008`–`0161`) with known-good transcriptions. These serve as ground-truth anchors for voice quality comparison.

### Benchmark Prompts

Three fixed English-language prompts are synthesized each night to test consistency:
- Cluster node power distribution
- Storage array integrity analysis
- Worker node thermal limits

### Ansible Playbooks

Two playbooks manage deployment:

- **`nightly-tts-train.yml`** — Full provisioning: removes the deprecated `nightly_tts_trainer.py`, deploys `autonomous_voice_optimizer.py`, installs the sudoers rule, creates the systemd service unit, and enables the 03:00 timer.
- **`fix_jetson_units.yml`** — Hotfix playbook that creates the systemd drop-in directory and sets `TORCH_FORCE_NO_WEIGHTS_ONLY_LOAD=1` to prevent PyTorch from rejecting checkpoints saved with `torch.save` instead of `torch.save_state_dict`.

### Sudoers Rule

Grants user `maynard` passwordless control over exactly two services:
- `gpt-sovits-backend` (start/stop/restart)
- `raphael-tts` (start/stop/restart)

This allows the optimizer to restart the inference server after promoting new weights without granting broad sudo access.

---

## 3. How It Is Deployed and Wired Together

### Deployment Flow

```
Ansible control node
  └─ playbook: nightly-tts-train.yml
       ├─ deploys autonomous_voice_optimizer.py → /opt/raphael-tts-dataset/train_sage/
       ├─ installs sudoers.d/raphael-tts-train
       ├─ writes raphael-tts-nightly-train.service (oneshot, user=maynard)
       └─ enables raphael-tts-nightly-train.timer (daily 03:00)
```

### Systemd Unit Details

The service unit runs as user `maynard` with:
- **Type**: `oneshot` (runs to completion, not a daemon)
- **WorkingDirectory**: `/opt/raphael-tts-dataset/train_sage`
- **LD_LIBRARY_PATH**: Includes CUDA 12.6 paths for aarch64, NVIDIA cuDSS, and cuSPARSELt libraries
- **ExecStart**: `/opt/gpt-sovits/venv/bin/python3 -u autonomous_voice_optimizer.py`

The drop-in `torch-compat.conf` adds:
- `TORCH_FORCE_NO_WEIGHTS_ONLY_LOAD=1` — bypasses PyTorch's strict weights-only loading check

### Data Flow at Runtime

```
03:00 timer fires
  → systemd starts raphael-tts-nightly-train.service
    → autonomous_voice_optimizer.py executes:
        1. Trim WAVs (ffmpeg) → /train_sage/wavs/
        2. Train S1 + S2 (GPT-SoVITS) → /custom_weights/
        3. Restart gpt-sovits-backend (sudo systemctl)
        4. Hit 127.0.0.1:9880 with benchmark prompts
        5. Compare MFCC similarity vs. reference clips
        6. Promote or rollback weights
        7. Append result to history.jsonl, update state.json
```

### Key Ports

| Service | Port | Role |
|---|---|---|
| GPT-SoVITS inference API | `9880` | Local TTS synthesis endpoint used for evaluation |

### Recent Changes

- The deprecated `nightly_tts_trainer.py` has been explicitly removed by the playbook.
- The `fix_jetson_units.yml` playbook addresses a known PyTorch checkpoint-loading incompatibility on the Jetson platform.
- The sudoers rule is validated with `visudo -cf` before deployment to prevent syntax errors.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **TTS** | Text-to-Speech | The core capability — converting text into spoken audio using a trained neural model |
| **MFCC** | Mel-frequency Cepstral Coefficients | Audio feature representation used to compare voice quality

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 06:09 AM EST.*
