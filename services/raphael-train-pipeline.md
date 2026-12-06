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

Deployed via the `mine-sage-dataset.yml` Ansible playbook, this script runs on orin-nano using the dedicated dataset venv (`/opt/raphael-tts-dataset/venv`). It extracts isolated vocal clips from source audio and produces strict text-to-clip alignment transcripts so the training pipeline knows exactly which words correspond to which audio segments.

### Nightly TTS Trainer (`nightly_tts_trainer.py`)

The deprecated trainer that was replaced by the autonomous optimizer. It performed the full S1→S2 training loop:

1. **Audio preparation:** Uses `ffmpeg` to highpass-filter, resample to 32 kHz mono, and silence-trim verified clips from `/opt/raphael-tts-dataset/isolated/`.
2. **S1 training:** Reads `configs/s1longer-v2.yaml`, overrides epochs, batch size (2), precision (`32-true`), and pretrained checkpoint paths, then writes `s1_raphael.yaml` and launches training.
3. **S2 training:** Reads `configs/s2.json`, overrides epochs, batch size (2), disables fp16 (`fp16_run: False`), sets `gpu_numbers: "0"`, and writes `s2_raphael.json` before launching.
4. **Inference config update:** After training, writes `configs/tts_infer.yaml` pointing to the latest S1 `.ckpt` and S2 `.pth` weights, then restarts `gpt-sovits-backend` via `systemctl`.

### Autonomous Voice Optimizer (`autonomous_voice_optimizer.py`)

The current nightly orchestrator deployed by `nightly-tts-train.yml`. It supersedes the deprecated trainer and adds an evaluation-driven feedback loop:

- **Benchmark evaluation:** Synthesizes three fixed benchmark prompts (e.g., *"Notice, power distribution across all cluster nodes is stable…"*) using the current model via HTTP on port **9880**.
- **MFCC-based scoring:** Extracts 20-dimensional MFCC profiles (mean + std, L2-normalized) from both the reference clip and each candidate output using `librosa`, then compares them to score voice similarity.
- **State tracking:** Maintains `state.json` and `history.jsonl` in `/opt/raphael-tts-dataset/nightly_eval/` to track which checkpoint performed best and whether to keep or roll back.
- **Incremental retraining:** When a new verified clip is added or quality drops, it triggers additional S1/S2 epochs using the previous best checkpoint as the pretrained starting point.

### Verified Clips

Eight specific clips are used as ground-truth training data, identified by numeric IDs (`0008`, `0009`, `0021`, `0026`, `0038`, `0113`, `0134`, `0161`), each with an exact transcript string. These are isolated vocal stems produced by UVR-MDX-NET-Inst_HQ_3 separation.

### Piper Training Pipeline (z170n)

An alternative voice training path on the GTX 1080 Ti machine. Deployed by `deploy_raphael_train_z170n.yml`, it:

- Installs system dependencies (`ffmpeg`, `espeak-ng`, `libsndfile1`, `build-essential`).
- Clones the `rhasspy/piper` repository.
- Creates a venv with the full ML stack: `pytorch-lightning`, `librosa`, `demucs`, `speechbrain`, `faster-whisper`, `onnxruntime`.
- Builds the `monotonic_align` Cython extension required by Piper's VITS implementation.
- Downloads a base `en_US-amy-medium` checkpoint from HuggingFace for transfer learning.
- Deploys a `run_training.sh` wrapper that pauses `llama-server` during training to free GPU memory.

---

## 3. How It Is Deployed & Wired Together

### Ansible Playbooks

| Playbook | Target | Action |
|----------|--------|--------|
| `finetune-gpt-sovits.yml` | orin-nano | Stops `raphael-tts` and `gpt-sovits-backend` services, ensures training directory exists, runs fine-tuning |
| `nightly-tts-train.yml` | orin-nano | Removes deprecated `nightly_tts_trainer.py`, deploys `autonomous_voice_optimizer.py` |
| `mine-sage-dataset.yml` | orin-nano | Copies and executes `mine_and_align_sage.py` for dataset extraction |
| `deploy_raphael_train_z170n.yml` | z170n | Full Piper pipeline setup: deps, repo, venv, base checkpoint, training wrapper |

### Service Lifecycle During Training

The Orin Nano uses unified memory (shared between CPU and GPU), so inference services must be stopped before training:

1. **Stop:** `systemctl stop raphael-tts gpt-sovits-backend`
2. **Train:** Run S1 then S2 epochs via the optimizer or manual script
3. **Update config:** Write new `tts_infer.yaml` pointing to latest weights
4. **Restart:** `systemctl start gpt-sovits-backend` → wait 15 seconds for model load

### Data Flow

```
Source Audio → mine_and_align_sage.py → /opt/raphael-tts-dataset/isolated/
                                              ↓
                              ffmpeg trim/resample → train_sage/wavs/
                                              ↓
                              S1 (BERT semantic) → logs/raphael_sage/logs_s1/
                                              ↓
                              S2 (VITS waveform) → logs/raphael_sage/logs_s2_v2/
                                              ↓
                              Weights → /opt/gpt-sovits/custom_weights/
                                              ↓
                              gpt-sovits-backend (port 9880) ← inference requests
                                              ↓
                              nightly_eval/ ← benchmark scoring & state tracking
```

### Key Ports & Paths

- **Inference port:** `9880` (GPT-SoVITS backend HTTP API)
- **Pretrained models:** `/opt/gpt-sovits/repo/GPT_SoVITS/pretrained_models/` (S1: `s1bert25hz-5kh-longer-epoch=12-step=369668.ckpt`, S2: `s2G2333k.pth` / `s2D2333k.pth`)
- **Experiment name:** `raphael_sage`
- **Weight backup:** `/opt/gpt-sovits/custom_weights/backup_prev/`

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 19:45 UTC.*
