# Raphael Train – Fine-Tuning Orchestrator

## Overview

Raphael Train is a multi-node voice-model fine-tuning pipeline that produces custom TTS (text-to-speech) voice models for the Raphael homelab assistant. It orchestrates two parallel training tracks across dedicated GPU hardware: a **Piper** voice pipeline on `z170n` (GTX 1080 Ti) and a **GPT-SoVITS v2** pipeline on `orin-nano` (Jetson Orin Nano). Both tracks are driven by Ansible playbooks from `homelab-iac`, use isolated Python virtual environments, and coordinate with running inference services to avoid GPU memory contention.

---

## 1. What Is Installed and Configured

### Hardware Targets

| Node | GPU | Role |
|------|-----|------|
| `z170n` | NVIDIA GTX 1080 Ti | Piper voice training (transfer learning from `en_US-amy-medium`) |
| `orin-nano` | Jetson Orin Nano (unified memory) | GPT-SoVITS v2 fine-tuning + dataset mining |

### Directory Layout

| Path | Node | Purpose |
|------|------|---------|
| `/opt/raphael-train/` | z170n | Root of the Piper training pipeline |
| `/opt/raphael-train/.venv/` | z170n | Python virtualenv with ML/audio stack |
| `/opt/raphael-train/piper/` | z170n | Cloned Piper repo (`master` branch) |
| `/opt/raphael-train/base_ckpt/` | z170n | Downloaded base checkpoint (`amy_medium.ckpt`) |
| `/opt/raphael-train/work/` | z170n | Working directory for training runs |
| `/opt/raphael-tts-dataset/` | orin-nano | Shared dataset root (isolated vocals, training lists) |
| `/opt/raphael-tts-dataset/isolated/` | orin-nano | UVR-isolated vocal stems (source audio) |
| `/opt/raphael-tts-dataset/train_sage/` | orin-nano | Prepared training clips, logs, and lists |
| `/opt/gpt-sovits/repo/` | orin-nano | GPT-SoVITS source repository |
| `/opt/gpt-sovits/venv/` | orin-nano | Python virtualenv for GPT-SoVITS |
| `/opt/gpt-sovits/custom_weights/` | orin-nano | Output directory for fine-tuned `.pth` and `.ckpt` weights |

### System Packages (z170n)

Installed via `apt`: `ffmpeg`, `espeak-ng`, `libsndfile1`, `libsndfile1-dev`, `python3-venv`, `python3-dev`, `build-essential`, `git`, `curl`, `zip`, `unzip`.

### Python Dependencies (z170n venv)

`numpy`, `scipy`, `soundfile`, `librosa`, `demucs`, `speechbrain`, `faster-whisper`, `pytorch-lightning`, `onnxruntime`, plus `piper-train` installed in editable mode with its `monotonic_align` Cython extension compiled via `build_monotonic_align.sh`.

---

## 2. What Each Component Does

### Dataset Mining (`mine-sage-dataset.yml`)

Runs on `orin-nano`. Copies `mine_and_align_sage.py` into `/opt/raphael-tts-dataset/` and executes it using the dataset-local virtualenv (`/opt/raphael-tts-dataset/venv/bin/python`). The script autonomously mines audio clips from source material, isolates vocals via UVR (producing files like `raphael_0008_(Vocals)_UVR-MDX-NET-Inst_HQ_3.wav` in the `isolated/` directory), and produces strict transcript alignment so each clip is paired with its ground-truth text. The playbook captures stdout and prints a mining summary for operator review.

### Piper Training Pipeline (`deploy_raphael_train_z170n.yml`)

Deploys the full Piper training environment on `z170n`. The playbook:

1. Installs system audio/build dependencies via `apt`.
2. Creates the `/opt/raphael-train/` directory tree (`work/`, `base_ckpt/`).
3. Copies a raw dataset zip from the control node (`/tmp/raw_dataset.zip`).
4. Clones the `rhasspy/piper` repository at `master`.
5. Creates a Python virtualenv and installs the full ML/audio stack.
6. Installs `piper-train` in editable mode (`--no-deps`) and compiles the `monotonic_align` Cython extension (required for VITS alignment).
7. Downloads the `en_US-amy-medium` base checkpoint (epoch 1999, step 164000) from HuggingFace for transfer learning.
8. Deploys a `run_training.sh` wrapper that **pauses `llama-server`** during training to free GPU VRAM, then resumes it afterward.

