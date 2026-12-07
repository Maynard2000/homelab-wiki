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
3. **SoVITS Vocoder Fine-Tuning (Stage 2)** — Trains the SoVITS vocoder for **8 epochs in FP32** using pretrained weights `s2G2333k.pth` / `s2D2333k.pth`. The script checks whether a matching `raphael_sage_e8*.pth` already exists and skips if so.
4. **GPT Semantic Model Fine-Tuning (Stage 1)** — Trains the GPT model for **10 epochs, FP32, batch size 2**, saving checkpoints every 5 epochs. Uses pretrained `s1bert25hz-5kh-longer-epoch=12-step=369668.ckpt`. The process group backend is switched from `nccl` to `gloo` for ARM compatibility.
5. **Weight Verification & Inference Config** — Collects the latest `.pth` and `.ckpt` from `/opt/gpt-sovits/custom_weights/`, raises `RuntimeError` if either is missing, and writes an inference config JSON pointing at the custom weights and pretrained BERT/HuBERT paths.

### `nightly_tts_trainer.py` — Continuous Quality Loop (Orin Nano)

A periodic re-evaluation and re-training script that:

- **Prepares reference WAVs** with silence trimming (`silenceremove` at −40 dB threshold) and highpass filtering, longer than the one-shot pipeline's prep.
- **Extracts MFCC profiles** (20 coefficients, mean + std, L2-normalized) from reference clips using `librosa` for similarity scoring.
- **Evaluates the live model** by sending benchmark prompts to the GPT-SoVITS backend at `127.0.0.1:9880` via HTTP, collecting candidate WAVs.
- **Tracks state** in `state.json` and appends to `history.jsonl` under `/opt/raphael-tts-dataset/nightly_eval/`.
- **Backs up weights** to `/opt/gpt-sovits/custom_weights/backup_prev/` before any re-training cycle.

### `run_training.sh` — z170n Training Wrapper

A Bash wrapper that detects whether `llama-server` is running, pauses it during Piper training to free GPU memory, then resumes it afterward. This prevents OOM on the GTX 1080 Ti's 11 GB VRAM.

---

## 3. How It Is Deployed & Wired Together

### Ansible Playbook: `finetune-gpt-sovits.yml` (Orin Nano)

| Step | Action | Detail |
|---|---|---|
| 1 | Stop inference services | `systemd` stops `raphael-tts` and `gpt-sovits-backend` to free unified memory |
| 2 | Ensure training dir | Creates `/opt/raphael-tts-dataset/train_sage` owned by `maynard` |
| 3 | Copy script | Deploys `run_sage_finetune.py` from `homelab-iac/files/` |
| 4 | Run training | Sets `LD_LIBRARY_PATH` for CUDA 12.6 aarch64 libs, runs the script **async** (30-min timeout, 15s poll) |
| 5 | Restart services | Restarts `gpt-sovits-backend` and `raphael-tts` with new weights |
| 6 | Health check | Waits up to 120s for port **9880** on `127.0.0.1` to open |

### Ansible Playbook: `deploy_raphael_train_z170n.yml` (z170n)

| Step | Action | Detail |
|---|---|---|
| 1 | System deps | Installs `ffmpeg`, `espeak-ng`, `libsndfile1`, `python3-venv`, `build-essential`, etc. |
| 2 | Directory structure | Creates `/opt/raphael-train/{work,base_ckpt}` |
| 3 | Copy dataset | Transfers `raw_dataset.zip` from `ai-master` |
| 4 | Clone Piper | `git clone` from `rhasspy/piper` master branch |
| 5 | Python venv | Installs PyTorch, librosa, demucs, speechbrain, faster-whisper, onnxruntime |
| 6 | Build Piper | `pip install --no-deps -e .` + compiles `monotonic_align` Cython extension |
| 7 | Download checkpoint | Fetches `en_US-amy-medium` checkpoint from HuggingFace (base64-encoded URL) |
| 8 | Deploy runner | Writes `run_training.sh` with llama-server pause/resume logic |

### Data Flow Summary

```
Verified clips (isolated/) ──ffmpeg──▶ 32kHz mono WAVs (train_sage/wavs/)
        │
        ▼
  run_sage_finetune.py
        │
        ├──▶ SoVITS .pth ──▶ /opt/gpt-sovits/custom_weights/
        ├──▶ GPT .ckpt  ──▶ /opt/gpt-sovits/custom_weights/
        │
        ▼
  gpt-sovits-backend (port 9880) ◀── raphael-tts (inference)
        │
        ▼
  nightly_tts_trainer.py ──▶ MFCC eval ──▶ history.jsonl
```

The Orin Nano runs both training and inference on unified memory, so services are stopped before training and restarted after. The z170n runs Piper training separately, pausing `llama-server` to avoid VRAM contention on the 1080 Ti.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 11:45 PM EST.*
