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

The core TTS model and inference server. It listens on **port 9880** (`127.0.0.1:9880`) and accepts POST requests with text, reference audio, and generation parameters (`top_k`, `top_p`, `temperature`). It performs voice cloning by conditioning on a reference clip of the Great Sage's voice.

### Nightly TTS Trainer (`nightly_tts_trainer.py`)

The autonomous retraining orchestrator. Each nightly cycle:

- **Evaluates** the current model against three benchmark prompts via the inference API at `127.0.0.1:9880`
- **Extracts MFCC profiles** (20 coefficients, mean + std, L2-normalized) from reference and candidate wavs using `librosa`
- **Compares** candidate output quality against stored state (`state.json`) and history (`history.jsonl`)
- **Trims and prepares** wavs with ffmpeg (highpass at 80 Hz, silence removal, resample to 32 kHz mono PCM)
- **Triggers retraining** if quality metrics regress, backing up previous weights to `backup_prev/`

### Fine-Tune Runner (`run_sage_finetune.py`)

A five-step GPT-SoVITS v2 fine-tuning pipeline:

1. **Extracts phonemes & BERT features** from verified clips using `chinese-roberta-wwm-ext-large` and `chinese-hubert-base`
2. **Trains Stage 1** (text-to-BERT alignment) from the pretrained `s1bert25hz` checkpoint
3. **Trains Stage 2** (mel-spectrogram generation) from `s2G2333k.pth` / `s2D2333k.pth`
4. **Copies final weights** to `/opt/gpt-sovits/custom_weights`
5. All steps run with `CUDA_VISIBLE_DEVICES=0`, half-precision disabled (`is_half=False`)

### Verified Clips

Eight clips (IDs `0008`, `0009`, `0021`, `0026`, `0038`, `0113`, `0134`, `0161`) are used as ground-truth training data. Each is a vocal-isolated wav from the isolated directory, processed through ffmpeg and mapped to its exact transcript.

### Dataset Miner (`mine_and_align_sage.py`)

Deployed via the `mine-sage-dataset.yml` Ansible playbook. Runs on orin-nano to mine new vocal clips from source episodes and align them with transcripts for future training rounds.

### Harvester (`deploy_raphael_harvester.yml`)

Deploys `harvest_dataset.py` and a `sources.txt` manifest with timestamp ranges for episode slicing. Uses ffmpeg silence-slicing to extract candidate clips from source media.

### Piper Training Pipeline (z170n)

An alternative voice training path using the **Piper** TTS engine. Deployed via `deploy_raphael_train_z170n.yml`:

- Installs system deps (ffmpeg, espeak-ng, libsndfile, build-essential)
- Clones `rhasspy/piper` and installs `piper-train` with the `monotonic_align` Cython extension
- Downloads `en_US-amy-medium` checkpoint from HuggingFace for transfer learning
- Runs a background wrapper (`run_training.sh`) that **pauses llama-server** during training to free GPU memory

---

## 3. How It's Wired Together

### Deployment

All deployment is **Ansible-driven**:

- **`mine-sage-dataset.yml`** → copies and runs the dataset miner on orin-nano
- **`deploy_raphael_harvester.yml`** → deploys the harvester script and sources manifest
- **`deploy_raphael_train_z170n.yml`** → full Piper pipeline setup on z170n

### Data Flow

1. **Source episodes** → harvester slices clips by timestamp ranges → `sources.txt`
2. **Raw clips** → `mine_and_align_sage.py` isolates vocals (UVR-MDX-NET) → `/opt/raphael-tts-dataset/isolated/`
3. **Isolated wavs** → `run_sage_finetune.py` processes, trains S1 + S2 → custom weights in `/opt/gpt-sovits/custom_weights/`
4. **Inference** → GPT-SoVITS serves on `127.0.0.1:9880` via systemd unit `raphael-tts`
5. **Nightly eval** → `nightly_tts_trainer.py` hits the inference API, scores output, and conditionally retrains

### Key Ports & Paths

- **Inference API**: `127.0.0.1:9880` (GPT-SoVITS on orin-nano)
- **Python binaries**: `/opt/gpt-sovits/venv/bin/python3` (model), `/opt/raphael-tts-dataset/venv/bin/python3` (dataset tools)
- **State tracking**: `nightly_eval/state.json` (current), `nightly_eval/history.jsonl` (append-only log)
- **Experiment logs**: `train_sage/logs/raphael_sage/`

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 12:12 PM EST.*
