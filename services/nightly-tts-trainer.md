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
| **Systemd timer** | `raphael-tts-nightly-train.timer` | Fires daily at 03:00 to trigger the oneshot service |

---

## 2. What Each Component Does

### Optimizer Script (`autonomous_voice_optimizer.py`)

This is the brain of the pipeline. It performs these steps in sequence:

1. **WAV preparation** — Trims silence from raw clips using `ffmpeg` (highpass filter at 80 Hz, silence removal at −40 dB threshold), resamples to 32 kHz mono PCM.
2. **MFCC profiling** — Extracts 20-bin MFCC features via `librosa` from verified reference clips, producing a normalized embedding vector for each.
3. **Model training** — Invokes GPT-SoVITS training (S1/S2 stages) using the GPT-SoVITS venv's Python interpreter.
4. **Evaluation** — Calls the local GPT-SoVITS inference API at `127.0.0.1:9880` with three benchmark prompts, generating candidate WAVs. Compares MFCC profiles of candidates against reference clips to score quality.
5. **Promotion or rollback** — If quality passes, new weights are moved into `custom_weights/`; previous weights are backed up to `backup_prev/`. Results are logged to `state.json` and `history.jsonl`.

### Verified Clips

The script maintains a hardcoded set of eight verified reference clips (`0008`, `0009`, `0021`, `0026`, `0038`, `0113`, `0134`, `0161`) with known-good transcriptions. These serve as ground-truth anchors for evaluation.

### Benchmark Prompts

Three fixed English-language prompts are synthesized each night to test voice consistency:

- "Notice, power distribution across all cluster nodes is stable…"
- "Confirmed, analysis of the storage array is complete…"
- "Answer, thermal limits on all worker nodes remain well below threshold."

### Sudoers Rule

Grants user `maynard` passwordless `systemctl` control over exactly two services: `gpt-sovits-backend` and `raphael-tts`. No other commands are permitted.

---

## 3. Deployment and Wiring

### Host

| Node | Role |
|---|---|
| `orin-nano` | Runs the full TTS training and inference pipeline |

### Ansible Playbook (`nightly-tts-train.yml`)

The playbook targets `orin-nano` and performs:

- **Removes** the deprecated `nightly_tts_trainer.py` (old script, now replaced).
- **Deploys** `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/` with mode `0755`, owned by `maynard`.
- **Writes** the sudoers rule to `/etc/sudoers.d/raphael-tts-train` (mode `0440`, validated with `visudo`).
- **Installs** the systemd oneshot service unit with full `LD_LIBRARY_PATH` pointing to CUDA 12.6 and NVIDIA cuDSS/cusparselt libraries.
- **Enables and starts** `raphael-tts-nightly-train.timer` (daily at 03:00).

### Systemd Service Details

- **Type:** `oneshot` (runs to completion, not a daemon)
- **User:** `maynard`
- **Working directory:** `/opt/raphael-tts-dataset/train_sage`
- **ExecStart:** `/opt/gpt-sovits/venv/bin/python3 -u autonomous_voice_optimizer.py`
- **Environment:** `LD_LIBRARY_PATH` includes paths for CUDA 12.6, cuDSS, cusparselt, and NVIDIA aarch64 libs

### Data Flow

```
Raw WAVs → ffmpeg trim → train_sage/wavs/
                              ↓
              GPT-SoVITS training (S1 + S2)
                              ↓
              custom_weights/ (new .ckpt + .pth)
                              ↓
              Inference API (127.0.0.1:9880)
                              ↓
              Benchmark eval → MFCC comparison
                              ↓
         Pass → promote weights, backup old
         Fail → keep previous weights
```

### Legacy Cleanup

The `migrate-raphael-voice.yml` playbook retires the old `raphael-tts` service on `worker-01` (stopped and disabled), confirming that TTS training is now exclusively on `orin-nano`.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 03:53 AM EST.*
