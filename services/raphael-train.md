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

The Piper track fine-tunes a neural TTS voice using **transfer learning** from a pre-trained `en_US-amy-medium` checkpoint. The pipeline:

- **Installs system dependencies** via `apt`: `ffmpeg`, `espeak-ng`, `libsndfile1`, `python3-venv`, `build-essential`, and others needed for audio I/O and native compilation.
- **Creates a Python virtualenv** at `/opt/raphael-train/.venv/` with the full ML/audio stack: `numpy`, `scipy`, `soundfile`, `librosa`, `demucs`, `speechbrain`, `faster-whisper`, `pytorch-lightning`, and `onnxruntime`.
- **Installs `piper-train`** in editable mode (`--no-deps`) and compiles the `monotonic_align` Cython extension — a critical C extension that aligns phoneme durations during VITS-based training.
- **Downloads the base checkpoint** (`amy_medium.ckpt`, epoch 1999, step 164000) from Hugging Face as the starting point for transfer learning.
- **Deploys a background runner** (`run_training.sh`) that pauses `llama-server` during training to prevent GPU VRAM contention on the shared GTX 1080 Ti.

### GPT-SoVITS v2 Fine-Tuning (`orin-nano`)

The GPT-SoVITS track produces a custom voice model using the **Great Sage** character dataset — eight verified vocal clips isolated via UVR (Universal Vocal Remover). The pipeline:

- **Stops inference services** (`raphael-tts`, `gpt-sovits-backend`) to free the Orin Nano's unified memory for training — critical because the Jetson shares RAM between CPU and GPU.
- **Runs `run_sage_finetune.py`**, a five-stage pipeline:
  1. **Audio preparation**: Each UVR-isolated stem is processed through `ffmpeg` (highpass filter at 80 Hz, resampled to 32 kHz mono PCM) and written to `train_sage/wavs/`.
  2. **Phoneme & BERT feature extraction**: Uses `chinese-roberta-wwm-ext-large` for BERT features and `chinese-hubert-base` for HuBERT features.
  3. **SoVITS S2 fine-tuning**: Trains the SoVITS acoustic model (stage 2) in FP32 using pretrained `s2G2333k.pth` and `s2D2333k.pth` weights.
  4. **GPT stage-1 fine-tuning**: Trains the GPT text-to-phoneme model using `s1bert25hz-5kh-longer` pretrained checkpoint.
  5. **Weight export**: Copies final weights to `/opt/gpt-sovits/custom_weights/`.
- **Restarts inference services** and waits for the GPT-SoVITS backend to open on **port 9880** (120-second timeout).

### Dataset Mining (`orin-nano`)

The `mine-sage-dataset.yml` playbook deploys and runs `mine_and_align_sage.py`, an autonomous script that mines and strictly aligns Great Sage voice clips from source media, producing the UVR-isolated stems in `/opt/raphael-tts-dataset/isolated/`.

---

## 3. How It Is Deployed and Wired Together

### Ansible Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy_raphael_train_z170n.yml` | `z170n` | Full Piper pipeline setup |
| `finetune-gpt-sovits.yml` | `orin-nano` | GPT-SoVITS v2 training |
| `mine-sage-dataset.yml` | `orin-nano` | Dataset mining & alignment |

### Data Flow

1. **Dataset mining** (`mine-sage-dataset.yml`) runs on `orin-nano`, producing isolated vocal stems in `/opt/raphael-tts-dataset/isolated/`.
2. **GPT-SoVITS fine-tuning** (`finetune-gpt-sovits.yml`) consumes those stems, runs the 5-stage training pipeline, and outputs weights to `/opt/gpt-sovits/custom_weights/`.
3. **Inference restart**: After training, `gpt-sovits-backend` and `raphael-tts` systemd units restart with the new weights, serving on port **9880**.
4. **Piper training** (`deploy_raphael_train_z170n.yml`) runs independently on `z170n`, using a raw dataset zip copied from `ai-master` and the Amy base checkpoint.

### GPU Memory Coordination

- On `z170n`: `run_training.sh` pauses `llama-server` before Piper training begins, then resumes it afterward.
- On `orin-nano`: The Ansible playbook explicitly stops `raphael-tts` and `gpt-sovits-backend` systemd services before training, then restarts them after — essential because the Jetson Orin Nano uses **unified memory** shared between CPU and GPU.

### Key Ports & Services

- **Port 9880** on `orin-nano`: GPT-SoVITS backend inference endpoint (waited on after training).
- **Systemd units**: `raphael-tts`,

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 08:38 PM EST.*
