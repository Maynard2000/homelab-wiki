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

1. **Data preparation** — Trims and normalizes raw WAV clips using `ffmpeg` (highpass filter at 80 Hz, silence removal, resample to 32 kHz mono PCM). Each clip's duration is measured and logged.
2. **MFCC profiling** — Extracts Mel-frequency cepstral coefficients (20 coefficients) from reference WAVs using `librosa`. These vectors serve as a fingerprint of the target voice quality.
3. **Model training** — Invokes GPT-SoVITS training stages (S1 and S2) via subprocess calls, producing new checkpoint files.
4. **Evaluation** — Calls the local GPT-SoVITS inference API at `127.0.0.1:9880` with a set of **benchmark prompts** (hardcoded English sentences). Generated candidate WAVs are compared against reference embeddings using cosine similarity of MFCC profiles.
5. **Promotion or rollback** — If the new model scores above the quality threshold, weights are promoted to `/opt/gpt-sovits/custom_weights`. The previous weights are backed up to `backup_prev/`. Results are appended to `history.jsonl` and `state.json` is updated.

### The Sudoers Rule

The optimizer needs to restart the GPT-SoVITS backend service after promoting new weights. Rather than giving the `maynard` user full sudo, a narrowly scoped sudoers file allows passwordless execution of only:

- `systemctl start/stop/restart gpt-sovits-backend`
- `systemctl start/stop/restart raphael-tts`

### The Torch Compatibility Drop-in

The `fix_jetson_units.yml` playbook adds a systemd drop-in that sets `TORCH_FORCE_NO_WEIGHTS_ONLY_LOAD=1`. This tells PyTorch to load checkpoints without requiring the full model architecture to be importable, which is necessary on the Jetson's ARM-based CUDA stack where some upstream modules may not be available.

---

## 3. How It Is Deployed and Wired Together

### Deployment via Ansible

Two playbooks manage this service:

| Playbook | Role |
|---|---|
| `nightly-tts-train.yml` | Full install: deploys optimizer script, sudoers rule, systemd service + timer |
| `fix_jetson_units.yml` | Hotfix: adds torch-compat drop-in, reloads systemd, clears failed state |

The main playbook (`nightly-tts-train.yml`) runs as `maynard` with `become: true`. It:

- Removes the deprecated `nightly_tts_trainer.py` (replaced by the autonomous optimizer)
- Copies `autonomous_voice_optimizer.py` to the train directory with `0755` permissions
- Writes the sudoers rule with `visudo` validation
- Installs the systemd oneshot service unit
- Enables and starts the daily timer

### Systemd Service Configuration

The service unit is a `oneshot` type (runs to completion, not a daemon):

- **User:** `maynard`
- **Working directory:** `/opt/raphael-tts-dataset/train_sage`
- **LD_LIBRARY_PATH:** Points to CUDA 12.6 libraries on aarch64, NVIDIA cuDSS/cusparselt in the venv, and system NVIDIA drivers
- **ExecStart:** `/opt/gpt-sovits/venv/bin/python3 -u autonomous_voice_optimizer.py`

The `-u` flag ensures unbuffered output so logs appear in `journalctl` in real time.

### Data Flow

```
Raw WAVs (isolated/)
    │
    ▼  ffmpeg trim + resample
Training WAVs (train_sage/wavs/)
    │
    ▼  GPT-SoVITS S1 + S2 training
New weights (custom_weights/)
    │
    ▼  Inference via 127.0.0.1:9880
Candidate WAVs (nightly_eval/)
    │
    ▼  MFCC cosine similarity vs. benchmarks
Promote / Rollback decision
    │
    ▼  systemctl restart gpt-sovits-backend
Production TTS service updated
```

### Key Ports and Endpoints

- **`127.0.0.1:9880`** — GPT-SoVITS inference API (local only). The optimizer calls this to generate candidate speech samples for quality evaluation.
- **No external ports** — The training pipeline is entirely local; it does not expose any network services.

### Timer Schedule

The `raphael-tts-nightly-train.timer` fires daily at **03:00**. The service runs as a oneshot, so the timer will not re-trigger if a previous run is still active.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **TTS** | Text-to-Speech | The core capability — converting text into spoken audio using a trained voice model |
| **MFCC** | Mel-frequency Cepstral Coefficients | A compact numerical representation of audio timbre; used to compare voice quality between model generations |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's GPU computing platform; the Jetson Orin Nano uses CUDA for accelerated model training |
| **PCM** | Pulse-Code

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 09:19 PM EST.*
