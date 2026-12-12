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

Piper is a fast, local neural TTS engine. The training pipeline here performs **transfer learning**: it takes a pre-trained `en_US-amy-medium` checkpoint and retrains it on custom voice samples so the output sounds like the Great Sage character rather than the default Amy voice.

- **System dependencies** installed via `apt`: `ffmpeg`, `espeak-ng` (phonemizer), `libsndfile1`, `python3-venv`, `build-essential`, and others.
- **Python virtualenv** at `/opt/raphael-train/.venv/` isolates the ML stack: `numpy`, `scipy`, `librosa`, `soundfile`, `demucs` (source separation), `speechbrain`, `faster-whisper`, `pytorch-lightning`, and `onnxruntime`.
- **Piper source** is cloned from `github.com/rhasspy/piper` (branch `master`) into `/opt/raphael-train/piper/`. The `piper-train` package is installed with `--no-deps` and a custom Cython extension (`monotonic_align`) is compiled via `build_monotonic_align.sh`.
- **Base checkpoint** (`amy_medium.ckpt`) is downloaded from Hugging Face (`rhasspy/piper-checkpoints`) into `/opt/raphael-train/base_ckpt/`.
- **GPU coordination**: A `run_training.sh` wrapper script pauses `llama-server` during training to prevent VRAM contention on the GTX 1080 Ti, then resumes it afterward.

### GPT-SoVITS v2 Fine-Tuning (`orin-nano`)

GPT-SoVITS is a higher-fidelity TTS system that combines a GPT-style language model with a SoVITS (softVC + VITS) voice conversion model. The pipeline fine-tunes both stages on a curated set of Great Sage voice clips.

- **Dataset mining** (`mine-sage-dataset.yml`): An Ansible playbook deploys `mine_and_align_sage.py` to `orin-nano`, which autonomously extracts and aligns Great Sage voice clips from source media.
- **UVR isolation**: Vocal stems are separated using UVR-MDX-NET-Inst_HQ_3, stored in `/opt/raphael-tts-dataset/isolated/`.
- **Fine-tuning script** (`run_sage_finetune.py`): A 5-stage pipeline that:
  1. **Prepares clips** — copies 8 verified Great Sage clips, applies highpass filtering (80 Hz), resamples to 32 kHz mono PCM, and writes a `train.list` manifest.
  2. **Extracts phonemes & BERT features** — runs GPT-SoVITS's data preparation using `chinese-roberta-wwm-ext-large` (BERT) and `chinese-hubert-base` models.
  3. **Fine-tunes SoVITS (S2)** — trains the voice conversion module using pretrained `s2G2333k.pth` / `s2D2333k.pth` weights in FP32 mode.
  4. **Fine-tunes GPT (S1)** — trains the text-to-semantic-token model using `s1bert25hz-5kh-longer` pretrained checkpoint.
  5. **Exports weights** — copies final model weights to `/opt/gpt-sovits/custom_weights/`.

### Inference Services (Restarted Post-Training)

After fine-tuning completes, two systemd services are restarted on `orin-nano`:

- **`gpt-sovits-backend`** — serves the TTS model on port **9880** (localhost).
- **`raphael-tts`** — the higher-level TTS service that wraps the backend for the Raphael assistant.

The playbook waits up to 120 seconds for port 9880 to open before declaring success.

---

## 3. How It Is Deployed and Wired Together

### Ansible Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy_raphael_train_z170n.yml` | `z170n` | Full Piper pipeline setup |
| `mine-sage-dataset.yml` | `orin-nano` | Dataset mining & alignment |
| `finetune-gpt-sovits.yml` | `orin-nano` | GPT-SoVITS fine-tuning |

### Deployment Flow

1. **`z170n` (Piper)**: The playbook installs system packages, creates the directory tree, copies a raw dataset zip from `ai-master`, clones the Piper repo, builds the virtualenv with the full ML/audio stack, compiles the Cython `monotonic_align` extension, downloads the base checkpoint, and deploys `run_training.sh` (which pauses `llama-server` during training).

2. **`orin-nano` (GPT-SoVITS)**: The mining playbook deploys and runs `mine_and_align_sage.py` to extract and align voice clips. The fine-tuning playbook then:
   - **Stops** `raphael-tts` and `gpt-sovits-backend` to free the Orin Nano's unified memory.
   - Copies `run_sage_finetune.py` to the training directory.
   - Runs the 5-stage fine-tuning script asynchronously (up to 1800s, polling every 15s

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 11:47 AM EST.*
