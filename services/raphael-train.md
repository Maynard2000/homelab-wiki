# Raphael Train – Fine-Tuning Orchestrator

## Overview

Raphael Train is a multi-node voice-model fine-tuning pipeline that produces custom TTS (text-to-speech) voice models for the Raphael homelab assistant. It orchestrates two parallel training tracks across dedicated GPU hardware: a **Piper** voice pipeline on `z170n` (GTX 1080 Ti) and a **GPT-SoVITS v2** pipeline on `orin-nano` (Jetson Orin Nano). Both tracks are driven by Ansible playbooks from `homelab-iac`, use isolated Python virtual environments, and coordinate with running inference services to avoid GPU memory contention.

---

## 1. What Is Installed and Configured

### Hardware Targets

| Node | GPU | Role |
|------|-----|------|
| `z170n` | NVIDIA GTX 1080 Ti | Piper voice training |
| `orin-nano` | Jetson Orin Nano | GPT-SoVITS v2 fine-tuning |

### Directory Layout

| Path | Node | Purpose |
|------|------|---------|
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

- **System dependencies**: `ffmpeg`, `espeak-ng`, `libsndfile1`, `python3-venv`, `python3-dev`, `build-essential`, `git`, `curl`, `zip`, `unzip` — installed via `apt` by the deploy playbook.
- **Python virtualenv** (`.venv`): Houses the full ML/audio stack — `numpy`, `scipy`, `soundfile`, `librosa`, `demucs`, `speechbrain`, `faster-whisper`, `pytorch-lightning`, `onnxruntime`.
- **Piper repo** (`piper/`): Cloned from `https://github.com/rhasspy/piper.git` at `master`. The `piper-train` package is installed in editable mode (`--no-deps`), and the `monotonic_align` Cython extension is compiled via `build_monotonic_align.sh`.
- **Base checkpoint** (`base_ckpt/amy_medium.ckpt`): Downloaded from HuggingFace (`rhasspy/piper-checkpoints`, `en_US/amy/medium`, epoch 1999, step 164000). Used as the starting point for transfer learning.
- **Raw dataset** (`raw_dataset.zip`): Copied from the control node (`/tmp/raw_dataset.zip`) to `z170n` for training data.
- **Background runner** (`run_training.sh`): A wrapper script that **pauses `llama-server`** during training to free GPU VRAM, then resumes it afterward — preventing OOM contention on the GTX 1080 Ti.

### GPT-SoVITS v2 Pipeline (`orin-nano`)

- **Dataset mining** (`mine_and_align_sage.py`): Deployed by `mine-sage-dataset.yml`. Runs autonomously on `orin-nano` to extract and align "Great Sage" character voice clips from source audio, producing isolated vocal stems in `/opt/raphael-tts-dataset/isolated/`.
- **Fine-tuning script** (`run_sage_finetune.py`): The core training orchestrator. It executes a 5-step pipeline:
  1. **Audio prep** — Each isolated clip is processed through `ffmpeg` (highpass at 80 Hz, resampled to 32 kHz mono PCM S16LE) and written to `train_sage/wavs/`.
  2. **Training list generation** — A `train.list` file maps each WAV to its speaker ID (`raphael_sage`), language (`en`), and transcript text.
  3. **Phoneme & BERT feature extraction** — Uses pretrained models: `chinese-roberta-wwm-ext-large` (BERT), `chinese-hubert-base` (HuBERT), and `s2G2333k.pth` / `s2D2333k.pth` (SoVITS stage-2 pretrained weights).
  4. **SoVITS (stage-2) fine-tuning** — FP32 training on the Orin Nano's unified memory.
  5. **GPT (stage-1) fine-tuning** — Uses `s1bert25hz-5kh-longer-epoch=12-step=369668.ckpt` as the base.
- **Custom weights output**: Fine-tuned weights land in `/opt/gpt-sovits/custom_weights/`.
- **Inference services**: `raphael-tts` and `gpt-sovits-backend` (systemd units) serve the model on **port 9880** (localhost). These are **stopped** during training to free the Orin Nano's unified memory, then **restarted** with the new weights afterward.

---

## 3. How It Is Deployed and Wired Together

### Ansible Playbooks

| Playbook | Target | Purpose |
|----------|--------|---------|
| `deploy_raphael_train_z170n.yml` | `z170n` | Full Piper pipeline setup |
| `mine-sage-dataset.yml` | `orin-nano` | Dataset mining & alignment |
| `finetune-gpt-sovits.yml` | `orin-nano` | GPT-SoVITS v2 fine-tuning |
| `deploy_raphael_tts_alpine.yml` | Alpine nodes | TTS deployment (Loudness normalization) |

### Deployment Flow

**Piper on `z170n`:**
1. `apt` installs system deps → directory structure created under `/opt/raphael-train/`
2. `raw_dataset.zip` copied from control node → Piper repo cloned → virtualenv created with ML stack
3. `piper-train` installed editable + Cython `monotonic_align` extension built
4. Base `amy_medium.ckpt` downloaded from HuggingFace
5. `run_training.sh` deployed — pauses `llama-server` during training, resumes after

**GPT-SoVITS on `orin-nano`:**
1. `mine-sage-dataset.yml` copies `mine_and_align_sage.py` and runs it to produce isolated vocal stems
2. `finetune-gpt-sovits.yml` stops `raphael-tts` and `gpt-sovits-backend` systemd services
3. `run_sage_finetune.py` is copied and executed (async, 1800s timeout, 15s poll) with `LD_LIBRARY

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 02:43 AM EST.*
