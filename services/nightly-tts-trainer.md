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

1. **Data Preparation** — Trims and normalizes raw WAV clips using `ffmpeg` (highpass filter at 80 Hz, silence removal, resample to 32 kHz mono PCM). Outputs go to the `wavs/` directory.
2. **MFCC Fingerprinting** — Extracts Mel-frequency cepstral coefficients (20 coefficients, mean + std) from reference clips using `librosa`. These normalized vectors serve as voice-quality fingerprints.
3. **Model Training** — Invokes GPT-SoVITS training for the experiment named `raphael_sage`. Logs land in `train_sage/logs/raphael_sage/`.
4. **Evaluation** — Calls the local GPT-SoVITS inference API at `127.0.0.1:9880` with three benchmark prompts. Generated candidate WAVs are compared against reference MFCC profiles to score similarity.
5. **Promotion or Rollback** — If quality passes, new weights are promoted to `custom_weights/`. Previous weights are backed up to `backup_prev/`. Results are logged to `state.json` and `history.jsonl`.

### Verified Clips

The script maintains a hardcoded set of verified reference clips (IDs `0008`, `0009`, `0021`, `0026`, `0038`, `0113`, `0134`, `0161`) with known-good transcriptions. These anchor the evaluation — the model must reproduce these phrases convincingly.

### Benchmark Prompts

Three fixed English sentences are synthesized each night to test consistency:

- *"Notice, power distribution across all cluster nodes is stable…"*
- *"Confirmed, analysis of the storage array is complete…"*
- *"Answer, thermal limits on all worker nodes remain well below threshold."*

### Sudoers Rule

The `maynard` user can run `systemctl start/stop/restart` on exactly two services — `gpt-sovits-backend` and `raphael-tts` — without a password. This lets the optimizer restart the inference server after promoting new weights, without granting broad root access.

### Torch Compatibility Drop-in

The `fix_jetson_units.yml` playbook adds a systemd drop-in that sets `TORCH_FORCE_NO_WEIGHTS_ONLY_LOAD=1`. This tells PyTorch to load checkpoints without requiring the full model architecture to be importable, which is necessary on the Jetson's ARM64 CUDA environment where some ops may differ.

---

## 3. How It Is Deployed and Wired Together

### Deployment via Ansible

Two playbooks manage this service:

- **`nightly-tts-train.yml`** — The primary deployment playbook. It:
  - Removes the deprecated `nightly_tts_trainer.py`
  - Copies `autonomous_voice_optimizer.py` to `train_sage/` (owned by `maynard`, mode `0755`)
  - Installs the sudoers rule
  - Writes the systemd `oneshot` service unit with full `LD_LIBRARY_PATH` for CUDA 12.6 on aarch64
  - Enables and starts the `raphael-tts-nightly-train.timer`

- **`fix_jetson_units.yml`** — A remediation playbook that ensures the `torch-compat.conf` drop-in exists and resets any failed state on the service.

### Systemd Unit Details

The service unit is `Type=oneshot`, meaning systemd considers it "done" when the script exits. It runs as user `maynard` from the `train_sage` working directory. The `LD_LIBRARY_PATH` includes:

- NVIDIA cuDSS and cuSPARSELt libs from the GPT-SoVITS venv
- CUDA 12.6 runtime (`/usr/local/cuda/lib64`, `/usr/local/cuda-12.6/targets/aarch64-linux/lib`)
- CUPTI profiling libs
- System NVIDIA drivers (`/usr/lib/aarch64-linux-gnu/nvidia`)

### Data Flow

```
Raw audio → ffmpeg trim → wavs/
                              ↓
              GPT-SoVITS training (S1 + S2)
                              ↓
              custom_weights/ (new .ckpt + .pth)
                              ↓
              Inference API (127.0.0.1:9880)
                              ↓
              MFCC comparison vs. references
                              ↓
         Pass → promote weights, backup old
         Fail → keep previous weights
                              ↓
              state.json + history.jsonl
```

### Key Ports

| Service | Port | Role |
|---|---|---|
| GPT-SoVITS inference API | `9880` | Local HTTP endpoint for text-to-speech synthesis during evaluation |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **TTS** | Text-to-Speech | The core capability — converting text into spoken audio using a trained neural model |
| **MFCC** | Mel-frequency Cepstral Coefficients | A compact numerical representation of audio timbre; used to compare generated voice quality against references |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's GPU computing platform; the Jetson Orin Nano uses CUDA 12.6 for accelerated training

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 01:42 PM EST.*
