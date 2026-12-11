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

This is the brain of the operation. It runs a full retrain-evaluate-promote cycle:

1. **Data preparation** — Trims and normalizes raw WAV clips using `ffmpeg` (highpass filter at 80 Hz, silence removal, resample to 32 kHz mono PCM). Outputs go to the `wavs/` directory.
2. **MFCC profiling** — Extracts Mel-frequency cepstral coefficients (20 coefficients, mean + std) from reference clips using `librosa`. These vectors serve as voice-quality fingerprints.
3. **Model training** — Invokes GPT-SoVITS training (Stage 1 and Stage 2) inside the GPT-SoVITS venv. New weights land in `custom_weights/`.
4. **Evaluation** — Calls the running GPT-SoVITS inference API at `127.0.0.1:9880` with three benchmark prompts. Generated WAVs are compared against reference MFCC profiles.
5. **Promotion or rollback** — If quality passes, new weights are promoted. Previous weights are backed up to `backup_prev/`. Results are logged to `state.json` and `history.jsonl`.

### Verified Clips

The script maintains a hardcoded set of **verified reference clips** (IDs `0008`, `0009`, `0021`, `0026`, `0038`, `0113`, `0134`, `0161`) with known-good transcriptions. These anchor the evaluation — they represent the "ground truth" voice quality the model must match.

### Benchmark Prompts

Three fixed English-language prompts are synthesized each night to test consistency:

- "Notice, power distribution across all cluster nodes is stable…"
- "Confirmed, analysis of the storage array is complete…"
- "Answer, thermal limits on all worker nodes remain well below threshold."

### The Torch Compatibility Drop-in

The `fix_jetson_units.yml` playbook ensures `TORCH_FORCE_NO_WEIGHTS_ONLY_LOAD=1` is set as a systemd environment variable. This tells PyTorch to load checkpoints without requiring the full model architecture to be importable at load time — critical on the Jetson's ARM64 platform where some CUDA ops may differ.

---

## 3. How It Is Deployed and Wired Together

### Deployment via Ansible

Two playbooks manage this service:

- **`nightly-tts-train.yml`** — The primary deployment playbook. It:
  - Removes the deprecated `nightly_tts_trainer.py`
  - Copies `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/` (owned by `maynard`, mode `0755`)
  - Installs the sudoers rule allowing `maynard` to start/stop/restart `gpt-sovits-backend` and `raphael-tts` without a password
  - Writes the systemd oneshot service unit with full `LD_LIBRARY_PATH` pointing to CUDA 12.6, cuDSS, cuSPARSELt, and NVIDIA ARM64 libs
  - Enables and starts the `raphael-tts-nightly-train.timer`

- **`fix_jetson_units.yml`** — A remediation playbook that creates the systemd drop-in directory and sets the `TORCH_FORCE_NO_WEIGHTS_ONLY_LOAD=1` environment variable, then reloads systemd and clears any failed state.

### Systemd Unit Details

The service unit is configured as:

- **Type:** `oneshot` (runs to completion, not a daemon)
- **User:** `maynard`
- **WorkingDirectory:** `/opt/raphael-tts-dataset/train_sage`
- **ExecStart:** `/opt/gpt-sovits/venv/bin/python3 -u autonomous_voice_optimizer.py`
- **After:** `network.target` (ensures network is up before inference API calls)

The timer fires daily at **03:00**, triggering the oneshot service.

### Data Flow

```
Raw WAVs → ffmpeg trim/resample → wavs/
                                      ↓
                              GPT-SoVITS Training (S1 + S2)
                                      ↓
                              custom_weights/ (new .ckpt + .pth)
                                      ↓
                              Inference API (127.0.0.1:9880)
                                      ↓
                              Benchmark WAVs → MFCC comparison
                                      ↓
                              Pass → promote weights
                              Fail → keep previous weights
                                      ↓
                              state.json + history.jsonl (logged)
```

### Key Ports and Services

- **`127.0.0.1:9880`** — GPT-SoVITS inference API (local only). The optimizer calls this to synthesize benchmark audio during evaluation.
- **`gpt-sovits-backend`** — The systemd service running the inference server.
- **`raphael-tts`** — The systemd service serving the production TTS voice.

Both are restartable by `maynard` via the scoped sudoers rule.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **TTS** | Text-to-Speech | The core capability — converting text to spoken audio using a cloned voice model |
| **MFCC** | Mel-frequency Cepstral Coefficients | Audio fingerprint used to compare voice quality

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 05:27 PM EST.*
