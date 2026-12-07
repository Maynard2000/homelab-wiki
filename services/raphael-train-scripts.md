# Raphael Train Scripts & Fine-Tuning

## Overview

Raphael's voice training pipeline is a multi-platform, multi-model system for fine-tuning TTS (text-to-speech) models to produce a custom voice persona called **Great Sage** (Raphael). The pipeline spans two hardware targets — an **NVIDIA Orin Nano** (ARM, unified memory) and a **z170n workstation** (GTX 1080 Ti) — and orchestrates two distinct model families: **GPT-SoVITS v2** on the Orin Nano and **Piper** on the z170n. Everything is deployed via Ansible playbooks from the `homelab-iac` repository, with Python scripts handling dataset preparation, training orchestration, and nightly quality evaluation.

---

## 1. What Is Installed & Configured

| Component | Host | Path | Purpose |
|---|---|---|---|
| GPT-SoVITS v2 repo | orin-nano | `/opt/gpt-sovits/repo` | Upstream model code (SoVITS vocoder + GPT semantic model) |
| GPT-SoVITS venv | orin-nano | `/opt/gpt-sovits/venv` | Python 3.10 virtualenv with CUDA 12.6 libs |
| Fine-tune script | orin-nano | `/opt/raphael-tts-dataset/train_sage/run_sage_finetune.py` | Orchestrates 5-step training pipeline |
| Custom weights | orin-nano | `/opt/gpt-sovits/custom_weights/` | Trained `.pth` (SoVITS) and `.ckpt` (GPT) checkpoints |
| Nightly trainer | orin-nano | `nightly_tts_trainer.py` | Periodic re-evaluation and re-training loop |
| Piper repo | z170n | `/opt/raphael-train/piper` | Piper TTS training framework |
| Piper venv | z170n | `/opt/raphael-train/.venv` | Python venv with PyTorch, librosa, demucs, etc. |
| Base checkpoint | z170n | `/opt/raphael-train/base_ckpt/amy_medium.ckpt` | en_US-amy-medium Piper model for transfer learning |
| Training runner | z170n | `/opt/raphael-train/run_training.sh` | Wrapper that pauses llama-server during training |

---

## 2. What Each Service/Component Does

### `run_sage_finetune.py` — One-Shot Fine-Tuning Pipeline

This script runs a **five-stage sequential pipeline** on the Orin Nano:

1. **Dataset Preparation** — Takes 8 verified Great Sage voice clips (IDs `0008`–`0161`), applies a highpass filter at 80 Hz via `ffmpeg`, resamples to 32 kHz mono PCM, and writes a `train.list` manifest with speaker name, language, and ground-truth text.
2. **Phoneme & BERT Feature Extraction** — Runs GPT-SoVITS's built-in preprocessing to extract phoneme sequences and BERT/HuBERT features from the prepared WAVs.
3. **SoVITS Vocoder Fine-Tuning (Stage 2)** — Trains the SoVITS vocoder for **8 epochs in FP32** using pretrained weights `s2G2333k.pth`. Skips if weights already exist.
4. **GPT Semantic Model Fine-Tuning (Stage 1)** — Trains the GPT model for **10 epochs, batch size 2, FP32 precision**, saving checkpoints every 5 epochs. Uses the `s1longer-v2.yaml` config with NCCL replaced by `gloo` backend (no multi-GPU on Orin).
5. **Weight Validation** — Confirms both `.pth` and `.ckpt` files exist in `custom_weights/`, then generates an inference config pointing to the latest weights.

### `nightly_tts_trainer.py` — Continuous Quality Loop

A more sophisticated script that:
- **Prepares and trims** WAV files with silence removal (`silenceremove` at −40 dB threshold).
- **Extracts MFCC profiles** (20 coefficients, mean + std, L2-normalized) from reference clips for similarity scoring.
- **Evaluates model output** by sending benchmark prompts to the local GPT-SoVITS inference server on `127.0.0.1:9880`, generating candidate WAVs, and comparing their MFCC profiles against the reference.
- **Tracks state** in `state.json` and `history.jsonl` under `/opt/raphael-tts-dataset/nightly_eval/`.
- **Backs up previous weights** to `backup_prev/` before overwriting.

### `deploy_raphael_train_z170n.yml` — Piper Training Deployment

An Ansible playbook that provisions the z170n for Piper voice training:
- Installs system dependencies (ffmpeg, espeak-ng, libsndfile, build-essential).
- Creates directory structure under `/opt/raphael-train/`.
- Copies a raw dataset ZIP from the control node.
- Clones the Piper repo, builds the `monotonic_align` Cython extension.
- Downloads the `en_US-amy-medium` checkpoint from Hugging Face for transfer learning.
- Deploys a `run_training.sh` wrapper that **pauses llama-server** during training to free GPU memory.

---

## 3. How It's Deployed & Wired Together

### Ansible Playbook: `finetune-gpt-sovits.yml`

| Step | Action | Details |
|---|---|---|
| 1 | Stop services | `systemctl stop raphael-tts gpt-sovits-backend` — frees Orin Nano's unified memory |
| 2 | Create dirs | Ensures `/opt/raphael-tts-dataset/train_sage/` exists, owned by `maynard` |
| 3 | Copy script | Deploys `run_sage_finetune.py` to the training directory |
| 4 | Run training | Executes the script with full `LD_LIBRARY_PATH` for CUDA 12.6 on aarch64; runs **async** with 1800s timeout, polling every 15s |
| 5 | Restart services | Restarts `gpt-sovits-backend` and `raphael-tts` systemd units |
| 6 | Health check | Waits for port **9880** on localhost (120s timeout) |

### Data Flow

```
Isolated vocals (UVR-MDX-NET)
  → ffmpeg trim/resample → train_sage/wavs/sage_XXXX.wav
  → train.list manifest
  → GPT-SoVITS preprocessing (BERT + HuBERT + phonemes)
  → SoVITS Stage-2 training (8 epochs) → custom_weights/raphael_sage_e8*.pth
  → GPT Stage-1 training (10 epochs) → custom_weights/raphael_sage-e*.ckpt
  → Inference config generated → loaded by gpt-sovits-backend on :9880
```

### Key Ports & Services

| Service | Port | Role |
|---|---|---|
| `gpt-sovits-backend` | 9880 | TTS inference API (serves fine-tuned model) |
| `raphael-tts` | — | Frontend/systemd unit wrapping the TTS service |
| `llama-server` | — | Paused on z170n during Piper training to free VRAM |

### Training Environment Details

- **Orin Nano**: FP32 precision (no mixed precision due to limited VRAM), `gloo` process group backend (single GPU), CUDA 12.6 aarch64 libraries.
- **z170n**: GTX 1080 Ti, full PyTorch stack with `pytorch-lightning`, `onnxruntime`, and `faster-whisper` for the Piper pipeline.
- **Both hosts**: User `maynard`, Python venvs isolated from system packages.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 11:30 PM EST.*
