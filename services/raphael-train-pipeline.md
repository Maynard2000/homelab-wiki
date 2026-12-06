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

Deployed via the `mine-sage-dataset.yml` Ansible playbook, this script runs on orin-nano using the dataset venv (`/opt/raphael-tts-dataset/venv/bin/python`). It extracts isolated vocal clips from source audio and produces strict transcript alignments, populating `/opt/raphael-tts-dataset/isolated/` with labeled wav files.

### Fine-Tuning Script (`run_sage_finetune.py`)

This is the initial one-shot training script. It:

1. Takes eight verified Great Sage clips (IDs `0008`, `0009`, `0021`, `0026`, `0038`, `0113`, `0134`, `0161`) from the isolated directory.
2. Preprocesses each clip with `ffmpeg` (highpass at 80 Hz, resample to 32 kHz mono PCM).
3. Builds a `train.list` manifest mapping each wav to its transcript.
4. Runs a five-step pipeline: phoneme/BERT feature extraction → S1 training → S2 training → weight export → inference config generation.
5. Uses pretrained GPT-SoVITS v2 base weights (`s2G2333k.pth`, `s2D2333k.pth`, `s1bert25hz-5kh-longer-epoch=12-step=369668.ckpt`) as starting points for transfer learning.

### Nightly TTS Trainer (`nightly_tts_trainer.py`)

The deprecated trainer (removed by `nightly-tts-train.yml`) performed incremental retraining. It configured S1 and S2 training with batch size 2, fp16 disabled, single GPU (`gpu_numbers: "0"`), and saved weights to `/opt/gpt-sovits/custom_weights`. After training, it wrote a new `tts_infer.yaml` pointing to the latest S1/S2 checkpoints and restarted `gpt-sovits-backend`.

### Autonomous Voice Optimizer (`autonomous_voice_optimizer.py`)

The current nightly orchestrator, deployed by `nightly-tts-train.yml`. It evaluates model output against three benchmark prompts, compares generated audio quality (using MFCC profile extraction via `librosa`), and decides whether to retrain. State is tracked in `/opt/raphael-tts-dataset/nightly_eval/state.json` with history appended to `history.jsonl`.

### Piper Training Pipeline (z170n)

An alternative path deployed via `deploy_raphael_train_z170n.yml`. It clones the Piper repo, installs a full ML stack (PyTorch Lightning, Demucs, SpeechBrain, faster-whisper, ONNX Runtime), downloads a base `en_US-amy-medium` checkpoint from HuggingFace, and runs transfer learning on the GTX 1080 Ti. A wrapper script (`run_training.sh`) pauses `llama-server` during training to free GPU memory.

---

## 3. How It Is Deployed & Wired Together

### Ansible Playbooks

| Playbook | Target | Action |
|----------|--------|--------|
| `finetune-gpt-sovits.yml` | orin-nano | Stops `raphael-tts` and `gpt-sovits-backend` services to free unified memory, ensures training directory exists, then runs fine-tuning |
| `nightly-tts-train.yml` | orin-nano | Removes deprecated `nightly_tts_trainer.py`, deploys `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/` |
| `mine-sage-dataset.yml` | orin-nano | Copies and executes `mine_and_align_sage.py` to extract/align vocal clips |
| `deploy_raphael_train_z170n.yml` | z170n | Full Piper pipeline setup: system deps, venv, repo clone, base checkpoint download, training wrapper |

### Data Flow

```
Source Audio
    │
    ▼
mine_and_align_sage.py ──► /opt/raphael-tts-dataset/isolated/
    │                              │
    │                    (8 verified clips)
    │                              │
    ▼                              ▼
run_sage_finetune.py ──► ffmpeg preprocess ──► train.list + wavs/
    │                                              │
    ▼                                              ▼
S1 Training (BERT semantic) ──────────► logs_s1/
S2 Training (VITS waveform) ──────────► logs_s2/
    │                                              │
    ▼                                              ▼
/opt/gpt-sovits/custom_weights/  ◄──── checkpoints exported
    │
    ▼
tts_infer.yaml (points to latest S1 .ckpt + S2 .pth)
    │
    ▼
gpt-sovits-backend (port 9880) ──► inference API
```

### Service Coordination

The Orin Nano uses **unified memory** shared between CPU and GPU. Training requires stopping both inference services (`raphael-tts`, `gpt-sovits-backend`) before beginning, as the Ansible playbook explicitly does. After training completes, the nightly trainer restarts `gpt-sovits-backend` with a 15-second grace period before serving. The inference backend listens on **port 9880** (localhost), accepting HTTP requests with text, reference audio path, and generation parameters (top_k=5, top_p=0.85, temperature=0.6).

### Weight Management

Trained checkpoints are stored in `/opt/gpt-sovits/custom_weights/` with a `backup_prev/` subdirectory for rollback. The nightly optimizer globs for the latest S1 (`raphael_sage-e*.ckpt`) and S2 (`raphael_sage_e*.pth`) files by modification time, writes a fresh inference config, and restarts the backend — completing the autonomous improvement loop.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 23:39 UTC.*
