# Nightly TTS Trainer Service

## Overview

The Nightly TTS Trainer is an autonomous voice-model optimization pipeline running on the **orin-nano** host. Every night at 03:00, it retrains the GPT-SoVITS text-to-speech model on the latest dataset, evaluates the resulting voice quality against a set of benchmark prompts, and promotes the new weights into production only if they pass quality checks. The entire system is deployed via Ansible and orchestrated by a systemd timer.

---

## 1. What Is Installed and Configured

| Component | Path / Location | Purpose |
|---|---|---|
| **Trainer script** | `/opt/raphael-tts-dataset/train_sage/autonomous_voice_optimizer.py` | Main Python script that drives the nightly retrain-and-evaluate cycle |
| **GPT-SoVITS repo** | `/opt/gpt-sovits/repo/GPT_SoVITS` | The upstream TTS model codebase (v2) |
| **GPT-SoVITS venv** | `/opt/gpt-sovits/venv` | Python virtualenv with PyTorch, CUDA libs, and model dependencies |
| **Dataset venv** | `/opt/raphael-tts-dataset/venv` | Separate venv for data-prep tooling (librosa, etc.) |
| **Training data** | `/opt/raphael-tts-dataset/train_sage/wavs` | Isolated, trimmed WAV clips used as training corpus |
| **Custom weights** | `/opt/gpt-sovits/custom_weights` | Output directory for trained `.ckpt` (S1) and `.pth` (S2) model files |
| **Backup weights** | `/opt/gpt-sovits/custom_weights/backup_prev` | Previous production weights, kept for rollback |
| **Eval artifacts** | `/opt/raphael-tts-dataset/nightly_eval` | Benchmark WAVs, `state.json`, and `history.jsonl` |
| **Sudoers rule** | `/etc/sudoers.d/raphael-tts-train` | Grants user `maynard` passwordless `systemctl` control over two services only |
| **Systemd service** | `/etc/systemd/system/raphael-tts-nightly-train.service` | `oneshot` unit that runs the trainer script |
| **Systemd timer** | `raphael-tts-nightly-train.timer` | Fires the service daily at 03:00 |

---

## 2. What Each Service and Component Does

### The Training Pipeline (`autonomous_voice_optimizer.py`)

The script executes a multi-stage pipeline in a single run:

1. **State tracking** — Reads `state.json` to determine the current epoch count for both model stages (S1 and S2). Each night increments the epoch by one, enabling incremental fine-tuning rather than training from scratch.

2. **Audio preparation** — Raw isolated clips in `/opt/raphael-tts-dataset/isolated` are trimmed and normalized via `ffmpeg`: a high-pass filter at 80 Hz removes low-frequency rumble, silence is stripped from both ends using a −40 dB threshold, and the output is resampled to 32 kHz mono PCM s16le. The resulting duration is recorded for each clip.

3. **S1 (semantic) training** — The script loads the upstream YAML config (`s1longer-v2.yaml`), overrides key fields — epochs, batch size of 2, precision `32-true`, pretrained checkpoint path, semantic/phoneme TSV paths, and output directory — then writes a custom `s1_raphael.yaml` and invokes the GPT-SoVITS training entry point using the GPT-SoVITS venv's Python interpreter.

4. **S2 (VITS/acoustic) training** — Similarly, the S2 JSON config is loaded, patched with the next epoch count, batch size 2, `fp16_run: false`, GPU 0, pretrained generator and discriminator paths, and the custom weights output directory. The patched config is written as `s2_raphael.json` and training is launched.

5. **Evaluation** — After training, the script locates the latest S1 `.ckpt` and S2 `.pth` files by modification time. It writes a `tts_infer.yaml` pointing at those weights plus the BERT and HuBERT base models, then starts the `gpt-sovits-backend` service. It sends benchmark text prompts to the inference API at `127.0.0.1:9880`, collects candidate WAVs, and compares them against reference clips using MFCC profile similarity (20 coefficients, mean + std concatenated and L2-normalized via librosa).

6. **Promotion or rollback** — If quality metrics pass, the new weights are promoted. The script then restarts the `raphael-tts` service and waits 15 seconds for it to come up. A JSON record with timestamp, epoch counts, promotion status, and metrics is appended to `history.jsonl`.

### Supporting Services

| Service | Role |
|---|---|
| **`gpt-sovits-backend`** | The inference server that loads model weights and serves TTS requests on port 9880. Started/stopped by the trainer during evaluation and promotion. |
| **`raphael-tts`** | The production TTS service that end users interact with. Restarted after weight promotion to pick up new model files. |

---

## 3. How It Is Deployed and Wired Together

### Ansible Playbook (`nightly-tts-train.yml`)

The playbook targets `orin-nano` with `become: true` and performs four tasks in sequence:

| Task | What It Does |
|---|---|
| **Remove deprecated script** | Deletes the old `nightly_tts_trainer.py` from `train_dir` to avoid confusion. |
| **Deploy trainer** | Copies `autonomous_voice_optimizer.py` from the repo's `files/` directory to `/opt/raphael-tts-dataset/train_sage/`, owned by `maynard`, mode `0755`. |
| **Sudoers rule** | Writes `/etc/sudoers.d/raphael-tts-train` (mode `0440`, validated with `visudo -cf`) granting `maynard` passwordless `start`, `stop`, and `restart` on exactly two services: `gpt-sovits-backend` and `raphael-tts`. |
| **Systemd unit + timer** | Installs the `oneshot` service unit and ensures `raphael-tts-nightly-train.timer` is enabled and started. |

### Systemd Unit Details

The service unit runs as user `maynard` from the `train_sage` working directory. It sets `LD_LIBRARY_PATH` to include the NVIDIA CUDA shared libraries bundled in the GPT-SoVITS venv (`cudss`, `cusparselt`) as well as the system CUDA 12.6 paths for aarch64. The `ExecStart` line invokes the GPT-SoVITS venv's Python 3 with the `-u` (unbuffered) flag on the trainer script.

### Data Flow Summary

```
isolated/ (raw clips)
  → ffmpeg trim/normalize → train_sage/wavs/
  → S1 training (semantic) → logs_s1/ → .ckpt weights
  → S2 training (acoustic) → logs_s2/ → .pth weights
  → custom_weights/ (promoted)
  → backup_prev/ (previous)
  → gpt-sovits-backend :9880 (inference)
  → nightly_eval/ (benchmark WAVs, state.json, history.jsonl)
  → raphael-tts (production restart)
```

### Key Ports and Paths

| Item | Value |
|---|---|
| Inference API port | `9880` (localhost) |
| S1 config output | `/opt/raphael-tts-dataset/train_sage/s1_raphael.yaml` |
| S2 config output | `/opt/raphael-tts-dataset/train_sage/s2_raphael.json` |
| Experiment name | `raphael_sage` |
| Timer schedule | Daily at 03:00 |
| Service type | `oneshot` (runs to completion, not persistent) |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 03:55 AM EST.*
