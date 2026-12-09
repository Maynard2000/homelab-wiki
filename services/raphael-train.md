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

The Piper track takes a pre-trained `en_US-amy-medium` checkpoint and fine-tunes it on the custom Raphael voice dataset. The Ansible playbook `deploy_raphael_train_z170n.yml` handles the full setup:

- **System dependencies**: installs `ffmpeg`, `espeak-ng`, `libsndfile1`, `python3-venv`, `build-essential`, and friends via `apt`.
- **Python virtualenv**: creates `/opt/raphael-train/.venv/` and installs the ML/audio stack — `numpy`, `scipy`, `soundfile`, `librosa`, `demucs`, `speechbrain`, `faster-whisper`, `pytorch-lightning`, `onnxruntime`.
- **Piper source**: clones `https://github.com/rhasspy/piper.git` (branch `master`) into `/opt/raphael-train/piper/`, installs `piper-train` in editable mode (`--no-deps`), and builds the `monotonic_align` Cython extension (`core.so`).
- **Base checkpoint**: downloads `amy_medium.ckpt` (epoch 1999, step 164000) from HuggingFace into `/opt/raphael-train/base_ckpt/`.
- **Dataset**: copies `raw_dataset.zip` from the control node (`/tmp/raw_dataset.zip`) to `z170n`.
- **GPU-safe runner**: deploys `run_training.sh`, a wrapper script that pauses `llama-server` during training to free GPU memory, then resumes it afterward.

### GPT-SoVITS v2 Fine-Tuning (`orin-nano`)

The GPT-SoVITS track fine-tunes a v2 model on isolated vocal clips of the "Great Sage" voice character. The pipeline is driven by `finetune-gpt-sovits.yml` and the Python script `run_sage_finetune.py`:

- **Dataset mining**: the `mine-sage-dataset.yml` playbook copies `mine_and_align_sage.py` to `orin-nano` and runs it against `/opt/raphael-tts-dataset/` to extract and align vocal stems via UVR (MDX-NET Inst HQ 3 model).
- **Clip preparation**: `run_sage_finetune.py` processes 8 curated clips (IDs `0008`–`0161`), applying `highpass=f=80`, resampling to 32 kHz mono PCM S16LE via `ffmpeg`, and writing a `train.list` manifest.
- **Pretrained models**: uses GPT-SoVITS v2 pretrained weights — `s2G2333k.pth`, `s2D2333k.pth`, `s1bert25hz-5kh-longer` checkpoint, plus `chinese-roberta-wwm-ext-large` (BERT) and `chinese-hubert-base` (HuBERT) feature extractors.
- **Training**: runs a 5-step pipeline (phoneme extraction → BERT features → SoVITS fine-tune → GPT fine-tune → weight export) in FP32 mode on CUDA device 0, with output weights saved to `/opt/gpt-sovits/custom_weights/`.
- **Service restart**: after training, the playbook restarts `gpt-sovits-backend` and `raphael-tts` systemd services, then waits for port **9880** to open (120 s timeout).

---

## 3. How It Is Deployed and Wired Together

### Ansible Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy_raphael_train_z170n.yml` | `z170n` | Full Piper pipeline setup |
| `finetune-gpt-sovits.yml` | `orin-nano` | GPT-SoVITS v2 fine-tune |
| `mine-sage-dataset.yml` | `orin-nano` | Dataset mining & alignment |

### Deployment Flow

1. **Piper track (`z170n`)**: `deploy_raphael_train_z170n.yml` runs with `become: true`, installs system packages, creates the directory tree, copies the dataset zip, clones the Piper repo, builds the virtualenv, installs `piper-train`, downloads the base checkpoint, and deploys `run_training.sh`. Training is launched manually or via the wrapper script, which stops `llama-server` to avoid GPU contention.

2. **GPT-SoVITS track (`orin-nano`)**: `finetune-gpt-sovits.yml` first **stops** the `raphael-tts` and `gpt-sovits-backend` systemd services to free the Orin Nano's unified memory. It copies `run_sage_finetune.py` into the training directory, then executes it asynchronously (1800 s timeout, 15 s poll interval) with a custom `LD_LIBRARY_PATH` pointing to CUDA 12.6 and NVIDIA cuDSS/cusparselt libraries. After training completes, it **restarts** both services and waits for port 9880.

### Key Ports and Services

- **Port 9880** — GPT-SoVITS backend inference endpoint on `orin-nano`; the playbook waits for this port after restarting.
- **Systemd units**: `raphael-tts`, `gpt-sovits-backend` (both on `orin

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 03:07 PM EST.*
