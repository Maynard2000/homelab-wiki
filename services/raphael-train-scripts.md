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
2. **Phoneme & BERT Feature Extraction** — Runs GPT-SoVITS's built-in preprocessing to extract phoneme sequences and BERT/HuBERT features using the `chinese-roberta-wwm-ext-large` and `chinese-hubert-base` pretrained models.
3. **SoVITS Vocoder Fine-Tuning** — Trains the stage-2 SoVITS vocoder for 8 epochs in FP32 precision. If a checkpoint matching `raphael_sage_e8*.pth` already exists, this step is skipped.
4. **GPT Semantic Model Fine-Tuning** — Trains the stage-1 GPT model for 10 epochs, batch size 2, FP32 precision, saving weights every 5 epochs. The process group backend is switched from `nccl` to `gloo` for ARM compatibility.
5. **Weight Validation & Inference Config** — Locates the latest `.pth` and `.ckpt` files in `/opt/gpt-sovits/custom_weights/`, raises an error if either is missing, and writes an inference configuration JSON pointing to the custom weights and BERT base paths.

### `nightly_tts_trainer.py` — Continuous Quality Loop (Orin Nano)

This script runs on a periodic schedule and performs **evaluation-driven re-training**:

- **Audio Preparation** — Uses `ffmpeg` with a more aggressive filter chain than the one-shot script: highpass at 80 Hz plus silence removal at both start and end (threshold −40 dB, 0.05 s duration), resampled to 32 kHz mono PCM.
- **MFCC Profile Extraction** — Loads each reference WAV via `librosa`, computes 20 MFCC coefficients, concatenates mean and standard deviation into a 40-dimensional vector, and L2-normalizes it. This profile serves as a voice fingerprint.
- **Model Evaluation** — Sends benchmark prompts to the GPT-SoVITS inference backend at `127.0.0.1:9880` via HTTP, passing the reference audio path, prompt text, and generation parameters (`top_k=5`, `top_p=0.85`, `temperature=0.6`). Three benchmark prompts are used, each testing different Great Sage speech patterns.
- **State Tracking** — Writes evaluation results to `state.json` and appends to `history.jsonl` in `/opt/raphael-tts-dataset/nightly_eval/`. Previous weights are backed up to `backup_prev/` before any re-training.

### `deploy_raphael_train_z170n.yml` — Piper Training Setup (z170n)

This Ansible playbook provisions the entire Piper training environment:

- **System Dependencies** — Installs `ffmpeg`, `espeak-ng`, `libsndfile1`, `python3-venv`, `build-essential`, `git`, and related packages via `apt`.
- **Directory Structure** — Creates `/opt/raphael-train/` with subdirectories `work/` and `base_ckpt/`, owned by the `maynard` user.
- **Piper Clone & Build** — Clones `rhasspy/piper` from GitHub, creates a Python venv, installs the full ML/audio stack (PyTorch Lightning, librosa, demucs, speechbrain, faster-whisper, ONNX Runtime), then installs `piper-train` in editable mode and builds the `monotonic_align` Cython extension.
- **Base Checkpoint** — Downloads the `en_US-amy-medium` checkpoint from Hugging Face (URL stored base64-encoded in the playbook) for transfer learning.
- **Training Wrapper** — Deploys `run_training.sh`, a script that pauses `llama-server` during training to free GPU memory, then resumes it afterward.

### `finetune-gpt-sovits.yml` — Orin Nano Training Playbook

This playbook orchestrates the full GPT-SoVITS fine-tuning run:

1. **Stops inference services** (`raphael-tts`, `gpt-sovits-backend`) to free the Orin Nano's unified memory.
2. **Copies** `run_sage_finetune.py` to the training directory.
3. **Runs the training script** with a carefully constructed `LD_LIBRARY_PATH` pointing to CUDA 12.6 libraries for aarch64, including `cudss`, `cusparselt`, and `CUPTI`. The task runs asynchronously with a 1800-second timeout and 15-second polling interval.
4. **Restarts services** and waits for port 9880 to open (120-second timeout).

---

## 3. How It Is Deployed & Wired Together

### Deployment Flow

```
homelab-iac repo
├── playbooks/
│   ├── finetune-gpt-sovits.yml    → orin-nano (GPT-SoVITS v2)
│   └── deploy_raphael_train_z170n.yml → z170n (Piper)
└── files/
    └── run_sage_finetune.py       → copied to orin-nano at deploy time
```

### Data Flow (Orin Nano)

```
/opt/raphael-tts-dataset/isolated/     ← source WAVs (UVR-isolated vocals)
        │
        ▼  ffmpeg highpass + resample
/opt/raphael-tts-dataset/train_sage/wavs/   ← training-ready 32kHz mono PCM
        │
        ▼  GPT-SoVITS preprocessing (phonemes, BERT, HuBERT)
/opt/raphael-tts-dataset/train_sage/logs/raphael_sage/   ← experiment logs
        │
        ▼  s2_train.py (8 epochs) + s1_train.py (10 epochs)
/opt/gpt-sovits/custom_weights/       ← raphael_sage_e*.pth + raphael_sage-e*.ckpt
        │
        ▼  systemd restart
raphael-tts / gpt-sovits-backend      ← inference on port 9880
```

### Key Ports & Services

| Service | Host | Port | Role |
|---|---|---|---|
| `gpt-sovits-backend` | orin-nano | 9880 | TTS inference API (HTTP) |
| `raphael-tts` | orin-nano | — | Frontend TTS service consuming backend |
| `llama-server` | z170n | — | Paused during Piper training to free GPU |

### Training Constraints

- **Orin Nano**: FP32 only (no FP16 training due to unified memory architecture), batch size 2 for GPT stage, `gloo` process group backend instead of `nccl` for ARM compatibility.
- **z170n**: GTX 1080 Ti (11 GB VRAM), `llama-server` must be paused during training to avoid OOM.
- **Dataset**: Both platforms use the same 8 verified clips (`0008`, `0009`, `0021`, `0026`, `0038`, `0113`, `0134`, `0161`) with identical ground-truth text transcriptions.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 10:32 AM EST.*
