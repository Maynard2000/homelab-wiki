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

2. **Audio preparation** — Raw isolated clips in `/opt/raphael-tts-dataset/isolated` are trimmed and normalized via `ffmpeg`: a high-pass filter at 80 Hz removes low-frequency rumble, silence is stripped from both ends, and the output is resampled to 32 kHz mono PCM. The resulting duration (in seconds) is returned for logging.

3. **S1 training (text-to-semantic)** — The script loads the upstream YAML config `s1longer-v2.yaml`, overrides key fields (epochs, batch size 2, precision `32-true`, pretrained checkpoint path, semantic/phoneme TSV paths), writes a custom `s1_raphael.yaml`, and invokes the GPT-SoVITS training entry point using the GPT-SoVITS venv. Output logs land in `logs_s1/` and weights are saved to the custom weights directory.

4. **S2 training (semantic-to-speech)** — Similarly, the S2 JSON config is loaded, patched with the current epoch count, batch size 2, fp16 disabled, GPU 0, pretrained generator/discriminator paths, and output directories. A custom `s2_raphael.json` is written and the S2 trainer is invoked. Weights (`.pth`) are saved to the custom weights directory.

5. **Model evaluation** — After training, the script locates the latest S1 `.ckpt` and S2 `.pth` files by modification time. It writes a temporary `tts_infer.yaml` pointing to these weights and the required BERT/HuBERT pretrained models, then starts the `gpt-sovits-backend` service. It sends HTTP requests to `127.0.0.1:9880` with three benchmark prompts, using a verified reference clip as the voice reference. Each generated WAV is compared against the reference using MFCC profile similarity (20 coefficients, mean + std concatenated and L2-normalized).

6. **Promotion or rollback** — If the evaluation metrics pass, the new weights are promoted to production and the `raphael-tts` service is restarted. If they fail, the previous weights from `backup_prev` are restored. Either way, a JSON record (timestamp, epoch counts, promotion status, metrics) is appended to `history.jsonl`.

### Supporting Services

| Service | Role |
|---|---|
| **`gpt-sovits-backend`** | The inference server that loads GPT-SoVITS weights and exposes a TTS API on port 9880. Started/stopped by the trainer during evaluation and promotion. |
| **`raphael-tts`** | The production-facing TTS service that serves synthesized speech using the current promoted weights. Restarted after weight promotion to pick up new models. |

### Sudoers Rule

The file `/etc/sudoers.d/raphael-tts-train` grants user `maynard` passwordless execution of exactly six `systemctl` commands — start, stop, and restart for both `gpt-sovits-backend` and `raphael-tts`. This is the minimum privilege needed for the trainer to manage service lifecycle without granting full root access.

---

## 3. How It Is Deployed and Wired Together

### Ansible Playbook (`nightly-tts-train.yml`)

The playbook targets `orin-nano` with `become: true` and performs four tasks in order:

1. **Cleanup** — Removes the deprecated `nightly_tts_trainer.py` from the train directory.
2. **Deploy script** — Copies `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/`, owned by `maynard`, mode `0755`.
3. **Sudoers** — Writes the sudoers drop-in with `visudo` validation to prevent syntax errors.
4. **Systemd unit + timer** — Writes the service file, reloads the systemd daemon, and enables/starts the timer.

### Systemd Unit Details

The service unit is a `oneshot` type running as user `maynard` from the train directory. It sets `LD_LIBRARY_PATH` to include CUDA 12.6 libraries, NVIDIA cuDSS/cuSPARSELT paths, and the aarch64 NVIDIA driver path — all required for PyTorch GPU operations on the Orin Nano's ARM architecture. The `ExecStart` line invokes the GPT-SoVITS venv's Python 3 with the `-u` flag (unbuffered output, so logs stream to journald in real time).

### Data Flow Summary

```
isolated/ (raw clips)
  → ffmpeg trim/normalize → wavs/ (training corpus)
  → S1 training → logs_s1/ + .ckpt weights
  → S2 training → logs_s2/ + .pth weights
  → inference test via HTTP :9880 → candidate WAVs
  → MFCC comparison → pass/fail decision
  → promote or rollback weights in custom_weights/
  → restart raphael-tts (production)
  → append record to history.jsonl
```

### Port and Network Map

| Port | Service | Direction |
|---|---|---|
| **9880** | `gpt-sovits-backend` (inference API) | Localhost only — trainer sends HTTP POST requests for evaluation |

No external ports are exposed. All communication is loopback (`127.0.0.1`).

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 00:02 UTC.*
