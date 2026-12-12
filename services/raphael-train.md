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

Piper is a fast, local TTS engine. The training pipeline here performs **transfer learning**: it takes a pre-trained `en_US-amy-medium` checkpoint and retrains it on custom voice clips so the output sounds like the Great Sage character rather than the default Amy voice.

- **System dependencies** installed via `apt`: `ffmpeg`, `espeak-ng` (phonemizer), `libsndfile1`, `python3-venv`, `build-essential`, `git`.
- **Python virtualenv** at `/opt/raphael-train/.venv/` contains the full ML/audio stack: `numpy`, `scipy`, `soundfile`, `librosa`, `demucs` (source separation), `speechbrain`, `faster-whisper`, `pytorch-lightning`, `onnxruntime`.
- **piper-train** is installed in editable mode (`--no-deps`) from the cloned repo, and the `monotonic_align` Cython extension is compiled via `build_monotonic_align.sh` — this is the core alignment kernel used during VITS training.
- **Base checkpoint** (`amy_medium.ckpt`) is downloaded from Hugging Face (`rhasspy/piper-checkpoints`) as the starting point for transfer learning.
- **`run_training.sh`** is a wrapper script that pauses `llama-server` (the local LLM inference service) before training begins and resumes it afterward, preventing GPU VRAM contention on the single GTX 1080 Ti.

### GPT-SoVITS v2 Fine-Tuning (`orin-nano`)

GPT-SoVITS is a higher-fidelity TTS architecture combining a GPT-style text encoder with a SoVITS (Sovits 2) voice decoder. The pipeline fine-tunes it on a curated set of Great Sage voice clips.

- **Dataset mining** (`mine-sage-dataset.yml`): An Ansible playbook deploys `mine_and_align_sage.py` to `orin-nano`, which autonomously extracts and aligns voice clips from source media.
- **UVR isolation**: Source audio is separated into vocal stems using UVR-MDX-NET-Inst_HQ_3, stored in `/opt/raphael-tts-dataset/isolated/`.
- **`run_sage_finetune.py`**: The main fine-tuning script runs a 5-step pipeline:
  1. **Audio preparation** — Each isolated clip is processed with `ffmpeg` (highpass filter at 80 Hz, resampled to 32 kHz mono PCM S16LE) and written into `train_sage/wavs/`.
  2. **Training list generation** — A `train.list` file maps each WAV to its speaker ID (`raphael_sage`), language (`en`), and transcript text.
  3. **Feature extraction** — Phonemes and BERT features are extracted using `chinese-roberta-wwm-ext-large` and `chinese-hubert-base` pretrained models.
  4. **SoVITS fine-tuning** — Stage 2 (S2) model is fine-tuned from pretrained weights (`s2G2333k.pth`, `s2D2333k.pth`) in FP32 mode (`is_half: False`).
  5. **GPT stage training** — Stage 1 (S1) BERT model is fine-tuned from `s1bert25hz-5kh-longer-epoch=12-step=369668.ckpt`.
- **Output weights** land in `/opt/gpt-sovits/custom_weights/`.

### Inference Services (Restarted Post-Training)

After fine-tuning completes, the playbook restarts two systemd services:

- **`gpt-sovits-backend`** — The inference server that loads the fine-tuned weights and serves TTS requests on **port 9880** (`127.0.0.1`).
- **`raphael-tts`** — The higher-level TTS service that wraps the backend for the Raphael assistant pipeline.

The playbook waits up to 120 seconds for port 9880 to open before declaring success.

---

## 3. How It Is Deployed and Wired Together

### Ansible Playbooks (from `homelab-iac`)

| Playbook | Target | Purpose |
|---|---|---|
| `deploy_raphael_train_z170n.yml` | `z170n` | Full Piper environment setup |
| `mine-sage-dataset.yml` | `orin-nano` | Autonomous dataset mining |
| `finetune-gpt-sovits.yml` | `orin-nano` | GPT-SoVITS fine-tuning |

### Deployment Flow

**z170n (Piper):**
1. `apt` installs system-level audio and build dependencies.
2. Directory structure is created under `/opt/raphael-train/`.
3. Raw dataset ZIP is copied from `ai-master` to `z170n`.
4. Piper repo is cloned from GitHub (`master` branch).
5. Python virtualenv is created and populated with ML/audio packages.
6. `piper-train` is installed editable; Cython `monotonic_align` extension is compiled.
7. Base checkpoint is downloaded from Hugging Face.
8. `run_training.sh` wrapper is deployed (pauses `llama-server` during training).

**orin-nano

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 08:02 AM EST.*