### GPT-SoVITS Fine-Tuning (`finetune-gpt-sovits.yml` + `run_sage_finetune.py`)

Runs on `orin-nano`. The playbook first **stops** the `raphael-tts` and `gpt-sovits-backend` systemd services to free the Orin Nano's unified memory. It then copies `run_sage_finetune.py` into the training directory and executes it asynchronously (up to 1800 seconds, polling every 15s). After training completes, the playbook **restarts** both inference services and waits for the GPT-SoVITS backend to open on port **9880**.

The Python script (`run_sage_finetune.py`) executes a five-stage pipeline:

| Stage | Action | Details |
|-------|--------|---------|
| 1/5 | Extract phonemes & BERT features | Runs GPT-SoVITS data preparation with BERT (`chinese-roberta-wwm-ext-large`) and HuBERT (`chinese-hubert-base`) pretrained models |
| 2/5 | (Dataset preparation continuation) | Processes audio into training-ready format |
| 3/5 | (Intermediate step) | — |
| 4/5 | Fine-tune SoVITS vocoder | 8 epochs, FP32 precision; skips if `raphael_sage_e8*.pth` already exists |
| 5/5 | Fine-tune GPT semantic model | 10 epochs, FP32, batch size 2; uses `gloo` process group backend |

The script processes 8 hardcoded "Great Sage" voice clips (IDs `0008`–`0161`), each sourced from UVR-isolated vocals in `/opt/raphael-tts-dataset/isolated/`. Audio is preprocessed with `ffmpeg` (highpass at 80 Hz, resampled to 32 kHz mono PCM S16LE) before training.

---

## 3. How It Is Deployed and Wired Together

### Ansible Playbook Flow

```
homelab-iac/
├── deploy_raphael_train_z170n.yml   → z170n (Piper pipeline setup)
├── mine-sage-dataset.yml            → orin-nano (dataset mining)
├── finetune-gpt-sovits.yml          → orin-nano (GPT-SoVITS training)
├── files/
│   └── run_sage_finetune.py         → deployed to orin-nano
└── scripts/
    └── mine_and_align_sage.py       → deployed to orin-nano
```

### GPU Memory Coordination

Both nodes run inference services that compete with training for GPU memory. The pipeline handles this explicitly:

- **z170n**: The `run_training.sh` wrapper detects whether `llama-server` is running, pauses it during Piper training, and resumes it afterward.
- **orin-nano**: The `finetune-gpt-sovits.yml` playbook stops `raphael-tts` and `gpt-sovits-backend` systemd units before training, then restarts them and waits for port 9880 to become available.

### Data Flow

```
Source audio → mine_and_align_sage.py → /opt/raphael-tts-dataset/isolated/
                                              ↓
                              run_sage_finetune.py (ffmpeg preprocess)
                                              ↓
                              /opt/raphael-tts-dataset/train_sage/wavs/
                                              ↓
                              GPT-SoVITS training (5 stages)
                                              ↓
                              /opt/gpt-sovits/custom_weights/
                              (raphael_sage_e*.pth + raphael_sage-e*.ckpt)
                                              ↓
                              gpt-sovits-backend restarts, loads new weights
                                              ↓
                              Port 9880 available for inference
```

### Key Ports and Services

| Service | Node | Port | Role |
|---------|------|------|------|
| `gpt-sovits-backend` | orin-nano | 9880 | TTS inference serving fine-tuned weights |
| `raphael-tts` | orin-nano | — | TTS orchestration layer |
| `llama-server` | z170n | — | LLM inference (paused during Piper training) |

### Environment Configuration

The GPT-SoVITS training script sets `PYTHONPATH` to include both the repo root and `GPT_SoVITS/` subdirectory. The Ansible playbook also exports a comprehensive `LD_LIBRARY_PATH` covering CUDA 12.6 libraries for aarch64, NVIDIA cuDSS and cuSPARSELt from the virtualenv, and system NVIDIA drivers—ensuring the Jetson Orin Nano's GPU is properly utilized during FP32 training.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 12:13 UTC.*
