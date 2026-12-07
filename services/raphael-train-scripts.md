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
4. **GPT Semantic Model Fine-Tuning** — Trains the GPT stage-1 model for **10 epochs, FP32, batch_size=2**, saving every 5 epochs. The process group backend is switched from `nccl` to `gloo` (required for ARM/Orin Nano compatibility).
5. **Weight Validation & Inference Config** — Locates the latest `.pth` and `.ckpt` files, raises an error if either is missing, and writes an inference configuration JSON pointing to the custom weights and pretrained BERT/HuBERT paths.

### `nightly_tts_trainer.py` — Continuous Quality Loop (Orin Nano)

This script runs on a periodic schedule and performs **evaluation-driven re-training**:

- **WAV Preparation** — Applies a more aggressive `ffmpeg` filter chain than the one-shot script: highpass at 80 Hz plus silence removal at both head and tail (−40 dB threshold, 0.05 s minimum duration), then resamples to 32 kHz mono.
- **MFCC Profile Extraction** — Uses `librosa` to compute 20 MFCCs, concatenates mean and standard deviation vectors, and L2-normalizes them to create a speaker embedding fingerprint.
- **Model Evaluation** — Sends benchmark prompts to the GPT-SoVITS inference backend at `127.0.0.1:9880` via HTTP, passing the reference audio and text for voice cloning. Generates candidate WAVs and scores them against the MFCC profile.
- **State Tracking** — Writes results to `state.json` and appends to `history.jsonl` in `/opt/raphael-tts-dataset/nightly_eval/`.
- **Backup & Re-train** — Maintains a `backup_prev/` directory under custom weights; triggers re-training if quality degrades.

### `deploy_raphael_train_z170n.yml` — Piper Pipeline (z170n)

This Ansible playbook provisions the entire Piper training environment:

- **System deps** — Installs `ffmpeg`, `espeak-ng`, `libsndfile1`, build tools, and Python headers.
- **Directory structure** — Creates `/opt/raphael-train/` with `work/` and `base_ckpt/` subdirectories.
- **Dataset transfer** — Copies `raw_dataset.zip` from the control node (`/tmp/raw_dataset.zip`).
- **Piper clone & build** — Clones `rhasspy/piper` from GitHub, installs `piper-train` with `--no-deps`, and compiles the `monotonic_align` Cython extension (the critical VITS alignment kernel).
- **ML stack** — Installs PyTorch Lightning, librosa, demucs (source separation), speechbrain, faster-whisper, ONNX Runtime, and soundfile into the venv.
- **Base checkpoint** — Downloads the `en_US-amy-medium` checkpoint from HuggingFace for transfer learning.
- **Training wrapper** — Deploys `run_training.sh`, which pauses `llama-server` during training to free GPU memory, then resumes it afterward.

### `finetune-gpt-sovits.yml` — Orin Nano Orchestration

This playbook ties the Orin Nano pipeline together end-to-end:

1. **Stops inference services** (`raphael-tts`, `gpt-sovits-backend`) to free unified memory.
2. **Copies** `run_sage_finetune.py` to the training directory.
3. **Runs training** as a long-running async task (30-minute timeout, 15-second poll) with the full CUDA 12.6 `LD_LIBRARY_PATH` set for ARM aarch64.
4. **Restarts services** with the new fine-tuned weights.
5. **Waits for port 9880** to open (120-second timeout) confirming the backend is healthy.

---

## 3. How It Is Deployed & Wired Together

### Data Flow

```
ai-master (source audio)
  │
  ├─► raw_dataset.zip ──► z170n:/opt/raphael-train/  ──► Piper transfer learning
  │
  └─► isolated clips ──► orin-nano:/opt/raphael-tts-dataset/isolated/
                              │
                              ▼
                    run_sage_finetune.py (5-stage pipeline)
                              │
                              ▼
                    /opt/gpt-sovits/custom_weights/
                      ├── raphael_sage_e8*.pth   (SoVITS vocoder)
                      └── raphael_sage-e*.ckpt   (GPT semantic)
                              │
                              ▼
                    gpt-sovits-backend (port 9880)
                              │
                              ▼
                    nightly_tts_trainer.py (eval loop)
```

### Key Ports & Services

| Service | Host | Port | Role |
|---|---|---|---|
| `gpt-sovits-backend` | orin-nano | 9880 | TTS inference API (HTTP) |
| `raphael-tts` | orin-nano | — | Frontend TTS service consuming backend |
| `llama-server` | z170n | — | Paused during Piper training to free VRAM |

### Deployment Mechanics

- **Ansible playbooks** in `homelab-iac/playbooks/` handle all remote provisioning. The Orin Nano playbook (`finetune-gpt-sovits.yml`) uses `async: 1800` / `poll: 15` for the long training run. The z170n playbook (`deploy_raphael_train_z170n.yml`) uses `creates:` guards on idempotent steps (Cython build, checkpoint download).
- **CUDA library paths** on the Orin Nano are explicitly set in the playbook shell task, pointing to both the venv's bundled NVIDIA libs (`cudss`, `cusparselt`) and the system CUDA 12.6 installation under `/usr/local/cuda-12.6/targets/aarch64-linux/lib`.
- **Process group backend** is patched from `nccl` to `gloo` in the fine-tune script — necessary because NCCL does not support the Orin Nano's ARM architecture.
- **Service lifecycle** is managed via systemd: inference services are stopped before training and restarted after, with a `wait_for` port check ensuring the backend is ready before the playbook completes.
- **Weight versioning** uses glob patterns (`raphael_sage_e8*.pth`, `raphael_sage-e*.ckpt`) sorted by modification time, with the nightly trainer maintaining a `backup_prev/` directory for rollback.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 08:19 AM EST.*
