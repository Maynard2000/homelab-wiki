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

Piper is a fast, local TTS engine. The pipeline on `z170n` performs **transfer learning**: it takes a pre-trained `en_US-amy-medium` checkpoint (downloaded from Hugging Face) and fine-tunes it on custom voice clips. The Ansible playbook `deploy_raphael_train_z170n.yml` handles the full setup:

- **System dependencies**: installs `ffmpeg`, `espeak-ng`, `libsndfile1`, `python3-venv`, `build-essential`, and other audio/build tooling via `apt`.
- **Python virtualenv**: creates `/opt/raphael-train/.venv/` and installs the ML stack — `numpy`, `scipy`, `soundfile`, `librosa`, `demucs`, `speechbrain`, `faster-whisper`, `pytorch-lightning`, `onnxruntime`.
- **Piper source**: clones `rhasspy/piper` at `master`, installs `piper-train` in editable mode (`--no-deps`), and compiles the `monotonic_align` Cython extension (required for VITS alignment).
- **Base checkpoint**: downloads `amy_medium.ckpt` (epoch 1999, step 164000) from Hugging Face as the starting point.
- **GPU coordination**: deploys a `run_training.sh` wrapper that pauses `llama-server` during training to prevent VRAM contention on the GTX 1080 Ti.

### GPT-SoVITS v2 Fine-Tuning (`orin-nano`)

GPT-SoVITS is a higher-fidelity TTS architecture combining a GPT-style language model with a SoVITS (Sovits 2) voice conversion module. The pipeline on `orin-nano` fine-tunes it on "Great Sage" voice clips:

- **Dataset mining** (`mine-sage-dataset.yml`): copies `mine_and_align_sage.py` to `orin-nano` and runs it to extract and align vocal clips from source media.
- **UVR isolation**: vocal stems are pre-processed with UVR-MDX-NET-Inst_HQ_3 and stored in `/opt/raphael-tts-dataset/isolated/`.
- **Fine-tuning script** (`run_sage_finetune.py`): a 5-phase pipeline that:
  1. Preprocesses clips with `ffmpeg` (highpass filter at 80 Hz, resample to 32 kHz mono PCM).
  2. Extracts phonemes and BERT features using `chinese-roberta-wwm-ext-large` and `chinese-hubert-base` pretrained models.
  3. Runs SoVITS (s2) fine-tuning with pretrained `s2G2333k.pth` / `s2D2333k.pth` checkpoints.
  4. Runs GPT (s1) fine-tuning with `s1bert25hz-5kh-longer` checkpoint.
  5. Exports final weights to `/opt/gpt-sovits/custom_weights/`.
- **Service coordination**: the playbook stops `raphael-tts` and `gpt-sovits-backend` systemd services before training (to free the Orin Nano's unified memory), then restarts them with the new weights and waits for port `9880` to open.

---

## 3. How It Is Deployed and Wired Together

### Ansible Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy_raphael_train_z170n.yml` | `z170n` | Full Piper pipeline setup |
| `finetune-gpt-sovits.yml` | `orin-nano` | GPT-SoVITS v2 training run |
| `mine-sage-dataset.yml` | `orin-nano` | Dataset mining & alignment |

### Data Flow

1. **Raw audio** arrives as `raw_dataset.zip` (copied from `ai-master` to `z170n` via Ansible).
2. On `z170n`, `demucs` and `faster-whisper` separate vocals and transcribe clips for Piper training.
3. On `orin-nano`, `mine_and_align_sage.py` extracts Great Sage clips; UVR isolates vocals into `/opt/raphael-tts-dataset/isolated/`.
4. `run_sage_finetune.py` consumes isolated stems, produces `train.list`, and runs the full GPT-SoVITS v2 training sequence.
5. Fine-tuned weights land in `/opt/gpt-sovits/custom_weights/` and are picked up by `gpt-sovits-backend` on restart.

### Ports & Services

- **`gpt-sovits-backend`**: listens on `127.0.0.1:9880` — the inference endpoint for GPT-SoVITS TTS.
- **`raphael-tts`**: the higher-level TTS service that wraps the backend.
- **`llama-server`**: LLM inference on `z170n`; paused during Piper training to avoid VRAM contention.

### Key Design Decisions

- **GPU memory isolation**: both nodes stop competing services before training. The Orin Nano uses unified memory (shared between CPU and GPU), making this especially critical.
- **FP32 training**: `is_half` is set to `

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 12:27 AM EST.*
