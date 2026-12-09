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

The main TTS inference and fine-tuning engine. It exposes an HTTP API on **port 9880** (`127.0.0.1:9880`) that accepts text + reference audio and returns synthesized speech. The nightly trainer calls this endpoint to generate candidate clips for quality evaluation.

### Nightly TTS Trainer (`nightly_tts_trainer.py`)

The autonomous quality-improvement loop. Each run:

1. **Synthesizes** benchmark prompts via the GPT-SoVITS API on port 9880.
2. **Extracts MFCC profiles** (20 coefficients, mean + std, L2-normalized) from both reference and candidate wavs using `librosa`.
3. **Compares** cosine similarity between reference and candidate embeddings.
4. **Retrains** on verified clips if quality drifts below threshold, backing up previous weights to `backup_prev/`.
5. **Logs** state to `nightly_eval/state.json` and appends to `nightly_eval/history.jsonl`.

The trainer uses **8 verified clips** (IDs 0008, 0009, 0021, 0026, 0038, 0113, 0134, 0161) with exact Great Sage dialogue transcripts, and **3 benchmark prompts** for evaluation.

### Fine-Tune Runner (`run_sage_finetune.py`)

A 5-step pipeline that prepares and trains the model:

- **Step 1**: Extracts phonemes & BERT features (Chinese RoBERTa WWM Ext Large + HuBERT Base)
- **Step 2–5**: Runs S2 (semantic-to-mel) and S1 (text-to-semantic) training stages using pretrained GPT-SoVITS v2 checkpoints (`s2G2333k.pth`, `s2D2333k.pth`, `s1bert25hz` ckpt)

Audio is preprocessed via `ffmpeg`: highpass at 80 Hz, resampled to 32 kHz mono PCM S16LE.

### Dataset Miner (`mine_and_align_sage.py`)

Deployed via the `mine-sage-dataset.yml` Ansible playbook. Mines raw audio sources, aligns transcripts to isolated vocal clips, and populates the dataset directory for training.

### Harvester (`deploy_raphael_harvester.yml`)

Deploys `harvest_dataset.py` — an incremental batch harvester that uses `ffmpeg` silence-slicing to extract clips from episode sources based on timestamp ranges defined in `sources.txt`.

### Piper Pipeline (z170n — GTX 1080 Ti)

An alternative training path deployed via `deploy_raphael_train_z170n.yml`:

- Clones the **Piper** repo (rhasspy/piper)
- Installs a full ML stack: PyTorch Lightning, SpeechBrain, faster-whisper, demucs, librosa, ONNX Runtime
- Downloads the `en_US-amy-medium` base checkpoint for transfer learning
- Builds the `monotonic_align` Cython extension
- Includes a `run_training.sh` wrapper that **pauses llama-server** during training to free GPU VRAM

---

## 3. How It's Wired Together

### Deployment Flow

```
Ansible Playbooks
├── deploy_raphael_harvester.yml  → orin-nano (harvest_dataset.py + sources.txt)
├── mine-sage-dataset.yml         → orin-nano (mine_and_align_sage.py)
└── deploy_raphael_train_z170n.yml → z170n (Piper pipeline)
```

### Data Flow (orin-nano)

1. **Harvest** → `sources.txt` timestamps → `ffmpeg` silence-slicer → isolated vocal clips in `/opt/raphael-tts-dataset/isolated/`
2. **Mine & Align** → transcript alignment → verified clips with exact text
3. **Fine-tune** (`run_sage_finetune.py`) → preprocess wavs → BERT/HuBERT features → S2 + S1 training → weights to `/opt/gpt-sovits/custom_weights/`
4. **Nightly eval** (`nightly_tts_trainer.py`) → synthesize via `127.0.0.1:9880` → MFCC comparison → retrain if needed → backup old weights

### Key Ports & Endpoints

- **GPT-SoVITS API**: `127.0.0.1:9880` (inference, called by nightly trainer)
- **systemd unit**: `raphael-tts` on orin-nano manages the GPT-SoVITS server process

### GPU Coordination

On **z170n**, the `run_training.sh` wrapper detects if `llama-server` is running, pauses it during Piper training, then resumes afterward — preventing VRAM contention on the single GTX 1080 Ti.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 03:18 PM EST.*
