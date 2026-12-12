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

This is the brain of the operation. It runs a full retrain-evaluate-promote cycle:

1. **Data preparation** — Trims and normalizes raw WAV clips using `ffmpeg` (highpass filter at 80 Hz, silence removal, resampled to 32 kHz mono PCM). Each clip's duration is measured and logged.
2. **MFCC profiling** — Extracts Mel-frequency cepstral coefficients (20 coefficients) from reference WAVs using `librosa`. These vectors serve as acoustic fingerprints for quality comparison.
3. **Model training** — Invokes GPT-SoVITS training for two stages: S1 (`.ckpt`) and S2 (`.pth`), writing outputs to the custom weights directory.
4. **Evaluation** — Calls the local GPT-SoVITS inference API at `127.0.0.1:9880` with three benchmark prompts. Generated candidate WAVs are compared against reference embeddings using cosine similarity of MFCC profiles.
5. **Promotion or rollback** — If quality passes, new weights are promoted to production. Previous weights are backed up to `backup_prev/` for instant rollback.
6. **State tracking** — Writes results to `state.json` (current status) and appends to `history.jsonl` (run-by-run log).

### Verified Clips

The script maintains a hardcoded set of **verified reference clips** (IDs `0008`, `0009`, `0021`, `0026`, `0038`, `0113`, `0134`, `0161`) with known-good transcriptions. These serve as ground-truth anchors for evaluation — the model must reproduce these phrases convincingly.

### Benchmark Prompts

Three fixed English-language prompts are synthesized each night to test consistency:

- "Notice, power distribution across all cluster nodes is stable…"
- "Confirmed, analysis of the storage array is complete…"
- "Answer, thermal limits on all worker nodes remain well below threshold."

### The Sudoers Rule

The optimizer needs to restart the GPT-SoVITS backend and the `raphael-tts` service after promoting new weights. Rather than running the entire pipeline as root, a narrowly scoped sudoers rule lets user `maynard` run only these specific `systemctl` commands without a password:

- `start|stop|restart gpt-sovits-backend`
- `start|stop|restart raphael-tts`

### Torch Compatibility Drop-in

The `fix_jetson_units.yml` playbook adds a systemd drop-in that sets `TORCH_FORCE_NO_WEIGHTS_ONLY_LOAD=1`. This tells PyTorch to load checkpoints without requiring the full model architecture to be importable — a workaround for GPT-SoVITS checkpoint format quirks on the Jetson platform.

---

## 3. How It Is Deployed and Wired Together

### Deployment via Ansible

Two playbooks manage this service:

**`nightly-tts-train.yml`** (primary setup):
- Removes the deprecated `nightly_tts_trainer.py`
- Deploys `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/`
- Installs the sudoers rule
- Writes the systemd `oneshot` service unit with full `LD_LIBRARY_PATH` for CUDA 12.6 on aarch64
- Enables and starts the 03:00 daily timer

**`fix_jetson_units.yml`** (patch/fix):
- Creates the systemd drop-in directory
- Adds `torch-compat.conf` with the `TORCH_FORCE_NO_WEIGHTS_ONLY_LOAD` environment variable
- Reloads systemd and resets any failed state

### Systemd Unit Details

The service unit is configured as:

- **Type**: `oneshot` (runs to completion, not a daemon)
- **User**: `maynard`
- **WorkingDirectory**: `/opt/raphael-tts-dataset/train_sage`
- **ExecStart**: `/opt/gpt-sovits/venv/bin/python3 -u autonomous_voice_optimizer.py`
- **After**: `network.target` (ensures network is up for any API calls)
- **LD_LIBRARY_PATH**: Includes CUDA 12.6 libs, cuDSS, cuSPARSE LT, and NVIDIA aarch64 paths

### Data Flow

```
Raw WAVs (isolated/)
    → ffmpeg trim/normalize → train_sage/wavs/
    → GPT-SoVITS training → custom_weights/ (.ckpt + .pth)
    → Inference API (127.0.0.1:9880) → nightly_eval/cand_*.wav
    → MFCC comparison → state.json / history.jsonl
    → Promote or rollback weights
    → systemctl restart gpt-sovits-backend + raphael-tts
```

### Key Ports

| Service | Port | Role |
|---|---|---|
| GPT-SoVITS Inference API | `9880` | Local TTS synthesis endpoint used for evaluation |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **TTS** | Text-to-Speech | The core capability — converting text into spoken audio using a trained voice model |
| **MFCC** | Mel-frequency Cepstral Coefficients | Acoustic feature representation used

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 01:06 AM EST.*
