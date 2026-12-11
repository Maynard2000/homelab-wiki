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
| `worker-01` | — | Dataset WAV source & curation |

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

## 2. What Each Service / Component Does

### Piper Training Pipeline (`z170n`)

The `deploy_raphael_train_z170n.yml` playbook installs system-level audio and build dependencies (`ffmpeg`, `espeak-ng`, `libsndfile1`, `python3-venv`, `build-essential`, etc.), then creates an isolated virtualenv at `/opt/raphael-train/.venv/` with the full ML/audio stack: `numpy`, `scipy`, `soundfile`, `librosa`, `demucs`, `speechbrain`, `faster-whisper`, `pytorch-lightning`, and `onnxruntime`. It clones the [Piper repository](https://github.com/rhasspy/piper.git) at `master`, installs `piper-train` in editable mode (`--no-deps`), and compiles the `monotonic_align` Cython extension. A base `en_US-amy-medium` checkpoint is downloaded from HuggingFace for transfer learning. A background runner script (`run_training.sh`) is deployed that pauses `llama-server` during training to free GPU VRAM, then restores it afterward.

### GPT-SoVITS v2 Fine-Tuning (`orin-nano`)

The `finetune-gpt-sovits.yml` playbook stops the `raphael-tts` and `gpt-sovits-backend` systemd services to free the Orin Nano's unified memory. It copies `run_sage_finetune.py` into the training directory and executes a five-stage pipeline:

- **Stage 1** – Extracts phonemes and BERT features from UVR-isolated vocal stems using the Chinese RoBERTa and HuBERT pretrained models.
- **Stage 2** – Prepares SoVITS training data (text-to-mel alignment).
- **Stage 3** – Fine-tunes the SoVITS (s2) model in FP32 using `s2G2333k.pth` and `s2D2333k.pth` pretrained weights.
- **Stage 4** – Fine-tunes the GPT (s1) language model using `s1bert25hz-5kh-longer` checkpoint.
- **Stage 5** – Exports final weights to `/opt/gpt-sovits/custom_weights/`.

Audio preprocessing applies an 80 Hz highpass filter, resamples to 32 kHz mono, and encodes as PCM S16LE via `ffmpeg`. The playbook runs asynchronously (30-minute timeout, 15-second poll interval) and restarts both inference services afterward, waiting for port **9880** to open.

### Dataset Mining & Curation (`orin-nano`)

The `mine-sage-dataset.yml` playbook deploys `mine_and_align_sage.py` to `orin-nano` and runs it against the dataset virtualenv. This script autonomously mines and strictly aligns "Great Sage" character voice clips from source media, producing the isolated vocal stems in `/opt/raphael-tts-dataset/isolated/`.

### Dataset Streaming (`curate-raphael-refs.yml`)

This playbook handles cross-node data movement:

- Streams WAV dataset files from `worker-01` (`/opt/raphael-tts/dataset/wavs/`) to `orin-nano` via `scp -3` (three-way relay through the control node).
- Streams a reference clip (`raphael_ref_predator`) from `z170n` to `orin-nano` for voice quality comparison.

---

## 3. How It Is Deployed and Wired Together

### Ansible Playbook Flow

| Playbook | Target | Purpose |
|---|---|---|
| `deploy_raphael_train_z170n.yml` | `z170n` | Full Piper pipeline setup |
| `finetune-gpt-sovits.yml` | `orin-nano` | GPT-SoVITS v2 training |
| `mine-sage-dataset.yml` | `orin-nano` | Dataset mining & alignment |
| `curate-raphael-refs.yml` | `orin-nano` | Cross-node dataset streaming |

### Data Flow

1. **Source audio** originates on `worker-01` and `z170n`.
2. **`curate-raphael-refs.yml`** relays WAVs and reference clips to `orin-nano` via `scp -3`.
3. **`mine-sage-dataset.yml`** processes raw audio into isolated vocal stems on `orin-nano`.
4. **`finetune-gpt-sovits.yml`** trains the model using those stems, outputting weights to `/opt/gpt-sovits/custom_weights/`.
5. **Inference services** (`raphael-tts`, `gpt-sovits-backend`) restart with new weights and serve on port **9880**.

### GPU Memory Coordination

Both training tracks employ service-stopping strategies to avoid VRAM contention:

- **`z170n`**: `run_training.sh` pauses `llama-server` before training begins, resumes it after completion.
- **`orin-nano`**: `finetune-gpt-sovits.yml` explicitly stops `raphael-tts` and `gpt-sovits-backend` systemd units, then restarts them post-training.

### Key Ports & Services

- **Port 9880** – GPT-SoVITS backend inference endpoint on `orin

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 08:42 PM EST.*
