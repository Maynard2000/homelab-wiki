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
3. **SoVITS Vocoder Fine-Tuning** — Trains the SoVITS vocoder for **8 epochs in FP32** precision. It skips this step if a checkpoint matching `raphael_sage_e8*.pth` already exists in the weights directory.
4. **GPT Semantic Model Fine-Tuning** — Trains the GPT stage-1 model for **10 epochs, batch size 2, FP32** precision, saving checkpoints every 5 epochs.
5. **Weight Verification & Inference Config** — Locates the latest `.pth` and `.ckpt` files, raises an error if either is missing, and writes an inference config JSON pointing to the custom weights and pretrained BERT/HuBERT paths.

All subprocess calls run from the `GPT_SoVITS` directory with `PYTHONPATH` set to include both the repo root and the `GPT_SoVITS` package. The process group backend is switched from `nccl` to `gloo` for ARM compatibility.

### `nightly_tts_trainer.py` — Continuous Quality Loop (Orin Nano)

This script provides **automated periodic evaluation and re-training**:

- **Audio Preparation** — Uses `ffmpeg` with a more aggressive filter chain than the one-shot script: highpass at 80 Hz plus silence removal at both start and end (threshold −40 dB, 0.05 s duration) to trim dead air.
- **MFCC Voice Profiling** — Extracts a 40-dimensional MFCC profile (20 coefficients × mean + std) via `librosa`, L2-normalized, to serve as a reference embedding for quality comparison.
- **Model Evaluation** — Sends benchmark prompts to the GPT-SoVITS inference backend at `127.0.0.1:9880` via HTTP, generating candidate WAVs. Compares output quality against the reference MFCC profile.
- **State Tracking** — Writes evaluation results to `state.json` and appends to `history.jsonl` for longitudinal quality tracking.
- **Re-training Trigger** — Backs up current weights to `backup_prev/` before initiating re-training if quality degrades.

### `deploy_raphael_train_z170n.yml` — Piper Training Setup (z170n)

This Ansible playbook provisions the entire Piper training environment:

- **System deps** — Installs `ffmpeg`, `espeak-ng`, `libsndfile1`, `python3-venv`, `build-essential`, `git`, and friends via `apt`.
- **Directory structure** — Creates `/opt/raphael-train/` with `work/` and `base_ckpt/` subdirectories.
- **Dataset transfer** — Copies `raw_dataset.zip` from the control node (`/tmp/raw_dataset.zip`) to the target.
- **Piper clone & build** — Clones `rhasspy/piper` from GitHub, installs `piper-train` in editable mode (`--no-deps`), and builds the `monotonic_align` Cython extension.
- **ML stack** — Installs PyTorch Lightning, librosa, demucs, speechbrain, faster-whisper, onnxruntime, and supporting libraries into the venv.
- **Base checkpoint** — Downloads the `en_US-amy-medium` checkpoint from HuggingFace (URL stored base64-encoded in the playbook) for transfer learning.
- **Training wrapper** — Deploys `run_training.sh`, a bash script that pauses `llama-server` during training to free GPU memory, then resumes it afterward.

### `finetune-gpt-sovits.yml` — Orin Nano Training Orchestration

This playbook handles the full lifecycle on the Orin Nano:

1. **Stops inference services** (`raphael-tts`, `gpt-sovits-backend`) to free unified memory.
2. **Copies** `run_sage_finetune.py` to the training directory.
3. **Runs training** as a non-root shell task with `LD_LIBRARY_PATH` set to include CUDA 12.6 and NVIDIA library paths for aarch64. The task runs asynchronously with a 1800-second timeout and 15-second poll interval.
4. **Restarts services** (`gpt-sovits-backend`, `raphael-tts`) with the new weights.
5. **Waits for port 9880** to open (120-second timeout) confirming the backend is serving with fine-tuned weights.

---

## 3. How It Is Deployed & Wired Together

### Deployment Flow

```
homelab-iac/
├── playbooks/
│   ├── deploy_raphael_train_z170n.yml   ← provisions z170n Piper env
│   └── finetune-gpt-sovits.yml         ← triggers Orin Nano training
└── files/
    └── run_sage_finetune.py            ← copied to orin-nano at deploy time
```

### Data Flow & Ports

| Flow | Detail |
|---|---|
| Training audio source | Isolated vocal stems in `/opt/raphael-tts-dataset/isolated/` (UVR-MDX-NET output) |
| Training manifest | `train.list` — pipe-delimited: `wav_path\|speaker\|lang\|text` |
| SoVITS weights output | `/opt/gpt-sovits/custom_weights/raphael_sage_e*.pth` |
| GPT weights output | `/opt/gpt-sovits/custom_weights/raphael_sage-e*.ckpt` |
| Inference endpoint | `127.0.0.1:9880` (GPT-SoVITS backend, systemd-managed) |
| Nightly eval HTTP | POST to port 9880 with text, reference audio path, and generation params (top_k=5, top_p=0.85, temp=0.6) |
| z170n GPU coordination | `run_training.sh` stops `llama-server` before Piper training, restarts after |

### Key Configuration Details

- **Precision**: Both SoVITS and GPT stages run in FP32 (`"32-true"`) — no mixed precision — critical for the Orin Nano's unified memory architecture where FP16 can cause numerical instability on ARM.
- **Process group**: Switched from `nccl` to `gloo` backend for single-GPU ARM compatibility.
- **CUDA paths**: The playbook explicitly sets `LD_LIBRARY_PATH` to include `/usr/local/cuda-12.6/targets/aarch64-linux/lib` and NVIDIA pip-installed libs (`cudss`, `cusparselt`).
- **Idempotency**: The SoVITS training step checks for existing epoch-8 weights before re-running; the Piper playbook uses `creates:` guards on the Cython build and checkpoint download.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 03:19 PM EST.*
