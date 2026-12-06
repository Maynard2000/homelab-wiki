# Raphael Train & Nightly TTS Training Pipeline

## Overview

The Raphael Train & Nightly TTS Training Pipeline is a multi-stage voice cloning and fine-tuning system that trains a custom text-to-speech model to replicate the voice of the "Great Sage" character (from *So I'm a Spider, So What?*). The pipeline runs primarily on the **orin-nano** (NVIDIA Jetson Orin Nano) and optionally on **z170n** (GTX 1080 Ti) for Piper-based training. It uses **GPT-SoVITS v2** as the core TTS engine, with an autonomous nightly optimizer that incrementally improves voice quality by evaluating output against benchmark prompts and retraining on verified clips.

---

## 1. What Is Installed & Configured

| Component | Host | Path | Purpose |
|-----------|------|------|---------|
| GPT-SoVITS v2 repo | orin-nano | `/opt/gpt-sovits/repo` | Core TTS model & inference engine |
| GPT-SoVITS venv | orin-nano | `/opt/gpt-sovits/venv` | Python virtualenv for training/inference |
| Custom weights | orin-nano | `/opt/gpt-sovits/custom_weights` | Trained model checkpoints (S1 & S2) |
| Raphael TTS dataset | orin-nano | `/opt/raphael-tts-dataset` | Isolated vocal clips, training wavs, eval artifacts |
| Dataset venv | orin-nano | `/opt/raphael-tts-dataset/venv` | Separate venv for dataset mining/alignment |
| Nightly eval dir | orin-nano | `/opt/raphael-tts-dataset/nightly_eval` | Benchmark outputs, state tracking, history |
| Autonomous voice optimizer | orin-nano | `/opt/raphael-tts-dataset/train_sage/autonomous_voice_optimizer.py` | Nightly retrain orchestrator |
| Piper training pipeline | z170n | `/opt/raphael-train` | Alternative Piper-based voice training |
| Piper venv | z170n | `/opt/raphael-train/.venv` | ML/audio stack for Piper |
| systemd: `raphael-tts` | orin-nano | — | Raphael TTS inference service |
| systemd: `gpt-sovits-backend` | orin-nano | — | GPT-SoVITS inference backend |

---

## 2. What Each Service/Component Does

### GPT-SoVITS v2 (Primary Engine)

GPT-SoVITS is a two-stage voice cloning architecture:

- **Stage 1 (S1):** A BERT-based semantic model that converts text into intermediate representations. Uses `chinese-roberta-wwm-ext-large` for BERT features and `chinese-hubert-base` for HuBERT audio features.
- **Stage 2 (S2):** A VITS-based generative model that synthesizes the final waveform from S1's output, conditioned on a reference audio clip.

The trained model produces speech in the cloned voice when given new text plus a reference audio sample.

### Dataset Mining & Alignment (`mine_and_align_sage.py`)

Deployed via the `mine-sage-dataset.yml` Ansible playbook, this script runs on orin-nano using the dataset venv (`/opt/raphael-tts-dataset/venv/bin/python`). It extracts isolated vocal clips from source audio, aligns them against known transcripts, and populates the `/opt/raphael-tts-dataset/isolated` directory with labeled clips ready for training.

### Fine-Tuning Script (`run_sage_finetune.py`)

This is the initial full fine-tune orchestrator. It:

1. Converts isolated vocal clips (e.g., `raphael_0008_(Vocals)_UVR-MDX-NET-Inst_HQ_3.wav`) into normalized 32 kHz mono WAVs via `ffmpeg` (highpass at 80 Hz, PCM s16le).
2. Builds a `train.list` file mapping each clip to its transcript text.
3. Runs a five-step pipeline: phoneme/BERT feature extraction → S1 training → S2 training → weight export → inference config update.
4. Uses pretrained GPT-SoVITS v2 checkpoints (`s2G2333k.pth`, `s2D2333k.pth`, `s1bert25hz-5kh-longer-epoch=12-step=369668.ckpt`) as starting points for transfer learning.

### Nightly TTS Trainer (`nightly_tts_trainer.py`)

The deprecated original trainer. It performed incremental retraining by:

- Loading the latest S1/S2 checkpoints from `/opt/gpt-sovits/custom_weights` (sorted by modification time).
- Writing updated training configs (`s1_raphael.yaml`, `s2_raphael.json`) with incremented epoch counts, batch size 2, fp16 disabled, and GPU 0 only.
- Running training steps, then restarting `gpt-sovits-backend` and writing a new `tts_infer.yaml` pointing at the latest weights.

This has been replaced by the autonomous optimizer.

### Autonomous Voice Optimizer (`autonomous_voice_optimizer.py`)

Deployed via `nightly-tts-train.yml`, this is the current nightly orchestrator. It evaluates model output quality against three benchmark prompts (e.g., *"Notice, power distribution across all cluster nodes is stable."*), computes MFCC profiles using `librosa` for similarity scoring, and decides whether to retrain. It tracks state in `/opt/raphael-tts-dataset/nightly_eval/state.json` and appends results to `history.jsonl`.

### Piper Training Pipeline (z170n)

An alternative voice training path on the GTX 1080 Ti. Deployed via `deploy_raphael_train_z170n.yml`, it clones the `rhasspy/piper` repo, installs a full ML/audio stack (PyTorch Lightning, Demucs, SpeechBrain, faster-whisper, ONNX Runtime), downloads a base `en_US-amy-medium` checkpoint for transfer learning, and includes a `run_training.sh` wrapper that pauses `llama-server` during training to free GPU memory.

---

## 3. How It Is Deployed & Wired Together

### Ansible Playbooks

| Playbook | Target | Action |
|----------|--------|--------|
| `finetune-gpt-sovits.yml` | orin-nano | Stops `raphael-tts` and `gpt-sovits-backend` services to free unified memory, ensures training directory exists, then runs fine-tuning |
| `nightly-tts-train.yml` | orin-nano | Removes deprecated `nightly_tts_trainer.py`, deploys `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/` |
| `mine-sage-dataset.yml` | orin-nano | Copies and executes `mine_and_align_sage.py` using the dataset venv |
| `deploy_raphael_train_z170n.yml` | z170n | Full Piper pipeline setup: apt deps, git clone, venv, pip install, base checkpoint download, training wrapper |

### Data Flow

```
Source Audio → mine_and_align_sage.py → /opt/raphael-tts-dataset/isolated/
                                              ↓
                              run_sage_finetune.py (ffmpeg normalize → train.list)
                                              ↓
                    S1 BERT features → S1 training → S2 training → custom_weights/
                                              ↓
              autonomous_voice_optimizer.py (nightly eval → incremental retrain)
                                              ↓
                    gpt-sovits-backend (port 9880) ← raphael-tts (inference service)
```

### Key Ports & Services

- **Port 9880** on `127.0.0.1` (orin-nano): GPT-SoVITS inference backend. The nightly optimizer sends HTTP requests here with benchmark text and reference audio to generate candidate WAVs for quality evaluation.
- **`raphael-tts`** and **`gpt-sovits-backend`** systemd units are stopped during training to free the Jetson Orin Nano's unified memory, then restarted after training completes (with a 15-second sleep to allow initialization).

### Training Configuration Details

Both S1 and S2 training use batch size 2, fp16 disabled (`fp16_run: False`, `precision: 32-true`), single GPU (`gpu_numbers: "0"`), and save weights every epoch. The experiment name is `raphael_sage`, with logs under `/opt/raphael-tts-dataset/train_sage/logs/raphael_sage/`. Weights are stored in `/opt/gpt-sovits/custom_weights` with previous versions backed up to `backup_prev/`.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 15:41 UTC.*
