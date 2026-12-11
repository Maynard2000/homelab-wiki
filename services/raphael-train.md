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

The Piper track fine-tunes a pre-trained `en_US-amy-medium` voice model using transfer learning on a custom dataset. The Ansible playbook `deploy_raphael_train_z170n.yml` handles the full setup:

- **System dependencies**: Installs `ffmpeg`, `espeak-ng`, `libsndfile1`, `python3-venv`, `build-essential`, and other audio/build tooling via `apt`.
- **Python virtualenv**: Creates `/opt/raphael-train/.venv/` with a full ML stack — `numpy`, `scipy`, `librosa`, `demucs`, `speechbrain`, `faster-whisper`, `pytorch-lightning`, `onnxruntime`.
- **Piper source**: Clones `https://github.com/rhasspy/piper.git` (branch `master`) into `/opt/raphael-train/piper/`. Installs `piper-train` in editable mode (`--no-deps`) and builds the `monotonic_align` Cython extension (`core.so`) required for VITS-based alignment.
- **Base checkpoint**: Downloads `amy_medium.ckpt` (epoch 1999, step 164000) from Hugging Face as the starting point for transfer learning.
- **GPU-aware runner**: Deploys `run_training.sh`, a wrapper script that pauses `llama-server` during training to prevent GPU memory contention on the shared GTX 1080 Ti.

### GPT-SoVITS v2 Fine-Tuning (`orin-nano`)

The GPT-SoVITS track produces a custom voice model for the "Great Sage" character using eight verified dialogue clips. The playbook `finetune-gpt-sovits.yml` orchestrates the full cycle:

- **Memory management**: Stops `raphael-tts` and `gpt-sovits-backend` systemd services before training to free the Orin Nano's unified memory.
- **Dataset preparation** (`run_sage_finetune.py`): Takes UVR-isolated vocal stems from `/opt/raphael-tts-dataset/isolated/`, applies highpass filtering at 80 Hz, resamples to 32 kHz mono PCM via `ffmpeg`, and writes a `train.list` manifest.
- **5-phase training pipeline**:
  1. Extract phonemes & BERT features (using `chinese-roberta-wwm-ext-large` and `chinese-hubert-base`)
  2. Prepare SoVITS dataset
  3. Fine-tune SoVITS model (FP32, starting from `s2G2333k.pth` / `s2D2333k.pth`)
  4. Fine-tune GPT model (starting from `s1bert25hz-5kh-longer-epoch=12-step=369668.ckpt`)
  5. Export weights to `/opt/gpt-sovits/custom_weights/`
- **Service restart**: Restarts `gpt-sovits-backend` and `raphael-tts` with fine-tuned weights, then waits for port **9880** to open (120 s timeout).

### Dataset Miner (`orin-nano`)

The `mine-sage-dataset.yml` playbook deploys `mine_and_align_sage.py` to autonomously mine and align Great Sage dialogue clips. It runs inside a dedicated virtualenv at `/opt/raphael-tts-dataset/venv/` and produces the isolated vocal stems consumed by the fine-tuning pipeline.

---

## 3. How It Is Deployed and Wired Together

### Ansible Playbook Flow

| Playbook | Target | Key Action |
|---|---|---|
| `deploy_raphael_train_z170n.yml` | `z170n` | Full Piper pipeline setup |
| `finetune-gpt-sovits.yml` | `orin-nano` | GPT-SoVITS v2 training cycle |
| `mine-sage-dataset.yml` | `orin-nano` | Dataset mining & alignment |

### Data Flow

1. **Source audio** arrives as `raw_dataset.zip` (Piper) or UVR-isolated stems (GPT-SoVITS).
2. **Preprocessing** normalizes audio (resample, filter, mono) and generates training manifests.
3. **Training** runs in isolated virtualenvs, pausing inference services to avoid OOM (out-of-memory) on shared GPU hardware.
4. **Output weights** land in `base_ckpt/` (Piper) or `custom_weights/` (GPT-SoVITS), ready for inference service restart.

### Ports & Services

- **GPT-SoVITS backend**: Listens on `127.0.0.1:9880` on `orin-nano`. The playbook waits for this port after restart.
- **Systemd units managed**: `raphael-tts`, `gpt-sovits-backend` (stopped before training, restarted after).
- **GPU contention guard**: `run_training.sh` on `z170n` pauses `llama-server` during Piper training.

### Recent Changes

- **Tool safety invariant**: Synced `TOOL SAFETY INVARIANT` with `harness_policy.MUTATING_TOOLS` to prevent unintended mutations.
- **Watchdog hardening**: 2-stage

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 05:30 AM EST.*
