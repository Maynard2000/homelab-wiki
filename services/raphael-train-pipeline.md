# Raphael Train & Nightly TTS Training Pipeline

## Overview

The Raphael TTS pipeline trains a custom text-to-speech model to replicate the voice of the "Great Sage" character. It runs primarily on **orin-nano** using **GPT-SoVITS v2** as the core engine, with an optional **Piper-based** training path on **z170n** (GTX 1080 Ti). An autonomous nightly optimizer incrementally improves voice quality by evaluating output against benchmark prompts, comparing MFCC profiles, and retraining on verified clips.

---

## 1. What Is Installed & Configured

| Component | Host | Path |
|---------|------|------|
| GPT-SoVITS v2 repo | `orin-nano` | `/opt/gpt-sovits/repo` |
| GPT-SoVITS venv | `orin-nano` | `/opt/gpt-sovits/venv` |
| Custom weights | `orin-nano` | `/opt/gpt-sovits/custom_weights` |
| Weight backups | `orin-nano` | `/opt/gpt-sovits/custom_weights/backup_prev` |
| Raphael TTS dataset | `orin-nano` | `/opt/raphael-tts-dataset` |
| Dataset venv | `orin-nano` | `/opt/raphael-tts-dataset/venv` |
| Isolated vocal clips | `orin-nano` | `/opt/raphael-tts-dataset/isolated` |
| Training wavs & logs | `orin-nano` | `/opt/raphael-tts-dataset/train_sage` |
| Nightly eval dir | `orin-nano` | `/opt/raphael-tts-dataset/nightly_eval` |
| Autonomous optimizer | `orin-nano` | `/opt/raphael-tts-dataset/train_sage/autonomous_voice_optimizer.py` |
| Nightly trainer script | `orin-nano` | `nightly_tts_trainer.py` |
| Fine-tune runner | `orin-nano` | `run_sage_finetune.py` |
| Piper training pipeline | `z170n` | `/opt/raphael-train` |
| Piper venv | `z170n` | `/opt/raphael-train/.venv` |
| Piper base checkpoint | `z170n` | `/opt/raphael-train/base_ckpt/amy_medium.ckpt` |
| systemd: `raphael-tts` | `orin-nano` | — |

---

## 2. What Each Service Does

### GPT-SoVITS v2 (Primary Engine — orin-nano)

GPT-SoVITS v2 is a few-shot voice cloning TTS system. It takes a short reference audio clip and a text prompt, then synthesizes speech matching the reference speaker's timbre and cadence. On orin-nano it serves inference on **port 9880** (HTTP) and hosts the training pipeline for fine-tuning custom weights.

### Nightly TTS Trainer (`nightly_tts_trainer.py`)

This script runs the full nightly improvement loop:

- **Trim & prepare** isolated vocal clips via ffmpeg (highpass 80 Hz, silence removal, resample to 32 kHz mono PCM).
- **Evaluate** the current model by synthesizing three benchmark prompts against `127.0.0.1:9880`, then comparing MFCC profiles (20 coefficients, mean + std, L2-normalized) of candidate output vs. reference clips.
- **Score** cosine similarity between MFCC vectors; if quality drops below threshold, trigger retraining.
- **Retrain** using the verified clip set (8 clips with known-correct transcripts), writing new weights to `/opt/gpt-sovits/custom_weights` with previous weights backed up to `backup_prev/`.
- **Log** state and history to `nightly_eval/state.json` and `nightly_eval/history.jsonl`.

### Fine-Tune Runner (`run_sage_finetune.py`)

A five-step pipeline that:

1. Extracts phonemes & BERT features from prepared wavs
2. Trains the S2 (semantic-to-acoustic) model using pretrained checkpoints (`s2G2333k.pth`, `s2D2333k.pth`)
3. Trains the S1 (text-to-semantic) model using `s1bert25hz-5kh-longer` checkpoint
4. Exports final weights to `/opt/gpt-sovits/custom_weights`
5. Uses `chinese-roberta-wwm-ext-large` for BERT and `chinese-hubert-base` for HuBERT feature extraction

### Dataset Miner (`mine-sage-dataset.yml`)

An Ansible playbook that deploys `mine_and_align_sage.py` to orin-nano and runs it. This script mines additional Great Sage voice clips from source media, applies strict transcript alignment, and populates the isolated vocal clips directory.

### Piper Training Pipeline (z170n)

Deployed via `deploy_raphael_train_z170n.yml`, this provides an alternative TTS path on the GTX 1080 Ti:

- Clones the `rhasspy/piper` repository
- Installs a full ML/audio stack (PyTorch Lightning, demucs, faster-whisper, speechbrain, librosa, onnxruntime)
- Downloads the `en_US-amy-medium` base checkpoint for transfer learning
- Builds the `monotonic_align` Cython extension required by Piper's VITS architecture
- Includes a `run_training.sh` wrapper that pauses `llama-server` during training to free GPU memory

---

## 3. How It's Deployed & Wired Together

### Data Flow

```
Source media → mine_and_align_sage.py → isolated/ clips
                                            ↓
                              run_sage_finetune.py (5-step train)
                                            ↓
                              custom_weights/ (deployed to inference)
                                            ↓
                    orin-nano:9880 (GPT-SoVITS inference API)
                                            ↓
                    ai-master sends TTS requests → Kokoro-82M on orin-nano:8880
                                            ↓
                              DSP post-processing (raphael_dsp.json)
```

### Ports & Endpoints

- **`orin-nano:9880`** — GPT-SoVITS v2 inference API (used by nightly trainer for evaluation)
- **`orin-nano:8880`** — Kokoro-82M speech synthesis endpoint (production TTS for ai-master responses)
- **`orin-nano:8002`** — Qdrant vector DB (RAG, not TTS but co-located)

### Deployment Mechanisms

- **Ansible playbooks** (`mine-sage-dataset.yml`, `deploy_raphael_train_z170n.yml`) handle initial setup and dataset mining
- **systemd unit** `raphael-tts` on orin-nano manages the GPT-SoVITS inference service lifecycle
- **Nightly cron/scheduler** invokes `nightly_tts_trainer.py` which orchestrates the full evaluate → retrain → deploy loop autonomously
- **GPU coordination**: On z170n, `run_training.sh` detects and pauses `llama-server` before training begins, resuming afterward to avoid VRAM contention

### Key Python Environments

- `/opt/gpt-sovits/venv/bin/python3` — GPT-SoVITS training and inference
- `/opt/raphael-tts-dataset/venv/bin/python3` — Dataset processing, MFCC analysis, evaluation
- `/opt/raphael-train/.venv/bin/python3` — Piper training on z170n

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 08:53 PM EST.*
