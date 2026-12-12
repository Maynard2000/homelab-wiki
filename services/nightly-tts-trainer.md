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

This is the brain of the operation. It performs a full retrain-and-evaluate cycle:

- **WAV preparation** — Trims silence from raw audio clips using `ffmpeg` (highpass filter at 80 Hz, silence removal at −40 dB threshold), resamples to 32 kHz mono PCM, and writes clean training files into `train_sage/wavs`.
- **MFCC profiling** — Extracts Mel-frequency cepstral coefficients (20 coefficients) from reference WAVs using `librosa`. These vectors serve as a compact fingerprint of the voice's timbre for quality comparison.
- **Model evaluation** — Calls the GPT-SoVITS inference API at `127.0.0.1:9880` with three benchmark prompts, generating candidate WAVs. It compares each candidate's MFCC profile against the reference to score voice similarity.
- **Weight promotion** — If the new model scores above the previous best (tracked in `state.json`), the new `.ckpt`/`.pth` files are moved into `custom_weights` and the old ones backed up to `backup_prev`.
- **History logging** — Every run appends a JSON record to `history.jsonl` for longitudinal tracking.

### Verified Clips

The script maintains a hardcoded set of **verified reference clips** (IDs `0008`, `0009`, `0021`, `0026`, `0038`, `0113`, `0134`, `0161`) with known-good transcriptions. These serve as ground-truth anchors for evaluation — the model must reproduce these lines convincingly.

### Benchmark Prompts

Three fixed English-language prompts are synthesized each night to test consistency:

- *"Notice, power distribution across all cluster nodes is stable…"*
- *"Confirmed, analysis of the storage array is complete…"*
- *"Answer, thermal limits on all worker nodes remain well below threshold."*

### Sudoers Rule

The file `/etc/sudoers.d/raphael-tts-train` grants user `maynard` passwordless `systemctl` access to exactly two services:

- `gpt-sovits-backend` (start/stop/restart)
- `raphael-tts` (start/stop/restart)

This lets the optimizer restart the inference server after promoting new weights without opening broader sudo access.

### Torch Compatibility Drop-in

The `fix_jetson_units.yml` playbook creates a systemd drop-in that sets `TORCH_FORCE_NO_WEIGHTS_ONLY_LOAD=1`. This environment variable tells PyTorch to load checkpoints without requiring the full model architecture to be importable at load time — a workaround for GPT-SoVITS's custom checkpoint format on the Jetson's ARM64 CUDA stack.

---

## 3. How It Is Deployed and Wired Together

### Deployment via Ansible

Two playbooks manage this service:

| Playbook | Role |
|---|---|
| `nightly-tts-train.yml` | Full install: deploys optimizer script, sudoers rule, systemd unit, enables timer |
| `fix_jetson_units.yml` | Hotfix: adds the `TORCH_FORCE_NO_WEIGHTS_ONLY_LOAD` drop-in, reloads systemd |

The main playbook (`nightly-tts-train.yml`) targets `orin-nano`, runs as root (`become: true`), and:

1. Removes the deprecated `nightly_tts_trainer.py` (replaced by `autonomous_voice_optimizer.py`)
2. Copies the optimizer script to `/opt/raphael-tts-dataset/train_sage/` owned by `maynard`
3. Writes the sudoers rule with `visudo` validation
4. Installs the systemd oneshot service unit
5. Reloads systemd and enables the 03:00 daily timer

### Systemd Unit Details

The service unit is configured as:

- **Type:** `oneshot` (runs to completion, not a daemon)
- **User:** `maynard`
- **WorkingDirectory:** `/opt/raphael-tts-dataset/train_sage`
- **ExecStart:** `/opt/gpt-sovits/venv/bin/python3 -u autonomous_voice_optimizer.py`
- **LD_LIBRARY_PATH:** Includes CUDA 12.6 libraries for aarch64, NVIDIA cuDSS, cuSPARSELt, and Jetson-specific paths

The timer (`raphael-tts-nightly-train.timer`) fires daily at 03:00, triggering the oneshot service.

### Data Flow

```
Raw WAVs → ffmpeg trim/resample → train_sage/wavs/
                                        ↓
                            GPT-SoVITS training (S1 + S2)
                                        ↓
                            custom_weights/*.ckpt, *.pth
                                        ↓
                    Inference API (127.0.0.1:9880) ← benchmark prompts
                                        ↓
                    MFCC comparison vs. reference clips
                                        ↓
                    Promote or rollback weights
                                        ↓
                    state.json + history.jsonl updated
```

### Key Ports and Services

- **Port 9880** — GPT-SoVITS inference API on localhost. The optimizer calls this to synthesize benchmark audio during evaluation.
- **`gpt-sovits-backend`** — The long-running inference server that the optimizer can restart after weight promotion.
- **`raphael-tts`** — The user-facing TTS service that serves synthesized speech.

---

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 04:13 PM EST.*
