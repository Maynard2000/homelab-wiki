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

2. **Audio preparation** — Raw isolated clips in `/opt/raphael-tts-dataset/isolated` are trimmed and normalized via `ffmpeg`: a high-pass filter at 80 Hz removes low-frequency rumble, silence is stripped from both ends, and output is resampled to 32 kHz mono PCM. The function returns the duration of each clip.

3. **S1 training (text-to-semantic)** — The script loads `configs/s1longer-v2.yaml`, patches it with the next epoch count, batch size of 2, full 32-bit precision, and paths to the semantic TSV and phoneme text files. It writes a custom config (`s1_raphael.yaml`) and invokes the GPT-SoVITS training entry point using the GPT-SoVITS venv. Checkpoints are saved to the custom weights directory.

4. **S2 training (semantic-to-audio)** — Similarly, the S2 config (`s2_raphael.json`) is generated from a base JSON config with model version v2, batch size 2, fp16 disabled, GPU 0, and paths to pretrained S2G/S2D weights. Training outputs go to `logs_s2` and final weights to the custom weights directory.

5. **Evaluation** — After training, the script writes an inference config (`tts_infer.yaml`) pointing at the latest S1 `.ckpt` and S2 `.pth` files. It starts the `gpt-sovits-backend` service, waits 15 seconds, then sends benchmark prompts to the local TTS API at `127.0.0.1:9880`. Each generated WAV is compared against a reference clip using MFCC profile similarity (20 coefficients, mean + std concatenated and L2-normalized).

6. **Promotion or rollback** — If quality metrics pass, the new weights are promoted to production and the `raphael-tts` service is restarted. If they fail, the script falls back to the previous weights from `backup_prev`.

7. **History logging** — Every run appends a JSON record to `history.jsonl` with timestamp, epoch counts, promotion status, and metrics.

### Supporting Services

| Service | Role |
|---|---|
| **`gpt-sovits-backend`** | The live TTS inference server (port 9880). Started/stopped by the trainer during evaluation and after promotion. |
| **`raphael-tts`** | The production-facing TTS service that consumers hit. Restarted only on successful weight promotion. |

---

## 3. How It Is Deployed and Wired Together

### Ansible Playbook (`nightly-tts-train.yml`)

The playbook targets `orin-nano` with `become: true` and performs these steps in order:

1. **Cleanup** — Removes the deprecated `nightly_tts_trainer.py` from the train directory.
2. **Deploy script** — Copies `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/`, owned by `maynard`, mode `0755`.
3. **Sudoers** — Writes `/etc/sudoers.d/raphael-tts-train` (mode `0440`, validated with `visudo -cf`) granting `maynard` passwordless control over `start`, `stop`, and `restart` for exactly two units: `gpt-sovits-backend` and `raphael-tts`.
4. **Systemd unit** — Installs a `oneshot` service running as `maynard` with `LD_LIBRARY_PATH` set to include NVIDIA CUDA libraries (cuDSS, cuSPARSE, CUDA 12.6, and aarch64 NVIDIA paths). The `ExecStart` line invokes the GPT-SoVITS venv Python with the `-u` (unbuffered) flag.
5. **Timer activation** — Reloads the systemd daemon and ensures `raphael-tts-nightly-train.timer` is enabled and started.

### Data Flow Diagram

```
[isolated WAVs] ──ffmpeg──▶ [train_sage/wavs]
                                  │
                    ┌─────────────┴─────────────┐
                    ▼                           ▼
             S1 Training                  S2 Training
          (semantic model)           (audio generation)
                    │                           │
                    ▼                           ▼
         [custom_weights/*.ckpt]    [custom_weights/*.pth]
                    │                           │
                    └─────────────┬─────────────┘
                                  ▼
                    [gpt-sovits-backend :9880]
                                  │
                          Benchmark Inference
                                  │
                                  ▼
                    [nightly_eval/cand_*.wav]
                                  │
                          MFCC Comparison
                                  │
                    ┌─────────────┴─────────────┐
                    ▼                           ▼
              Promote (pass)             Rollback (fail)
          restart raphael-tts       restore backup_prev
                    │
                    ▼
          [history.jsonl append]
```

### Key Ports and Units

| Item | Value |
|---|---|
| TTS inference port | `9880` (localhost) |
| Systemd service | `raphael-tts-nightly-train.service` (oneshot) |
| Systemd timer | `raphael-tts-nightly-train.timer` (daily 03:00) |
| Production service | `raphael-tts` |
| Backend service | `gpt-sovits-backend` |
| Experiment name | `raphael_sage` |
| Model version | v2 |

The system is self-contained on `orin-nano` with no external dependencies beyond the local CUDA stack and the two managed services.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 20:07 UTC.*
