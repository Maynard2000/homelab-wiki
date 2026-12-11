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
| **Torch compat drop-in** | `/etc/systemd/system/raphael-tts-nightly-train.service.d/torch-compat.conf` | Sets `TORCH_FORCE_NO_WEIGHTS_ONLY_LOAD=1` for safe checkpoint loading |

---

## 2. What Each Component Does (Plain English)

### The Optimizer Script (`autonomous_voice_optimizer.py`)

This is the brain of the operation. It runs a full retrain-evaluate-promote cycle:

1. **Audio Preparation** — Raw WAV clips in the `wavs/` directory are trimmed and normalized using `ffmpeg` (highpass filter at 80 Hz, silence removal, resampled to 32 kHz mono PCM). This strips dead air and background noise so the model trains on clean speech.

2. **MFCC Profile Extraction** — Using `librosa`, the script extracts Mel-Frequency Cepstral Coefficients (20 coefficients) from reference clips. These form a compact numerical fingerprint of the voice's timbre, used later to compare candidate output against the target voice.

3. **Model Training** — The script invokes GPT-SoVITS training for two stages:
   - **S1 (Semantic)** — Produces a `.ckpt` checkpoint file.
   - **S2 (Acoustic)** — Produces a `.pth` weight file.

4. **Evaluation** — After training, the script starts the GPT-SoVITS inference backend on `127.0.0.1:9880`, synthesizes three benchmark prompts, and compares the output MFCC profiles against the reference voice. Quality must meet thresholds before promotion.

5. **Promotion or Rollback** — If the candidate passes, new weights are moved into `/opt/gpt-sovits/custom_weights` and the previous weights are backed up to `backup_prev/`. If it fails, the old weights stay in place.

6. **State Tracking** — Results are logged to `state.json` (current status) and `history.jsonl` (append-only run history) in the `nightly_eval/` directory.

### Verified Clips

The script maintains a hardcoded set of **verified clips** (IDs `0008`, `0009`, `0021`, `0026`, `0038`, `0113`, `0134`, `0161`) with known-good transcriptions. These serve as ground-truth reference audio for voice cloning — the model uses one of these as the `ref_audio_path` during synthesis to anchor the target voice identity.

### Benchmark Prompts

Three fixed English-language prompts are synthesized each night to test consistency:

- "Notice, power distribution across all cluster nodes is stable…"
- "Confirmed, analysis of the storage array is complete…"
- "Answer, thermal limits on all worker nodes remain well below threshold."

These are deliberately technical in tone to stress-test the voice on longer, complex sentences.

### Sudoers Rule

The file `/etc/sudoers.d/raphael-tts-train` grants user `maynard` passwordless `systemctl` access to exactly two services:

- `gpt-sovits-backend` (the inference API)
- `raphael-tts` (the production TTS service)

This is scoped tightly — `maynard` cannot restart arbitrary services, only the TTS stack.

### Torch Compatibility Drop-In

The file `torch-compat.conf` sets the environment variable `TORCH_FORCE_NO_WEIGHTS_ONLY_LOAD=1`. This tells PyTorch to load checkpoints using `torch.load` with `weights_only=False`, avoiding a security restriction that would otherwise block loading full model state dicts. Deployed via the `fix_jetson_units.yml` playbook.

---

## 3. How It Is Deployed and Wired Together

### Deployment via Ansible

Two playbooks manage this service:

**`nightly-tts-train.yml`** — The primary deployment playbook:

- Removes the deprecated `nightly_tts_trainer.py` (old script, now replaced).
- Copies `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/` with owner `maynard` and mode `0755`.
- Installs the sudoers rule with `visudo` validation.
- Writes the systemd `oneshot` service unit with the full `LD_LIBRARY_PATH` pointing to CUDA 12.6, cuDSS, cuSPARSE LT, and NVIDIA driver libraries on aarch64.
- Enables and starts `raphael-tts-nightly-train.timer` for daily 03:00 execution.

**`fix_jetson_units.yml`** — A remediation playbook that:

- Creates the systemd drop-in directory.
- Writes `torch-compat.conf` with the `TORCH_FORCE_NO_WEIGHTS_ONLY_LOAD` environment variable.
- Reloads systemd and resets any failed state on the service.

### Systemd Unit Details

The service unit is configured as:

- **Type:** `oneshot` (runs to completion, not a daemon)
- **User:** `maynard`
- **WorkingDirectory:** `/opt/raphael-tts-dataset/train_sage`
- **ExecStart:** `/opt/gpt-sovits/venv/bin/python3 -u autonomous_voice_optimizer.py`
- **After:** `network.target` (ensures network is up before starting)

The timer fires daily at 03:00 and triggers the oneshot service.

### Data Flow

```
wavs/ (raw clips)
  → ffmpeg trim/normalize → clean WAVs
  → GPT-SoVITS S1 training → .ckpt
  → GPT-SoVITS S2 training → .pth
  → Start gpt-sovits-backend (127.0.0.1:9880)
  →

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 09:53 AM EST.*
