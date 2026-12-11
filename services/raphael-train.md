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

Piper is a fast, local TTS engine. The pipeline on `z170n` performs **transfer learning**: it takes a pre-trained `en_US-amy-medium` checkpoint (downloaded from Hugging Face) and fine-tunes it on a custom voice dataset. The Ansible playbook `deploy_raphael_train_z170n.yml` installs system dependencies (`ffmpeg`, `espeak-ng`, `libsndfile1`), clones the Piper repo, builds the `monotonic_align` Cython extension, and sets up a full ML stack in a virtualenv (PyTorch Lightning, librosa, demucs, faster-whisper, speechbrain, onnxruntime).

A wrapper script `run_training.sh` is deployed that **pauses `llama-server`** during training to free GPU VRAM, then resumes it afterward—preventing OOM (out-of-memory) crashes on the 11 GB GTX 1080 Ti.

### GPT-SoVITS v2 Fine-Tuning (`orin-nano`)

GPT-SoVITS is a higher-fidelity voice cloning model. The `finetune-gpt-sovits.yml` playbook runs a five-stage pipeline via `run_sage_finetune.py`:

1. **Audio preparation** – UVR-isolated vocal stems are high-pass filtered, resampled to 32 kHz mono PCM, and written into a `train.list` manifest.
2. **Phoneme & BERT feature extraction** – Uses Chinese-RoBERTa and HuBERT pretrained models to extract linguistic features.
3. **SoVITS (Stage 1) training** – Fine-tunes the VITS-based acoustic model.
4. **GPT (Stage 2) training** – Fine-tunes the GPT-based prosody/pacing model.
5. **Weight export** – Final weights land in `/opt/gpt-sovits/custom_weights/`.

The playbook **stops** `raphael-tts` and `gpt-sovits-backend` systemd services before training (freeing the Orin Nano's unified memory), then **restarts** them with the new weights and waits for port `9880` to open.

### Dataset Mining (`orin-nano`)

The `mine-sage-dataset.yml` playbook deploys `mine_and_align_sage.py`, which autonomously mines and aligns "Great Sage" voice clips from source media, producing the UVR-isolated stems in `/opt/raphael-tts-dataset/isolated/` that feed the fine-tuning pipeline.

---

## 3. How It Is Deployed and Wired Together

### Ansible Playbooks (from `homelab-iac`)

| Playbook | Target | Purpose |
|---|---|---|
| `deploy_raphael_train_z170n.yml` | `z170n` | Full Piper pipeline setup |
| `finetune-gpt-sovits.yml` | `orin-nano` | GPT-SoVITS v2 training run |
| `mine-sage-dataset.yml` | `orin-nano` | Dataset mining & alignment |

### Data Flow

1. **Mining** → `mine_and_align_sage.py` produces isolated vocal stems in `/opt/raphael-tts-dataset/isolated/`.
2. **Preparation** → `run_sage_finetune.py` filters/resamples stems, builds `train.list`, extracts BERT/HuBERT features.
3. **Training** → SoVITS and GPT stages run sequentially; weights output to `/opt/gpt-sovits/custom_weights/`.
4. **Serving** → `gpt-sovits-backend` (port `9880`) and `raphael-tts` restart with new weights.

### Key Ports & Services

- **Port 9880** – GPT-SoVITS inference backend on `orin-nano` (waited on after training).
- **`raphael-tts`** – systemd unit serving TTS inference on `orin-nano`.
- **`gpt-sovits-backend`** – systemd unit hosting the GPT-SoVITS model server.
- **`llama-server`** – LLM inference on `z170n`; paused during Piper training to avoid VRAM contention.

### GPU Memory Coordination

Both nodes share GPU resources between inference and training. The orchestration ensures:
- On `z170n`: `run_training.sh` stops `llama-server` before Piper training, restarts it after.
- On `orin-nano`: Ansible stops `raphael-tts` and `gpt-sovits-backend` via `systemd` before fine-tuning, then restarts them.

This prevents OOM kills on memory-constrained devices (11 GB VRAM on `z170n`, unified memory on Orin Nano).

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **TTS** | Text-to-Speech | The core capability—converting text to natural voice audio for the Raphael assistant. |
| **UVR** | Universal Voice Remover | Isolates vocal stems from mixed audio (music + speech) to create clean training data. |
| **VRAM** | Video RAM | Dedicated GPU memory; limited on both nodes, requiring careful service coordination. |
| **OOM** | Out of Memory | Crash condition when

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 04:48 PM EST.*
