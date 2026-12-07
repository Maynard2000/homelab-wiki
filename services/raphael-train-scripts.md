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

### `run_sage_finetune.py` — One-Shot Fine-Tuning Pipeline (Orin Nano)

This script runs a **five-stage sequential pipeline** on the Orin Nano:

1. **Dataset Preparation** — Takes 8 verified Great Sage voice clips (IDs `0008`–`0161`), applies a highpass filter at 80 Hz via `ffmpeg`, resamples to 32 kHz mono PCM, and writes a `train.list` manifest with speaker name (`raphael_sage`), language (`en`), and ground-truth text.
2. **Phoneme & BERT Feature Extraction** — Runs GPT-SoVITS's built-in preprocessing to extract phoneme sequences and BERT/HuBERT features from the prepared WAVs, using pretrained models `chinese-roberta-wwm-ext-large` and `chinese-hubert-base`.
3. **SoVITS Vocoder Fine-Tuning (Stage 2)** — Trains the SoVITS vocoder for **8 epochs in FP32**. It generates a JSON config (`s2_raphael.json`) from the base `s2.json`, sets the pretrained weights (`s2G2333k.pth`, `s2D2333k.pth`), and invokes `s2_train.py`. If a checkpoint matching `raphael_sage_e8*.pth` already exists, this step is skipped.
4. **GPT Semantic Model Fine-Tuning (Stage 1)** — Trains the GPT semantic model for **10 epochs, FP32, batch size 2**, saving weights every 5 epochs. It loads the base config `s1longer-v2.yaml`, overrides precision to `32-true`, and sets `half_weights_save_dir` to the custom weights directory. The process group backend is switched from `nccl` to `gloo` (appropriate for single-GPU ARM). It invokes `s1_train.py`.
5. **Weight Validation & Inference Config** — After training, the script globs for the latest `.pth` and `.ckpt` files in `/opt/gpt-sovits/custom_weights/`. If either is missing, it raises a `RuntimeError`. It then writes an inference config JSON pointing to the custom BERT and HuBERT pretrained model paths.

### `nightly_tts_trainer.py` — Continuous Quality Loop (Orin Nano)

This script runs on a periodic schedule and performs **evaluation-driven re-training**:

- **Benchmark Inference** — It sends three fixed benchmark prompts (e.g., *"Notice, power distribution across all cluster nodes is stable."*) to the GPT-SoVITS backend at `127.0.0.1:9880` via HTTP, using the reference audio and text from each verified clip.
- **MFCC Quality Scoring** — For each generated candidate WAV, it extracts a 20-dimensional MFCC profile (mean + std, L2-normalized) using `librosa` and compares it against the reference clip's MFCC profile.
- **State Tracking** — Evaluation results are persisted in `state.json` and appended to `history.jsonl` under `/opt/raphael-tts-dataset/nightly_eval/`. Previous weights are backed up to `backup_prev/` before any re-training.
- **Re-training Trigger** — If quality degrades below a threshold, the script can re-run the fine-tuning pipeline with additional silence trimming (via `ffmpeg`'s `silenceremove` filter at −40 dB threshold) applied to the training WAVs.

### `deploy_raphael_train_z170n.yml` — Piper Training Setup (z170n)

This Ansible playbook provisions the z170n workstation for Piper-based voice training:

- **System Dependencies** — Installs `ffmpeg`, `espeak-ng`, `libsndfile1`, `python3-venv`, `build-essential`, `git`, and other build tools via `apt`.
- **Python ML Stack** — Creates a virtualenv at `/opt/raphael-train/.venv` and installs `numpy`, `scipy`, `soundfile`, `librosa`, `demucs`, `speechbrain`, `faster-whisper`, `pytorch-lightning`, `onnxruntime`, and others.
- **Piper Installation** — Clones the `rhasspy/piper` repo, installs `piper-train` in editable mode (`--no-deps`), and builds the `monotonic_align` Cython extension (required for VITS alignment).
- **Base Checkpoint** — Downloads the `en_US-amy-medium` checkpoint from HuggingFace as the starting point for transfer learning.
- **Training Wrapper** — Deploys `run_training.sh`, a bash script that pauses `llama-server` (to free GPU VRAM) during training and resumes it afterward.

### `finetune-gpt-sovits.yml` — Orin Nano Training Playbook

This playbook orchestrates the full GPT-SoVITS fine-tuning run on the Orin Nano:

1. **Stops inference services** (`raphael-tts`, `gpt-sovits-backend`) to free the Orin Nano's unified memory for training.
2. **Copies** `run_sage_finetune.py` to the training directory.
3. **Runs the training script** with a carefully constructed `LD_LIBRARY_PATH` that includes CUDA 12.6 libraries for aarch64, cuDSS, cuSPARSELt, and CUPTI. The task runs asynchronously with a 1800-second timeout and 15-second poll interval.
4. **Restarts services** (`gpt-sovits-backend`, `raphael-tts`) with the new fine-tuned weights.
5. **Waits for port 9880** to open (up to 120 seconds) to confirm the backend is serving inference again.

---

## 3. How It Is Deployed & Wired Together

### Data Flow

```
Source clips (isolated vocals)
  └─ /opt/raphael-tts-dataset/isolated/raphael_{id}_(Vocals)_UVR-MDX-NET-Inst_HQ_3.wav
       │
       ▼  ffmpeg: highpass 80Hz, 32kHz mono PCM
  Training WAVs
  └─ /opt/raphael-tts-dataset/train_sage/wavs/sage_{id}.wav
       │
       ▼  GPT-SoVITS preprocessing (phonemes + BERT/HuBERT)
  Feature tensors
  └─ /opt/raphael-tts-dataset/train_sage/logs/raphael_sage/
       │
       ▼  s2_train.py (8 epochs) → s1_train.py (10 epochs)
  Custom weights
  └─ /opt/gpt-sovits/custom_weights/raphael_sage_e*.pth  (SoVITS)
     /opt/gpt-sovits/custom_weights/raphael_sage-e*.ckpt (GPT)
       │
       ▼  gpt-sovits-backend loads weights, serves on :9880
  Inference API (raphael-tts)
```

### Port & Service Map

| Service | Host | Port | Role |
|---|---|---|---|
| `gpt-sovits-backend` | orin-nano | 9880 | GPT-SoVITS inference API (TTS generation) |
| `raphael-tts` | orin-nano | — | Frontend TTS service consuming the backend |
| `llama-server` | z170n | — | LLM inference (paused during Piper training) |

### Key Paths Summary

| Path | Host | Contents |
|---|---|---|
| `/opt/gpt-sovits/repo` | orin-nano | GPT-SoVITS source code |
| `/opt/gpt-sovits/venv` | orin-nano | Python 3.10 + CUDA 12.6 |
| `/opt/gpt-sovits/custom_weights/` | orin-nano | Trained `.pth` and `.ckpt` files |
| `/opt/raphael-tts-dataset/isolated/` | orin-nano | Source vocal clips (UVR-separated) |
| `/opt/raphael-tts-dataset/train_sage/` | orin-nano | Training WAVs, logs, manifests |
| `/opt/raphael-tts-dataset/nightly_eval/` | orin-nano | Evaluation state, history, candidate WAVs |
| `/opt/raphael-train/` | z170n | Piper training root |
| `/opt/raphael-train/.venv` | z170n | Python ML/audio virtualenv |
| `/opt/raphael-tr

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 01:53 AM EST.*
