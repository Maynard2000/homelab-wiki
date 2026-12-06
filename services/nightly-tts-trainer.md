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

3. **S1 training (semantic/token model)** — The script loads the base config `s1longer-v2.yaml`, patches it with the current epoch count, batch size of 2, full 32-bit precision, and paths to the semantic TSV and phoneme text files. It writes a custom config (`s1_raphael.yaml`) and invokes the GPT-SoVITS training entry point using the GPT-SoVITS venv. Output checkpoints land in `/opt/gpt-sovits/custom_weights` as `.ckpt` files.

4. **S2 training (VITS acoustic model)** — Similarly, a JSON config is loaded, patched with the new epoch count, fp16 disabled, GPU pinned to device 0, and pretrained generator/discriminator paths set. The script writes `s2_raphael.json` and launches the S2 trainer. Output weights are `.pth` files in the same custom-weights directory.

5. **Evaluation** — After training, the script identifies the latest S1 and S2 weight files by modification time, writes a `tts_infer.yaml` pointing to them, and starts the `gpt-sovits-backend` service. It then sends HTTP requests to `127.0.0.1:9880` with three benchmark prompts, generating candidate WAVs. Each candidate is compared against a reference clip using MFCC (Mel-frequency cepstral coefficients) profile similarity — 20 MFCCs, mean and standard deviation concatenated, L2-normalized, then cosine-similarity scored.

6. **Promotion or rollback** — If the evaluation passes quality thresholds, the new weights are promoted. The script restarts the `raphael-tts` service to pick up the new model. Previous weights are backed up to `backup_prev/`. A JSON record (timestamp, epoch counts, promotion status, and metrics) is appended to `history.jsonl`.

### Supporting Services

| Service | Role |
|---|---|
| **`gpt-sovits-backend`** | The inference server that loads the current weights and serves TTS requests on port 9880. The trainer stops/starts it around evaluation and promotion. |
| **`raphael-tts`** | The production TTS delivery service. Restarted only after successful weight promotion. |

### Sudoers Rule

The file `/etc/sudoers.d/raphael-tts-train` grants user `maynard` passwordless `sudo` access to exactly six `systemctl` commands — start, stop, and restart for both `gpt-sovits-backend` and `raphael-tts`. This is the minimum privilege needed for the trainer to cycle services without full root access.

---

## 3. How It Is Deployed and Wired Together

### Ansible Playbook (`nightly-tts-train.yml`)

The playbook targets `orin-nano` with `become: true` and performs four tasks in sequence:

1. **Cleanup** — Removes the deprecated `nightly_tts_trainer.py` from the train directory.
2. **Deploy script** — Copies `autonomous_voice_optimizer.py` from the repo's `files/` directory to `/opt/raphael-tts-dataset/train_sage/`, owned by `maynard`, mode `0755`.
3. **Sudoers** — Writes the sudoers drop-in with `visudo` validation to prevent syntax errors.
4. **Systemd unit** — Creates the `oneshot` service unit with `User=maynard`, sets `LD_LIBRARY_PATH` to include CUDA 12.6 and NVIDIA library paths (cudss, cusparselt, CUPTI), and points `ExecStart` at the GPT-SoVITS venv Python interpreter running the trainer script with unbuffered output (`-u`).
5. **Timer activation** — Reloads the systemd daemon and ensures `raphael-tts-nightly-train.timer` is enabled and started.

### Data Flow Diagram

```
[03:00 Timer fires]
       │
       ▼
raphael-tts-nightly-train.service (oneshot, user=maynard)
       │
       ▼
autonomous_voice_optimizer.py
       │
       ├─► ffmpeg trim/normalize ──► /opt/raphael-tts-dataset/train_sage/wavs/
       │
       ├─► S1 train (GSV venv) ──► custom_weights/raphael_sage-e*.ckpt
       │
       ├─► S2 train (GSV venv) ──► custom_weights/raphael_sage_e*.pth
       │
       ├─► write tts_infer.yaml ──► GPT_SoVITS/configs/
       │
       ├─► sudo systemctl start gpt-sovits-backend
       │
       ├─► HTTP POST 127.0.0.1:9880 (benchmark prompts)
       │         │
       │         ▼
       │   candidate WAVs ──► MFCC comparison vs. reference
       │
       ├─► [pass] promote weights, sudo systemctl start raphael-tts
       │   [fail] keep previous weights
       │
       └─► append record to history.jsonl
```

### Key Ports and Paths

| Item | Value |
|---|---|
| Inference API port | `9880` (localhost) |
| S1 config source | `GPT_SoVITS/configs/s1longer-v2.yaml` |
| S2 config source | JSON base config (loaded at runtime) |
| Inference config written to | `GPT_SoVITS/configs/tts_infer.yaml` |
| State file | `/opt/raphael-tts-dataset/nightly_eval/state.json` |
| History log | `/opt/raphael-tts-dataset/nightly_eval/history.jsonl` |
| CUDA version | 12.6 (aarch64) |
| Experiment name | `raphael_sage` |

### Benchmark Prompts

The evaluation uses three fixed English-language prompts designed to stress-test different phonetic patterns:

1. *"Notice, power distribution across all cluster nodes is stable. No anomalies detected."*
2. *"Confirmed, analysis of the storage array is complete. Data integrity verified at one hundred percent."*
3. *"Answer, thermal limits on all worker nodes remain well below threshold."*

These are synthesized each night and scored against a verified reference clip (from the `VERIFIED_CLIPS` dictionary) using MFCC cosine similarity, ensuring the model hasn't degraded in intelligibility or timbre consistency.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 22:05 UTC.*
