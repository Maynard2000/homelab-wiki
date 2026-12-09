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

The main TTS inference and training engine. It exposes an HTTP API on **port 9880** (`127.0.0.1:9880`) that accepts text, a reference audio clip, and generation parameters (top_k, top_p, temperature). The nightly trainer calls this endpoint to synthesize benchmark prompts and compare output quality.

### Nightly TTS Trainer (`nightly_tts_trainer.py`)

The autonomous improvement loop. It:

- Loads **8 verified Great Sage clips** (IDs 0008–0161) from `/opt/raphael-tts-dataset/isolated/`
- Trims and normalizes each clip via ffmpeg (highpass 80 Hz, silence removal, 32 kHz mono PCM)
- Extracts **MFCC profiles** (20 coefficients, mean + std, L2-normalized) using librosa for acoustic fingerprinting
- Sends **3 benchmark prompts** to the GPT-SoVITS API on port 9880
- Compares candidate output MFCCs against the reference profile
- Tracks state in `nightly_eval/state.json` and appends to `nightly_eval/history.jsonl`
- Triggers retraining when quality drifts below threshold

### Fine-Tune Runner (`run_sage_finetune.py`)

Executes the full GPT-SoVITS v2 fine-tuning pipeline in 5 stages:

1. **Phoneme & BERT feature extraction** — uses chinese-roberta-wwm-ext-large and chinese-hubert-base pretrained models
2. **S2 data preparation** — prepares training list with clip IDs, text, and language
3. **S2 model training** — fine-tunes from pretrained checkpoints (`s2G2333k.pth`, `s2D2333k.pth`)
4. **S1 model training** — uses `s1bert25hz-5kh-longer` checkpoint
5. **Weight export** — copies final weights to `/opt/gpt-sovits/custom_weights/`

All runs use `CUDA_VISIBLE_DEVICES=0` and write logs to `train_sage/logs/raphael_sage/`.

### Dataset Mining (`mine-sage-dataset.yml`)

An Ansible playbook that deploys `mine_and_align_sage.py` to orin-nano and runs it. This script harvests Great Sage vocal clips from source media, aligns transcripts, and populates the isolated clips directory.

### Harvester (`deploy_raphael_harvester.yml`)

Deploys `harvest_dataset.py` — an incremental batch harvester that uses ffmpeg silence-slicing to extract clean vocal segments from source episodes. It maintains a `sources.txt` manifest mapping episode URLs to timestamp ranges.

### Piper Training Pipeline (z170n)

An alternative TTS path using the **Piper** engine (rhasspy/piper). Deployed via `deploy_raphael_train_z170n.yml`:

- Installs system deps (ffmpeg, espeak-ng, libsndfile, build-essential)
- Clones Piper repo to `/opt/raphael-train/piper`
- Creates venv with ML stack (pytorch-lightning, speechbrain, faster-whisper, demucs, librosa)
- Builds `monotonic_align` Cython extension
- Downloads `en_US-amy-medium` base checkpoint for transfer learning
- Deploys `run_training.sh` wrapper that **pauses llama-server** during training to free GPU VRAM

---

## 3. How It's Wired Together

### Deployment Flow

| Playbook | Target | Purpose |
|----------|--------|---------|
| `deploy_raphael_harvester.yml` | orin-nano | Deploy harvester scripts |
| `mine-sage-dataset.yml` | orin-nano | Mine & align vocal clips |
| `deploy_raphael_train_z170n.yml` | z170n | Full Piper training stack |

### Data Flow

1. **Harvest** → `harvest_dataset.py` slices source episodes into raw audio segments
2. **Mine & Align** → `mine_and_align_sage.py` isolates vocals (UVR-MDX-NET) and aligns transcripts
3. **Fine-tune** → `run_sage_finetune.py` preprocesses clips (ffmpeg → 32kHz mono), builds training list, runs 5-stage GPT-SoVITS pipeline
4. **Nightly Eval** → `nightly_tts_trainer.py` calls GPT-SoVITS API (`127.0.0.1:9880`), computes MFCC similarity, logs to `history.jsonl`
5. **Retrain** → When drift detected, triggers `run_sage_finetune.py` again with updated weights

### Key Ports & Endpoints

- **GPT-SoVITS API**: `127.0.0.1:9880` on orin-nano (inference only, localhost)
- **llama-server**: Paused on z170n during Piper training via `run_training.sh`

### State & History

- `nightly_eval/state.json` — current model quality state
- `nightly_eval/history.jsonl` — append-only log of all nightly evaluations
- `custom_weights/backup_prev/` — previous weight snapshot for rollback

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 06:27 PM EST.*
