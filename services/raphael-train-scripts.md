# Raphael Train Scripts & Fine-Tuning

## Overview

Raphael's voice training pipeline is a multi-platform system for fine-tuning TTS models to produce the **Great Sage** voice persona. It spans two hardware targets — an **NVIDIA Orin Nano** (ARM, unified memory) running **GPT-SoVITS v2**, and a **z170n workstation** (GTX 1080 Ti) running **Piper** — orchestrated via Ansible playbooks from the `homelab-iac` repository, with Python scripts handling dataset preparation, training, and nightly quality evaluation.

---

## 1. What Is Installed & Configured

| Component | Host | Path | Purpose |
|---|---|---|---|
| GPT-SoVITS v2 repo | orin-nano | `/opt/gpt-sovits/repo` | Upstream model code (SoVITS vocoder + GPT semantic model) |
| GPT-SoVITS venv | orin-nano | `/opt/gpt-sovits/venv` | Python 3.10 virtualenv with CUDA 12.6 libs |
| Fine-tune script | orin-nano | `/opt/raphael-tts-dataset/train_sage/run_sage_finetune.py` | Orchestrates 5-step training pipeline |
| Custom weights | orin-nano | `/opt/gpt-sovits/custom_weights/` | Trained `.pth` (SoVITS) and `.ckpt` (GPT) checkpoints |
| Nightly trainer | orin-nano | `nightly_tts_trainer.py` | Periodic re-evaluation and re-training loop |
| Nightly eval state | orin-nano | `/opt/raphael-tts-dataset/nightly_eval/state.json` | Tracks evaluation history and model quality |
| Piper repo | z170n | `/opt/raphael-train/piper` | Piper TTS training framework (cloned from `rhasspy/piper`) |
| Piper venv | z170n | `/opt/raphael-train/.venv` | Python venv with PyTorch, librosa, demucs, speechbrain, faster-whisper, etc. |
| Base checkpoint | z170n | `/opt/raphael-train/base_ckpt/amy_medium.ckpt` | en_US-amy-medium Piper model for transfer learning |
| Training runner | z170n | `/opt/raphael-train/run_training.sh` | Wrapper that pauses llama-server during training |
| Raw dataset | z170n | `/opt/raphael-train/raw_dataset.zip` | Source audio copied from ai-master |

---

## 2. What Each Service/Component Does

### `run_sage_finetune.py` — One-Shot Fine-Tuning Pipeline (Orin Nano)

This script runs a **five-stage sequential pipeline**:

1. **Dataset Preparation** — Takes 8 verified Great Sage voice clips (IDs `0008`–`0161`), applies a highpass filter at 80 Hz via `ffmpeg`, resamples to 32 kHz mono PCM, and writes a `train.list` manifest with speaker name (`raphael_sage`), language (`en`), and ground-truth text.
2. **Phoneme & BERT Feature Extraction** — Runs GPT-SoVITS's built-in preprocessing to extract phoneme sequences and BERT/HuBERT features from the prepared WAVs, using pretrained models `chinese-roberta-wwm-ext-large` and `chinese-hubert-base`.
3. **SoVITS Vocoder Fine-Tuning** — Trains the SoVITS stage-2 vocoder for **8 epochs in FP32**. It generates a JSON config (`s2_raphael.json`) from the base `s2.json`, sets the pretrained weights (`s2G2333k.pth`, `s2D2333k.pth`), and invokes `s2_train.py`. If a checkpoint matching `raphael_sage_e8*.pth` already exists, this step is skipped.
4. **GPT Semantic Model Fine-Tuning** — Trains the GPT stage-1 model for **10 epochs, batch size 2, FP32 precision**, saving weights every 5 epochs. It patches the `s1longer-v2.yaml` config, switches the process group backend from `nccl` to `gloo` (required for ARM), and runs `s1_train.py`.
5. **Weight Validation & Inference Config** — Scans `/opt/gpt-sovits/custom_weights/` for the latest `.pth` and `.ckpt` files, raises `RuntimeError` if either is missing, and writes an inference config JSON pointing to the custom weights and pretrained BERT/HuBERT paths.

### `nightly_tts_trainer.py` — Continuous Quality Loop (Orin Nano)

This script runs periodic evaluation and optional re-training:

