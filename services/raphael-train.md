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

## 2. What Each Service/Component Does

### Piper Training Pipeline (`z170n`)

The `deploy_raphael_train_z170n.yml` playbook installs system dependencies (ffmpeg, espeak-ng, libsndfile, build-essential), clones the `rhasspy/piper` repo, and creates a Python virtualenv with the full ML/audio stack: PyTorch Lightning, librosa, demucs, faster-whisper, speechbrain, and onnxruntime. It then installs `piper-train` in editable mode and compiles the `monotonic_align` Cython extension. A base `en_US-amy-medium` checkpoint is downloaded from HuggingFace for transfer learning.

A `run_training.sh` wrapper script is deployed that **pauses `llama-server`** during training to free GPU VRAM, then resumes it afterward—preventing OOM contention on the GTX 1080 Ti.

### GPT-SoVITS v2 Fine-Tuning (`orin-nano`)

The `finetune-gpt-sovits.yml` playbook handles the full GPT-SoVITS v2 training cycle:

- **Stops inference services** (`raphael-tts`, `gpt-sovits-backend`) to free the Orin Nano's unified memory.
- **Copies and runs** `run_sage_finetune.py`, which executes a five-stage pipeline:
  1. **Audio prep** – ffmpeg highpass/resample of UVR-isolated vocal stems to 32 kHz mono PCM.
  2. **Phoneme & BERT feature extraction** – using Chinese RoBERTa and HuBERT pretrained models.
  3. **SoVITS (s2) fine-tuning** – FP32 training from pretrained `s2G2333k`/`s2D2333k` checkpoints.
  4. **GPT (s1) fine-tuning** – autoregressive model training from `s1bert25hz` checkpoint.
  5. **Weight export** – final weights written to `/opt/gpt-sovits/custom_weights/`.
- **Restarts inference services** and waits for port **9880** to open (GPT-SoVITS backend).

### Dataset Mining & Curation

The `mine-sage-dataset.yml` playbook deploys `mine_and_align_sage.py` to `orin-nano`, which autonomously mines and strictly aligns "Great Sage" character clips. The `curate-raphael-refs.yml` playbook streams WAV datasets from `worker-01` and reference clips from `z170n` to `orin-nano` via `scp -3` (three-hop transfer through the control node).

---

## 3. How It Is Deployed and Wired Together

### Ansible Playbook Flow

| Playbook | Target | Key Action |
|---|---|---|
| `deploy_raphael_train_z170n.yml` | `z170n` | Full Piper env setup |
| `mine-sage-dataset.yml` | `orin-nano` | Dataset mining & alignment |
| `curate-raphael-refs.yml` | `orin-nano` | Stream WAVs from `worker-01`/`z170n` |
| `finetune-gpt-sovits.yml` | `orin-nano` | GPT-SoVITS v2 training cycle |

### Data Flow

1. **Raw dataset** (`raw_dataset.zip`) is copied from `ai-master` to `z170n` for Piper training.
2. **WAV clips** are streamed from `worker-01` (`/opt/raphael-tts/dataset/wavs/`) to `orin-nano` (`/opt/raphael-tts-dataset/raw/`) via `scp -3`.
3. **UVR-isolated stems** in `/opt/raphael-tts-dataset/isolated/` are consumed by `run_sage_finetune.py` for GPT-SoVITS training.
4. **Fine-tuned weights** land in `/opt/gpt-sovits/custom_weights/` and are picked up by the restarted `gpt-sovits-backend` service on port **9880**.

### GPU Memory Coordination

- On `z170n`: `run_training.sh` stops `llama-server` before Piper training, restarts it after.
- On `orin-nano`: `finetune-gpt-sovits.yml` explicitly stops `raphael-tts` and `gpt-sovits-backend` systemd units, runs training asynchronously (1800s timeout, 15s poll), then restarts both services and waits for port 9880.

### Key Ports & Services

- **Port 9880** – GPT-SoVITS backend inference endpoint on `orin-nano` (post-training health check).
- **Systemd units**: `raphael-tts`, `gpt-sovits-backend` (orin-nano); `llama-server` (z170n).

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 03:16 AM EST.*
