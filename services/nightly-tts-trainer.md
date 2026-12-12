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

1. **Data preparation** — Trims and normalizes raw WAV clips using `ffmpeg` (highpass filter at 80 Hz, silence removal, resample to 32 kHz mono PCM). Outputs go to the `wavs/` directory.
2. **MFCC profiling** — Extracts Mel-frequency cepstral coefficients (20 coefficients) from reference clips using `librosa`. These vectors serve as a fingerprint of voice quality for comparison.
3. **Model training** — Invokes GPT-SoVITS training stages (S1 and S2) via subprocess calls, producing new `.ckpt` and `.pth` weight files.
4. **Evaluation** — Calls the local GPT-SoVITS inference API at `127.0.0.1:9880` with three benchmark prompts, generating candidate WAVs. Compares MFCC profiles of candidates against verified reference clips.
5. **Promotion or rollback** — If quality passes threshold, new weights are promoted to production. Previous weights are backed up to `backup_prev/`. Results are logged to `state.json` and `history.jsonl`.

### Verified Clips

The script maintains a hardcoded set of **verified clips** (IDs `0008`, `0009`, `0021`, `0026`, `0038`, `0113`, `0134`, `0161`) with known-good transcriptions. These serve as ground-truth references for voice quality evaluation.

### Benchmark Prompts

Three fixed English-language prompts are synthesized each night to test consistency:

- "Notice, power distribution across all cluster nodes is stable…"
- "Confirmed, analysis of the storage array is complete…"
- "Answer, thermal limits on all worker nodes remain well below threshold."

### Sudoers Rule

Grants user `maynard` passwordless control over exactly two services:

- `gpt-sovits-backend` (start/stop/restart)
- `raphael-tts` (start/stop/restart)

This is scoped tightly — no general sudo access.

### Torch Compatibility Drop-in

The `fix_jetson_units.yml` playbook adds a systemd drop-in that sets `TORCH_FORCE_NO_WEIGHTS_ONLY_LOAD=1`. This tells PyTorch to load checkpoints without requiring the full model architecture to be importable, which is necessary on the Jetson's ARM64 CUDA environment.

---

## 3. How It Is Deployed and Wired Together

### Deployment via Ansible

Two playbooks manage this service:

**`nightly-tts-train.yml`** (primary deployment):
- Removes the deprecated `nightly_tts_trainer.py`
- Deploys `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/`
- Installs the sudoers rule
- Writes the systemd `oneshot` service unit
- Enables and starts the 03:00 daily timer

**`fix_jetson_units.yml`** (patch/fix):
- Creates the systemd drop-in directory
- Writes `torch-compat.conf` with the `TORCH_FORCE_NO_WEIGHTS_ONLY_LOAD` env var
- Reloads systemd and resets any failed state

### Systemd Unit Details

The service unit runs as user `maynard` with:

- **Type**: `oneshot` (runs once per trigger, not a daemon)
- **Working directory**: `/opt/raphael-tts-dataset/train_sage`
- **LD_LIBRARY_PATH**: Includes CUDA 12.6 paths for aarch64, NVIDIA cuDSS, cuSPARSELt, and CUPTI libraries
- **ExecStart**: `/opt/gpt-sovits/venv/bin/python3 -u autonomous_voice_optimizer.py`

### Data Flow

```
Raw WAVs → ffmpeg trim → wavs/ → GPT-SoVITS training → custom_weights/
                                                          ↓
Inference API (127.0.0.1:9880) ← benchmark prompts ← eval script
        ↓
Candidate WAVs → MFCC comparison → promote or rollback
        ↓
state.json + history.jsonl (audit trail)
```

### Key Ports

| Service | Port | Role |
|---|---|---|
| GPT-SoVITS inference API | `9880` | Local TTS synthesis for evaluation |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **TTS** | Text-to-Speech | The core capability — converting text to spoken audio using a trained voice model |
| **MFCC** | Mel-frequency Cepstral Coefficients | Audio fingerprinting technique used to compare voice quality objectively |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's GPU computing platform; required for model training on the Jetson |
| **PCM** | Pulse-Code Modulation | Raw digital audio format (s16le = 16-bit little-endian) used for training clips |
| **CUPTI** | CUDA Profiling Tools Interface | NVIDIA profiling library included in LD_LIBRARY_PATH for GPU performance monitoring |
| **cuDSS** | CUDA Direct Sparse Solver | NVIDIA sparse linear algebra library needed by PyTorch on Jetson |
| **cuSPARSELt** | CUDA Sparse Tensor Library |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 04:56 AM EST.*