- **WAV Preparation** — Applies highpass filtering, silence removal (start/end, −40 dB threshold), and resampling to 32 kHz mono via `ffmpeg`.
- **MFCC Profile Extraction** — Uses `librosa` to compute 20 MFCCs, concatenates mean and std vectors, and L2-normalizes them for speaker similarity comparison.
- **Model Evaluation** — Sends benchmark prompts to the GPT-SoVITS inference backend at `127.0.0.1:9880` via HTTP, generates candidate WAVs, and compares them against reference clips using MFCC embeddings.
- **State Tracking** — Maintains `state.json` and `history.jsonl` in `/opt/raphael-tts-dataset/nightly_eval/` to track quality over time. Backs up previous weights to `backup_prev/` before re-training.

### Piper Training Pipeline (z170n)

Deployed via `deploy_raphael_train_z170n.yml`:

- **System Dependencies** — Installs `ffmpeg`, `espeak-ng`, `libsndfile1`, `python3-venv`, `build-essential`, and others via `apt`.
- **Python Stack** — Creates a venv at `/opt/raphael-train/.venv` with `pytorch-lightning`, `librosa`, `demucs`, `speechbrain`, `faster-whisper`, `onnxruntime`, and more.
- **Piper Install** — Clones `rhasspy/piper` from GitHub, installs `piper-train` in editable mode (`--no-deps`), and builds the `monotonic_align` Cython extension (`core.so`).
- **Base Checkpoint** — Downloads `en_US-amy-medium` (epoch 1999, step 164000) from HuggingFace for transfer learning.
- **Training Runner** — `run_training.sh` wraps the training process, pausing `llama-server` during training to free GPU memory, then restoring it afterward.

---

## 3. How It Is Deployed & Wired Together

### Ansible Playbook: `finetune-gpt-sovits.yml` (Orin Nano)

| Step | Action | Details |
|---|---|---|
| 1 | Stop inference services | `systemctl stop raphael-tts gpt-sovits-backend` — frees Orin Nano's unified memory |
| 2 | Ensure training directory | Creates `/opt/raphael-tts-dataset/train_sage` owned by `maynard` |
| 3 | Copy script | Deploys `run_sage_finetune.py` from `homelab-iac/files/` to the training directory |
| 4 | Run training | Executes the script with `LD_LIBRARY_PATH` set for CUDA 12.6 aarch64 libs; runs **async** with 1800s timeout, polling every 15s |
| 5 | Restart services | `systemctl restart gpt-sovits-backend raphael-tts` to load fine-tuned weights |
| 6 | Health check | Waits for port **9880** on `127.0.0.1` (up to 120s) to confirm the backend is serving |

### Ansible Playbook: `deploy_raphael_train_z170n.yml` (z170n)

| Step | Action | Details |
|---|---|---|
| 1 | Install system deps | `apt` installs ffmpeg, espeak-ng, libsndfile, build tools |
| 2 | Create directory structure | `/opt/raphael-train/{work,base_ckpt}` owned by `maynard` |
| 3 | Copy raw dataset | Transfers `raw_dataset.zip` from control node (`/tmp/`) to z170n |
| 4 | Clone Piper repo | `git clone` from `rhasspy/piper` master branch |
| 5 | Create venv + install ML stack | `pip install` PyTorch, librosa, demucs, speechbrain, etc. |
| 6 | Install piper-train + build Cython | Editable install, builds `monotonic_align/core.so` |
| 7 | Download base checkpoint | `curl` from HuggingFace (URL base64-encoded in playbook vars) |
| 8 | Deploy training runner | Writes `run_training.sh` that pauses `llama-server` during training |

### Data Flow Summary

```
Source clips (isolated/) ──ffmpeg──▶ 32kHz mono WAVs (train_sage/wavs/)
        │
        ▼
  train.list manifest ──▶ GPT-SoVITS preprocessing (phonemes + BERT/HuBERT)
        │
        ▼
  SoVITS vocoder (8 epochs FP32) ──▶ raphael_sage_e8*.pth
  GPT semantic model (10 epochs FP32) ──▶ raphael_sage-e*.ckpt
        │
        ▼
  custom_weights/ ──▶ gpt-sovits-backend (port 9880) ──▶ raphael-tts inference
        │
        ▼
  nightly_tts_trainer.py ──▶ HTTP eval on port 9880 ──▶ state.json / history.jsonl
```

The Orin Nano's unified memory architecture means inference services **must** be stopped before training begins — the playbook handles this automatically. On z170n, the dedicated GTX 1080 Ti runs Piper training independently, with `run_training.sh` managing GPU contention with `llama-server`.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 04:00 AM EST.*
