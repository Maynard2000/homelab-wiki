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

This is the brain of the pipeline. It performs four phases each night:

1. **Data preparation** — Trims and normalizes raw WAV clips using `ffmpeg` (highpass filter at 80 Hz, silence removal, resample to 32 kHz mono PCM). Extracts MFCC profiles via `librosa` for quality comparison.
2. **Model training** — Invokes GPT-SoVITS training stages (S1 and S2) using the GPT-SoVITS venv's Python interpreter, writing new checkpoint files into `/opt/gpt-sovits/custom_weights`.
3. **Evaluation** — Calls the running GPT-SoVITS inference API at `127.0.0.1:9880` with a fixed set of benchmark prompts, generates candidate WAVs, and compares them against reference clips using MFCC cosine similarity.
4. **Promotion or rollback** — If the new model scores above the previous best (tracked in `state.json`), it promotes the new weights and backs up the old ones. Otherwise it keeps the current production weights. Results are appended to `history.jsonl` for trend tracking.

### Verified Clips

The script maintains a hardcoded dictionary of eight verified reference clips (IDs `0008`–`0161`) with known-good transcriptions. These serve as ground-truth anchors for evaluation—ensuring the model hasn't drifted into gibberish.

### Benchmark Prompts

Three fixed English-language prompts are synthesized each night to test delivery quality:

- "Notice, power distribution across all cluster nodes is stable…"
- "Confirmed, analysis of the storage array is complete…"
- "Answer, thermal limits on all worker nodes remain well below threshold."

### Sudoers Rule

Restricts `maynard` to passwordless `systemctl` commands **only** for two services: `gpt-sovits-backend` and `raphael-tts`. This lets the optimizer restart the inference backend after promoting new weights without granting broad root access.

### Systemd Service & Timer

- **Service** (`raphael-tts-nightly-train.service`): A `oneshot` unit running as user `maynard` from the training directory. It sets `LD_LIBRARY_PATH` to include CUDA 12.6 and NVIDIA cuDSS/cusparselt libraries for the Orin Nano's ARM GPU.
- **Timer** (`raphael-tts-nightly-train.timer`): Triggers the service daily at 03:00.

---

## 3. Deployment and Wiring

### Ansible Playbook: `nightly-tts-train.yml`

Targeted at host **orin-nano**, this playbook:

1. **Removes** the deprecated `nightly_tts_trainer.py` (old single-script approach).
2. **Deploys** `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/` with mode `0755`, owned by `maynard`.
3. **Writes** the sudoers drop-in with `visudo` validation.
4. **Installs** the systemd service unit with the full CUDA `LD_LIBRARY_PATH`.
5. **Reloads** systemd and enables/starts the timer.

### Data Flow

```
[Raw WAVs in isolated/]
        │
        ▼  ffmpeg trim + resample
[train_sage/wavs/*.wav]
        │
        ▼  GPT-SoVITS training (S1 → S2)
[custom_weights/*.ckpt, *.pth]
        │
        ▼  restart gpt-sovits-backend
[Inference API @ 127.0.0.1:9880]
        │
        ▼  benchmark synthesis + MFCC eval
[nightly_eval/cand_*.wav, state.json, history.jsonl]
        │
        ▼  promote or rollback
[custom_weights/ ← backup_prev/]
```

### Legacy Cleanup

The `migrate-raphael-voice.yml` playbook explicitly stops and disables the old `raphael-tts` service on **worker-01**, confirming that TTS training is now exclusively on orin-nano. The `setup-agx-orin.yml` playbook ensures Docker and `jetson-clocks` are running on orin-nano, providing the GPU performance ceiling needed for training.

### Key Ports

| Service | Port | Role |
|---|---|---|
| GPT-SoVITS backend | `9880` | Inference API for evaluation |

The optimizer communicates with the backend over localhost HTTP, sending JSON payloads with reference audio paths and generation parameters (`top_k=5`, `top_p=0.85`, `temperature=0.6`).

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 09:22 PM EST.*
