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
2. **Phoneme & BERT Feature Extraction** — Runs GPT-SoVITS's built-in preprocessing to extract phoneme sequences and BERT/HuBERT features using the pretrained `chinese-roberta-wwm-ext-large` and `chinese-hubert-base` models.
3. **SoVITS Vocoder Fine-Tuning** — Trains the stage-2 SoVITS vocoder for **8 epochs in FP32** precision. It skips this step if a checkpoint matching `raphael_sage_e8*.pth` already exists in the weights directory.
4. **GPT Semantic Model Fine-Tuning** — Trains the stage-1 GPT model for **10 epochs, batch size 2, FP32 precision**, saving checkpoints every 5 epochs. The process group backend is switched from `nccl` to `gloo` for ARM compatibility.
5. **Weight Validation & Inference Config** — Locates the latest `.pth` and `.ckpt` files, raises an error if either is missing, and writes an inference config JSON pointing to the custom weights and pretrained BERT/HuBERT paths.

### `nightly_tts_trainer.py` — Continuous Quality Loop (Orin Nano)

This script provides ongoing model improvement:

- **Benchmark Evaluation** — Synthesizes 3 fixed benchmark prompts via the GPT-SoVITS backend on port **9880**, then compares output MFCC profiles (20 coefficients, mean + std, L2-normalized) against reference clips using cosine similarity.
- **State Tracking** — Writes results to `state.json` and appends to `history.jsonl` for longitudinal quality monitoring.
- **Re-Training Trigger** — If quality degrades, it can re-run the fine-tuning pipeline. It also trims silence from source WAVs using `ffmpeg`'s `silenceremove` filter before evaluation.

### `deploy_raphael_train_z170n.yml` — Piper Training Setup (z170n)

This Ansible playbook provisions the entire Piper training environment:

- Installs system dependencies (`ffmpeg`, `espeak-ng`, `libsndfile1`, `build-essential`, etc.)
- Creates the `/opt/raphael-train` directory structure (`work/`, `base_ckpt/`)
- Copies `raw_dataset.zip` from the control node
- Clones `rhasspy/piper` and installs the ML stack (PyTorch, librosa, demucs, speechbrain, faster-whisper, onnxruntime)
- Builds the `monotonic_align` Cython extension required by Piper's VITS architecture
- Downloads the `en_US-amy-medium` base checkpoint for transfer learning
- Deploys `run_training.sh`, a wrapper that **pauses llama-server** during training to free GPU memory, then resumes it afterward

### `finetune-gpt-sovits.yml` — Orin Nano Training Orchestration

This playbook ties the Orin Nano pipeline together:

1. **Stops** `raphael-tts` and `gpt-sovits-backend` systemd services to free unified memory
2. **Copies** `run_sage_finetune.py` to the training directory
3. **Runs** the fine-tuning script with a comprehensive `LD_LIBRARY_PATH` covering CUDA 12.6, cuDSS, cuSPARSELT, and NVIDIA ARM drivers — executed asynchronously with a 1800-second timeout and 15-second poll interval
4. **Restarts** both services with the new weights
5. **Waits** for port 9880 to become available (120-second timeout)

---

## 3. How It's Wired Together

### Data Flow

```
Source clips (isolated/) ──ffmpeg──▶ 32kHz mono WAVs (train_sage/wavs/)
        │
        ▼
  train.list manifest ──▶ GPT-SoVITS preprocessing (phonemes + BERT)
        │
        ▼
  SoVITS vocoder (8 epochs) ──▶ custom_weights/raphael_sage_e8*.pth
  GPT semantic (10 epochs)  ──▶ custom_weights/raphael_sage-e*.ckpt
        │
        ▼
  gpt-sovits-backend loads weights ──▶ port 9880 (inference API)
        │
        ▼
  nightly_tts_trainer.py evaluates via HTTP ──▶ state.json / history.jsonl
```

### Key Ports & Services

| Service | Host | Port | Role |
|---|---|---|---|
| `gpt-sovits-backend` | orin-nano | 9880 | TTS inference API (HTTP) |
| `raphael-tts` | orin-nano | — | Frontend TTS service consuming the backend |
| `llama-server` | z170n | — | Paused during Piper training to free GPU |

### Deployment Model

Both platforms use **Ansible playbooks** as the single source of truth. The Orin Nano playbook (`finetune-gpt-sovits.yml`) manages the full lifecycle: stop services → train → restart → health-check. The z170n playbook (`deploy_raphael_train_z170n.yml`) is idempotent — it uses `creates:` guards on the Cython build and checkpoint download, and `update: false` on the git clone to avoid redundant work. All operations run as user `maynard` with `become: true` for system-level tasks.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 12:40 PM EST.*
