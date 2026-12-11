# Raphael Train – Fine-Tuning Orchestrator

## Overview

Raphael Train is a multi-node voice-model fine-tuning pipeline that produces custom TTS (text-to-speech) voice models for the Raphael homelab assistant. It orchestrates two parallel training tracks across dedicated GPU hardware: a **Piper** voice pipeline on `z170n` (GTX 1080 Ti) and a **GPT-SoVITS v2** pipeline on `orin-nano` (Jetson Orin Nano). Both tracks are driven by Ansible playbooks from `homelab-iac`, use isolated Python virtual environments, and coordinate with running inference services to avoid GPU memory contention.

---

## 1. What Is Installed and Configured

### Hardware Targets

| Node (`IP`) | GPU | Role |
|---|---|---|
| `z170n` | NVIDIA GTX 1080 Ti | Piper voice training |
| `orin-nano` | Jetson Orin Nano | GPT-SoVITS v2 fine-tuning |

### Directory Layout

| Path | Node | Purpose |
|---|---|---|
| `/opt/raphael-train/` | `z170n` | Root of Piper training pipeline |
| `/opt/raphael-train/.venv/` | `z170n` | Python virtualenv (ML/audio stack) |
| `/opt/raphael-train/piper/` | `z170n` | Cloned Piper repo (`master`) |
| `/opt/raphael-train/base_ckpt/` | `z170n` | Base checkpoint (`amy_medium.ckpt`) |
| `/opt/raphael-train/work/` | `z170n` | Working directory for training runs |
| `/opt/raphael-tts-dataset/` | `orin-nano` | Shared dataset root |
| `/opt/raphael-tts-dataset/isolated/` | `orin-nano` | UVR-isolated vocal stems |
| `/opt/raphael-tts-dataset/train_sage/` | `orin-nano` | Prepared clips, logs, lists |
| `/opt/gpt-sovits/repo/` | `orin-nano` | GPT-SoVITS source repository |
| `/opt/gpt-sovits/venv/` | `orin-nano` | Python virtualenv for GPT-SoVITS |
| `/opt/gpt-sovits/custom_weights/` | `orin-nano` | Fine-tuned model weights output |

---

## 2. What Each Service/Component Does

### Piper Training Pipeline (`z170n`)

The Piper pipeline fine-tunes a pre-trained `en_US-amy-medium` voice model using transfer learning. The Ansible playbook `deploy_raphael_train_z170n.yml` handles the full setup:

- **System dependencies**: Installs `ffmpeg`, `espeak-ng`, `libsndfile1`, `python3-venv`, `build-essential`, and other audio/build tooling via `apt`.
- **Python virtualenv**: Creates `/opt/raphael-train/.venv/` with the ML/audio stack — `numpy`, `scipy`, `soundfile`, `librosa`, `demucs`, `speechbrain`, `faster-whisper`, `pytorch-lightning`, `onnxruntime`.
- **Piper source**: Clones `https://github.com/rhasspy/piper.git` (branch `master`) into `/opt/raphael-train/piper/`, installs `piper-train` in editable mode (`--no-deps`), and builds the `monotonic_align` Cython extension (`core.so`).
- **Base checkpoint**: Downloads `amy_medium.ckpt` (epoch 1999, step 164000) from Hugging Face as the starting point for transfer learning.
- **GPU coordination**: A `run_training.sh` wrapper script pauses `llama-server` during training to prevent GPU memory contention on the shared GTX 1080 Ti.

### GPT-SoVITS v2 Fine-Tuning (`orin-nano`)

The GPT-SoVITS pipeline fine-tunes a v2 model on curated "Great Sage" voice clips. The playbook `finetune-gpt-sovits.yml` orchestrates:

- **Service shutdown**: Stops `raphael-tts` and `gpt-sovits-backend` systemd units to free the Orin Nano's unified memory for training.
- **Audio preparation**: `run_sage_finetune.py` processes UVR-isolated vocal stems from `/opt/raphael-tts-dataset/isolated/` — applies highpass filtering (80 Hz), resamples to 32 kHz mono PCM S16LE via `ffmpeg`, and writes a `train.list` manifest.
- **5-phase training**: The script runs dataset preparation (phoneme/BERT feature extraction), then fine-tunes both the SoVITS model (using `s2G2333k.pth` / `s2D2333k.pth` pretrained weights) and the GPT model (using `s1bert25hz` checkpoint), with BERT features from `chinese-roberta-wwm-ext-large` and HuBERT from `chinese-hubert-base`.
- **Service restart**: After training completes, restarts `gpt-sovits-backend` and `raphael-tts` with the new weights from `/opt/gpt-sovits/custom_weights/`.
- **Health check**: Waits up to 120 seconds for port `9880` on `127.0.0.1` to confirm the backend is serving.

### Dataset Mining (`orin-nano`)

The playbook `mine-sage-dataset.yml` deploys and runs `mine_and_align_sage.py` — an autonomous script that mines and strictly aligns Great Sage voice clips from source media, producing the isolated vocal stems that feed into the fine-tuning pipeline.

---

## 3. How It Is Deployed and Wired Together

### Ansible Playbook Flow

| Playbook | Target | Key Action |
|---|---|---|
| `deploy_raphael_train_z170n.yml` | `z170n` | Full Piper pipeline setup |
| `mine-sage-dataset.yml` | `orin-nano` | Mine & align voice clips |
| `finetune-gpt-sovits.yml` | `orin-nano` | GPT-SoVITS v2 training |

### Data Flow

1. **Dataset mining** (`mine-sage-dataset.yml`) runs `mine_and_align_sage.py` on `orin-nano`, producing UVR-isolated vocal stems in `/opt/raphael-tts-dataset/isolated/`.
2. **GPT-SoVITS fine-tuning** (`finetune-gpt-sovits.yml`) copies `run_sage_finetune.py` to `orin-nano`, stops inference services, runs the 5-phase training pipeline (async, 1800s timeout, 15s poll), then restarts services and health-checks port `9880`.
3. **Piper training** (`deploy_raphael_train_z170n.yml`) sets up the full environment on `z170n` — dependencies, virtualenv, Piper source, base checkpoint — and deploys `run_training.sh` which pauses `llama-server` during GPU-intensive training.

### Key Ports & Services

- **`raphael-tts`** (systemd, `orin-nano`): TTS inference service, stopped during training, restarted after.
- **`gpt-sovits-backend`** (systemd, `orin-nano`): GPT-SoVITS inference backend on port `9880`, stopped during training, restarted after.
- **`llama-server`** (`z170n`): LLM inference server, paused by `run_training.sh` to free GPU memory for Piper training.

### Environment Details

- **CUDA paths** (`orin-nano`): `LD

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 09:14 AM EST.*
