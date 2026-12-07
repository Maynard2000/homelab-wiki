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

2. **Audio preparation** — Raw isolated clips in `/opt/raphael-tts-dataset/isolated` are trimmed and normalized via `ffmpeg`: a high-pass filter at 80 Hz removes low-frequency rumble, silence is stripped from both ends, and the output is resampled to 32 kHz mono PCM. The function returns the duration of each clip in seconds.

3. **S1 training (semantic/token model)** — A YAML config (`s1longer-v2.yaml`) is loaded and patched with the current epoch count, batch size of 2, full 32-bit precision, and paths to the semantic TSV and phoneme text files. The config is written to `s1_raphael.yaml` and the GPT-SoVITS training entry point is invoked via the GPT-SoVITS venv.

4. **S2 training (VITS acoustic model)** — A JSON config is loaded and patched with the current epoch count, batch size of 2, fp16 disabled, GPU 0, and paths to pretrained S2 generator and discriminator weights. The config is written to `s2_raphael.json` and training is launched.

5. **Evaluation** — After training, the script locates the latest `.ckpt` (S1) and `.pth` (S2) weight files. It writes a `tts_infer.yaml` config pointing to these weights plus the BERT and HuBERT base models. It then calls the GPT-SoVITS inference API on `127.0.0.1:9880` with a set of benchmark prompts, generating candidate WAVs. Each candidate is compared against a reference clip using an MFCC-based cosine similarity metric (20 MFCC coefficients, mean + std concatenated and L2-normalized).

6. **Promotion or rollback** — If the quality metrics pass, the new weights are promoted to production. The `raphael-tts` service is restarted via `sudo systemctl start raphael-tts`. If quality is insufficient, the previous weights from `backup_prev` are restored.

7. **History logging** — A JSON record containing the timestamp, epoch counts, promotion status, and metrics is appended to `history.jsonl` for longitudinal tracking.

### Supporting Services

| Service | Role |
|---|---|
| **`gpt-sovits-backend`** | The live TTS inference server that serves synthesized speech using the current production weights |
| **`raphael-tts`** | A companion service (likely the API gateway or frontend) that is restarted after weight promotion to pick up new model files |

### Sudoers Rule

The file `/etc/sudoers.d/raphael-tts-train` grants user `maynard` passwordless execution of exactly six commands: `start`, `stop`, and `restart` for both `gpt-sovits-backend` and `raphael-tts`. This is the minimum privilege needed for the trainer to swap weights and restart services without a full root shell.

---

## 3. How It Is Deployed and Wired Together

### Deployment via Ansible

The playbook `nightly-tts-train.yml` targets `orin-nano` with `become: true` (root). It performs four tasks in sequence:

1. **Cleanup** — Removes the deprecated `nightly_tts_trainer.py` from the train directory.
2. **Script deploy** — Copies `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/`, owned by `maynard`, mode `0755`.
3. **Sudoers** — Writes the sudoers drop-in with `visudo` validation to prevent syntax errors.
4. **Systemd unit** — Writes the service file, sets `LD_LIBRARY_PATH` to include CUDA 12.6 and NVIDIA library paths for aarch64, and configures the service to run as `maynard` from the train directory using the GPT-SoVITS venv Python.

Finally, it reloads the systemd daemon and enables/starts the timer.

### Systemd Unit Details

| Field | Value |
|---|---|
| **Type** | `oneshot` (runs to completion, not a daemon) |
| **User** | `maynard` |
| **WorkingDirectory** | `/opt/raphael-tts-dataset/train_sage` |
| **ExecStart** | `/opt/gpt-sovits/venv/bin/python3 -u autonomous_voice_optimizer.py` |
| **Environment** | `LD_LIBRARY_PATH` pointing to CUDA 12.6, cuDSS, cuSPARSE LT, and NVIDIA aarch64 libs |
| **Trigger** | `raphael-tts-nightly-train.timer` at 03:00 daily |

### Data Flow Summary

```
isolated/ (raw clips)
  → ffmpeg trim/normalize → train_sage/wavs/
    → S1 training (semantic tokens) → logs_s1/ → .ckpt weights
    → S2 training (acoustic model)  → logs_s2/ → .pth weights
      → tts_infer.yaml written → gpt-sovits-backend on :9880
        → benchmark inference → candidate WAVs
          → MFCC similarity vs. reference → promote or rollback
            → systemctl restart raphael-tts → history.jsonl
```

The two-venv design (GPT-SoVITS venv for model training/inference, dataset venv for librosa-based evaluation) keeps dependencies isolated. The sudoers rule is the only bridge between the unprivileged `maynard` user and the system services, scoped to exactly the two units needed.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 09:27 PM EST.*
