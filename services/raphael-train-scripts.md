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
3. **SoVITS Vocoder Fine-Tuning** — Trains the stage-2 vocoder for **8 epochs in FP32** precision. It checks whether a checkpoint matching `raphael_sage_e8*.pth` already exists and skips if so.
4. **GPT Semantic Model Fine-Tuning** — Trains the stage-1 GPT model for **10 epochs, batch size 2, FP32** precision, saving checkpoints every 5 epochs. The process group backend is switched from `nccl` to `gloo` (required for ARM/Orin Nano).
5. **Weight Validation & Inference Config** — Locates the latest `.pth` and `.ckpt` files in `/opt/gpt-sovits/custom_weights/`, raises an error if either is missing, and generates an inference config JSON pointing to the new weights.

### `nightly_tts_trainer.py` — Continuous Quality Loop (Orin Nano)

This script runs on a periodic schedule and performs **evaluation-driven re-training**:

- **Audio Preparation** — Uses `ffmpeg` with a more aggressive filter chain than the one-shot script: highpass at 80 Hz plus `silenceremove` on both leading and trailing edges (threshold −40 dB, 50 ms duration), then resamples to 32 kHz mono.
- **MFCC Voice Profiling** — Extracts a 20-coefficient MFCC profile via `librosa`, concatenates mean and standard deviation vectors, and L2-normalizes them. This creates a compact fingerprint of the reference voice.
- **Benchmark Inference** — Sends three fixed benchmark prompts (e.g., *"Notice, power distribution across all cluster nodes is stable…"*) to the GPT-SoVITS backend at `127.0.0.1:9880` via HTTP, using the reference audio as a voice clone prompt (top_k=5, top_p=0.85, temperature=0.6).
- **State Tracking** — Writes evaluation results to `state.json` and appends to `history.jsonl` in `/opt/raphael-tts-dataset/nightly_eval/`. Previous weights are backed up to `backup_prev/` before any re-training.

### `deploy_raphael_train_z170n.yml` — Piper Training Setup (z170n)

This Ansible playbook provisions the entire Piper training environment:

- **System packages** — Installs `ffmpeg`, `espeak-ng`, `libsndfile1`, `python3-venv`, `build-essential`, `git`, and friends.
- **Piper clone & build** — Clones `rhasspy/piper` from GitHub, installs `piper-train` in editable mode (`--no-deps`), and compiles the `monotonic_align` Cython extension (the `core.so` shared library needed for VITS alignment).
- **ML stack** — Installs `pytorch-lightning`, `librosa`, `demucs`, `speechbrain`, `faster-whisper`, `onnxruntime`, and `soundfile` into an isolated venv.
- **Base checkpoint** — Downloads the `en_US-amy-medium` checkpoint (epoch 1999, step 164000) from HuggingFace for transfer learning.
- **Training wrapper** — Deploys `run_training.sh`, a bash script that pauses `llama-server` during training to free GPU memory, then resumes it afterward.

---

## 3. How It Is Deployed & Wired Together

### Ansible Playbook: `finetune-gpt-sovits.yml`

This playbook orchestrates the full Orin Nano training flow:

| Step | Action | Detail |
|---|---|---|
| 1 | Stop services | `systemctl stop raphael-tts gpt-sovits-backend` — frees unified memory on the Orin Nano |
| 2 | Create dirs | Ensures `/opt/raphael-tts-dataset/train_sage` exists, owned by `maynard` |
| 3 | Copy script | Deploys `run_sage_finetune.py` from `homelab-iac/files/` to the train directory |
| 4 | Run training | Executes the script via the GPT-SoVITS venv Python, with `LD_LIBRARY_PATH` set to CUDA 12.6 aarch64 libs, cuDSS, and cuSPARSE LT paths. Runs **async with 1800 s timeout**, polling every 15 s |
| 5 | Restart services | Restarts `gpt-sovits-backend` and `raphael-tts` systemd units |
| 6 | Health check | Waits up to 120 s for port **9880** on `127.0.0.1` to open |

### Data Flow Summary

```
Raw audio (ai-master)
  ├──→ z170n: raw_dataset.zip → Piper transfer learning (amy_medium base)
  └──→ orin-nano: /opt/raphael-tts-dataset/isolated/
         └── run_sage_finetune.py
               ├── ffmpeg → 32kHz mono WAVs in train_sage/wavs/
               ├── train.list manifest
               ├── Stage 2: SoVITS vocoder → custom_weights/raphael_sage_e8*.pth
               └── Stage 1: GPT semantic  → custom_weights/raphael_sage-e*.ckpt
                        └── gpt-sovits-backend (port 9880)
                              └── nightly_tts_trainer.py (eval loop)
                                    └── state.json / history.jsonl
```

### Key Ports & Services

| Service | Host | Port | Role |
|---|---|---|---|
| `gpt-sovits-backend` | orin-nano | 9880 | TTS inference API (HTTP) |
| `raphael-tts` | orin-nano | — | Frontend TTS service consuming backend |
| `llama-server` | z170n | — | Paused during Piper training to free GPU |

### Pretrained Model Dependencies (Orin Nano)

| Model | Path | Used By |
|---|---|---|
| SoVITS vocoder base | `pretrained_models/gsv-v2final-pretrained/s2G2333k.pth` | Stage 2 fine-tune |
| SoVITS discriminator | `pretrained_models/gsv-v2final-pretrained/s2D2333k.pth` | Stage 2 fine-tune |
| GPT semantic base | `pretrained_models/gsv-v2final-pretrained/s1bert25hz-5kh-longer-epoch=12-step=369668.ckpt` | Stage 1 fine-tune |
| BERT (RoBERTa) | `pretrained_models/chinese-roberta-wwm-ext-large` | Feature extraction |
| HuBERT | `pretrained_models/chinese-hubert-base` | Feature extraction |

The entire system is designed around **resource contention**: the Orin Nano's unified memory means inference services must be stopped before training, and the z170n's single GTX 1080 Ti requires pausing `llama-server` during Piper training. The nightly evaluator closes the loop by measuring output quality against MFCC profiles and benchmark prompts, enabling iterative improvement without manual intervention.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 06:07 AM EST.*
