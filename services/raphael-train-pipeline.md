# Raphael Train & Nightly TTS Training Pipeline

## Overview

The Raphael Train & Nightly TTS Training Pipeline is a multi-stage voice cloning and fine-tuning system that trains a custom text-to-speech model to replicate the voice of the "Great Sage" character. The pipeline runs primarily on **orin-nano** (NVIDIA Jetson Orin Nano) and optionally on **z170n** (GTX 1080 Ti) for Piper-based training. It uses **GPT-SoVITS v2** as the core TTS engine, with an autonomous nightly optimizer that incrementally improves voice quality by evaluating output against benchmark prompts and retraining on verified clips.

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

### Dataset Mining & Alignment

The `mine_and_align_sage.py` script (deployed via the `mine-sage-dataset.yml` playbook) extracts isolated vocal clips from source audio and aligns them with transcripts. It uses a dedicated venv at `/opt/raphael-tts-dataset/venv` to keep audio-processing dependencies separate from the training stack.

### Nightly Voice Optimizer

The `autonomous_voice_optimizer.py` (replacing the deprecated `nightly_tts_trainer.py`) orchestrates a nightly loop:

1. **Evaluate** — Synthesizes three benchmark prompts via the running inference backend on port `9880`, then computes MFCC profiles (20 coefficients, mean + std, L2-normalized) to compare output quality against a reference clip.
2. **Decide** — Reads `state.json` and appends to `history.jsonl` in `/opt/raphael-tts-dataset/nightly_eval/` to track whether quality improved or regressed.
3. **Retrain** — If warranted, runs additional S1 and S2 training epochs on the eight verified Great Sage clips (IDs `0008`, `0009`, `0021`, `0026`, `0038`, `0113`, `0134`, `0161`), each with a known transcript.

### Piper Pipeline (z170n)

An alternative path using the [Piper](https://github.com/rhasspy/piper) TTS engine. The `deploy_raphael_train_z170n.yml` playbook installs system dependencies (`ffmpeg`, `espeak-ng`, `libsndfile1`), clones the Piper repo, builds the `monotonic_align` Cython extension, and downloads a base `en_US-amy-medium` checkpoint from HuggingFace for transfer learning. A wrapper script (`run_training.sh`) pauses `llama-server` during training to free GPU memory.

---

## 3. How It Is Deployed & Wired Together

### Ansible Playbooks

| Playbook | Target | Role |
|----------|--------|------|
| `finetune-gpt-sovits.yml` | orin-nano | Stops inference services, ensures training dirs exist, runs fine-tuning |
| `nightly-tts-train.yml` | orin-nano | Removes deprecated trainer, deploys `autonomous_voice_optimizer.py` |
| `mine-sage-dataset.yml` | orin-nano | Copies and executes `mine_and_align_sage.py` |
| `deploy_raphael_train_z170n.yml` | z170n | Full Piper pipeline setup (deps, venv, checkpoint, wrapper) |

### Training Data Flow (orin-nano)

```
Source audio → mine_and_align_sage.py → /opt/raphael-tts-dataset/isolated/
                                              ↓
                              ffmpeg trim (highpass 80Hz, 32kHz mono PCM)
                                              ↓
                              /opt/raphael-tts-dataset/train_sage/wavs/
                                              ↓
                    [1/5] Phoneme & BERT feature extraction (S1 prep)
                    [2/5] S1 training → logs_s1/ → weights: raphael_sage-e*.ckpt
                    [3/5] S2 training → logs_s2/ → weights: raphael_sage_e*.pth
                    [4/5] Write tts_infer.yaml pointing to latest S1+S2
                    [5/5] Restart gpt-sovits-backend
```

### Key Configuration Details

- **S1 training:** `batch_size=2`, `precision=32-true`, saves every epoch, uses pretrained `s1bert25hz-5kh-longer` checkpoint.
- **S2 training:** `batch_size=2`, `fp16_run=False`, `gpu_numbers=0`, uses pretrained `s2G2333k.pth` / `s2D2333k.pth`.
- **Inference config** (`tts_infer.yaml`): Points to latest S1 `.ckpt` and S2 `.pth` by modification time, version `v2`, device `cuda`, `is_half=False`.
- **Inference port:** `9880` (localhost), used by the evaluator to synthesize benchmark prompts.
- **Memory management:** The `finetune-gpt-sovits.yml` playbook explicitly stops both `raphael-tts` and `gpt-sovits-backend` systemd units before training to free the Orin Nano's unified memory.

### State & History Tracking

| File | Location | Purpose |
|------|----------|---------|
| `state.json` | `/opt/raphael-tts-dataset/nightly_eval/` | Current model state (epoch count, quality score) |
| `history.jsonl` | `/opt/raphael-tts-dataset/nightly_eval/` | Append-only log of nightly eval results |
| `backup_prev/` | `/opt/gpt-sovits/custom_weights/` | Previous weights before overwrite |

The system is fully automated: each night the optimizer evaluates, decides, trains incrementally, and restarts inference — all without manual intervention.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 01:26 AM EST.*
