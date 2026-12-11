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

Piper is a fast, local neural TTS engine. The training pipeline here performs **transfer learning**: it takes a pre-trained `en_US-amy-medium` checkpoint and retrains it on custom voice samples so the output sounds like the Great Sage character voice.

- **System dependencies** installed via `apt`: `ffmpeg`, `espeak-ng` (phonemizer), `libsndfile1`, `python3-venv`, `build-essential`, `git`, `curl`, `zip`/`unzip`.
- **Python virtualenv** at `/opt/raphael-train/.venv/` with ML/audio stack: `numpy`, `scipy`, `soundfile`, `librosa`, `demucs` (source separation), `speechbrain`, `faster-whisper` (STT for transcription), `pytorch-lightning`, `onnxruntime`.
- **piper-train** installed in editable mode (`--no-deps`) from the cloned repo, plus a custom Cython extension (`monotonic_align/core.so`) required for VITS alignment.
- **Base checkpoint** (`amy_medium.ckpt`) downloaded from Hugging Face as the starting point for transfer learning.
- **`run_training.sh`** wrapper script that pauses `llama-server` during training to free GPU VRAM, then resumes it afterward.

### GPT-SoVITS v2 Pipeline (`orin-nano`)

GPT-SoVITS is a higher-fidelity TTS system that combines a GPT-style language model with a SoVITS (VITS-based) vocoder. The pipeline fine-tunes both stages on verified Great Sage voice clips.

- **Dataset mining** (`mine-sage-dataset.yml`): Deploys `mine_and_align_sage.py` to `orin-nano`, which extracts and aligns voice clips from source media using UVR (Universal Vocal Remover) isolation.
- **Fine-tuning** (`finetune-gpt-sovits.yml`): Runs `run_sage_finetune.py`, a 5-step pipeline:
  1. **Audio prep** – High-pass filter (80 Hz), resample to 32 kHz mono PCM via `ffmpeg`
  2. **Phoneme & BERT feature extraction** – Uses `chinese-roberta-wwm-ext-large` and `chinese-hubert-base` pretrained models
  3. **SoVITS Stage 1 (S1) training** – BERT-based duration/text encoder
  4. **SoVITS Stage 2 (S2) training** – Acoustic model with `s2G2333k.pth` / `s2D2333k.pth` pretrained weights
  5. **GPT stage training** – Language model for prosody and style
- **Output weights** written to `/opt/gpt-sovits/custom_weights/`
- **Service restart** – After training, `gpt-sovits-backend` and `raphael-tts` systemd units are restarted with the new weights, then the playbook waits for port **9880** to open (120 s timeout).

### Memory Contention Strategy

The Orin Nano uses **unified memory** (shared between CPU and GPU). Before training, the playbook stops `raphael-tts` and `gpt-sovits-backend` to free RAM. On `z170n`, the `run_training.sh` wrapper pauses `llama-server` to avoid VRAM OOM (out-of-memory) on the 11 GB GTX 1080 Ti.

---

## 3. How It Is Deployed and Wired Together

### Ansible Playbooks (from `homelab-iac`)

| Playbook | Target | Purpose |
|---|---|---|
| `deploy_raphael_train_z170n.yml` | `z170n` | Full Piper pipeline setup |
| `mine-sage-dataset.yml` | `orin-nano` | Dataset mining & alignment |
| `finetune-gpt-sovits.yml` | `orin-nano` | GPT-SoVITS fine-tuning |

### Deployment Flow – Piper (`z170n`)

1. **`apt`** installs system build tools and audio libraries.
2. **Directory structure** created under `/opt/raphael-train/` (owned by `maynard`).
3. **Raw dataset** (`raw_dataset.zip`) copied from `ai-master` to `z170n`.
4. **Piper repo** cloned from `github.com/rhasspy/piper` (`master` branch).
5. **Virtualenv** created; ML/audio packages installed via `pip`.
6. **piper-train** installed editable; `monotonic_align` Cython extension compiled.
7. **Base checkpoint** downloaded from Hugging Face (`amy_medium.ckpt`).
8. **`run_training.sh`** deployed – orchestrates training with `llama-server` pause/resume.

### Deployment Flow – GPT-SoVITS (`orin-nano`)

1. **Dataset mining** playbook copies `mine_and_align_sage.py` and runs it to produce isolated vocal stems in `/opt/raphael-tts-dataset/isolated/`.
2. **Fine-tuning playbook** stops inference services (`raphael-tts`, `gpt-sovits-backend`) via `systemd`.
3. **`run_sage_finetune.py`** copied to `/opt/raphael-tts

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 01:02 PM EST.*
