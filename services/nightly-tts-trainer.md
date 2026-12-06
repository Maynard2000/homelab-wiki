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

2. **Audio preparation** — Raw isolated clips in `/opt/raphael-tts-dataset/isolated` are trimmed and normalized via `ffmpeg`: a high-pass filter at 80 Hz removes low-frequency rumble, silence is stripped from both ends using a −40 dB threshold, and audio is resampled to 32 kHz mono PCM. The resulting clips land in `train_sage/wavs`.

3. **S1 training (semantic/token model)** — The script loads the upstream YAML config `s1longer-v2.yaml`, overrides key parameters (batch size 2, 32-bit precision, epoch count, pretrained checkpoint path, semantic and phoneme TSV/txt paths), writes a custom `s1_raphael.yaml`, and invokes the GPT-SoVITS training entry point using the GPT-SoVITS venv. Output logs go to `train_sage/logs/raphael_sage/logs_s1`.

4. **S2 training (VITS acoustic model)** — Similarly, the S2 JSON config is loaded and overridden (version v2, batch size 2, fp16 disabled, GPU 0, pretrained S2G and S2D checkpoints). A custom `s2_raphael.json` is written and the S2 trainer runs. Weights are saved to `/opt/gpt-sovits/custom_weights`.

5. **Evaluation** — After training, the script identifies the latest `.ckpt` and `.pth` files by modification time, writes a `tts_infer.yaml` pointing to them, and runs inference against three benchmark prompts. Each candidate WAV is compared to a verified reference clip using an **MFCC profile similarity** metric: 20 MFCC coefficients are extracted via `librosa`, mean and standard deviation are concatenated into a 40-dimensional vector, L2-normalized, and cosine similarity is computed against the reference embedding.

6. **Promotion or rollback** — If the candidate passes quality checks, the new weights are promoted to production. The previous weights are backed up to `backup_prev`. The script then restarts the `gpt-sovits-backend` service (port 9880) and the `raphael-tts` service to load the new model. A JSON record with timestamp, epoch counts, promotion status, and metrics is appended to `history.jsonl`.

### Supporting Services

| Service | Role |
|---|---|
| **`gpt-sovits-backend`** | The live TTS inference server (listens on `127.0.0.1:9880`), serving the current production weights |
| **`raphael-tts`** | A companion service (likely a frontend or wrapper) that depends on the backend being available |
| **`raphael-tts-nightly-train.timer`** | Systemd timer that triggers the `oneshot` service at 03:00 daily |

---

## 3. How It Is Deployed and Wired Together

### Ansible Playbook (`nightly-tts-train.yml`)

The playbook targets `orin-nano` with `become: true` and performs these steps in order:

1. **Cleanup** — Removes the deprecated `nightly_tts_trainer.py` from the train directory.
2. **Deploy script** — Copies `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/`, owned by `maynard`, mode `0755`.
3. **Sudoers** — Writes `/etc/sudoers.d/raphael-tts-train` (mode `0440`, validated with `visudo -cf`) granting `maynard` passwordless `start`, `stop`, and `restart` on exactly two services: `gpt-sovits-backend` and `raphael-tts`.
4. **Systemd unit** — Installs the `oneshot` service file with `User=maynard`, working directory set to the train directory, and a comprehensive `LD_LIBRARY_PATH` covering NVIDIA CUDA 12.6 libraries for aarch64 (cudss, cusparselt, CUPTI, and the system NVIDIA driver path).
5. **Timer activation** — Reloads the systemd daemon and ensures `raphael-tts-nightly-train.timer` is enabled and started.

### Data Flow Diagram

```
isolated/ (raw clips)
    │  ffmpeg trim + resample
    ▼
train_sage/wavs/ (clean 32kHz mono)
    │  S1 trainer (semantic tokens)
    ▼
custom_weights/raphael_sage-e*.ckpt
    │  S2 trainer (VITS acoustic)
    ▼
custom_weights/raphael_sage_e*.pth
    │  inference via tts_infer.yaml → 127.0.0.1:9880
    ▼
nightly_eval/cand_*.wav  ──►  MFCC similarity vs. reference
    │
    ├─ PASS → promote weights, backup old, restart services
    └─ FAIL → keep previous weights, log failure
    │
    ▼
nightly_eval/history.jsonl (append-only audit log)
```

### Key Ports and Networking

| Port | Service | Binding |
|---|---|---|
| **9880** | `gpt-sovits-backend` (TTS inference API) | `127.0.0.1` (localhost only) |

The evaluation step communicates with the backend over HTTP on localhost, sending JSON payloads with text, reference audio path, and generation parameters (`top_k: 5`, `top_p: 0.85`, `temperature: 0.6`).

### Verified Reference Clips

The script maintains a hardcoded dictionary `VERIFIED_CLIPS` mapping clip IDs (e.g., `"0008"`, `"0009"`) to their exact expected transcriptions. These serve as ground-truth references for the MFCC similarity evaluation, ensuring the model's output remains spectrally consistent with known-good samples.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 18:11 UTC.*
