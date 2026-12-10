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

GPT-SoVITS v2 is a few-shot voice cloning TTS system. It takes a short reference audio clip and a text prompt, then synthesizes speech that matches the reference speaker's timbre, prosody, and accent. On orin-nano it serves inference on **port 9880** (HTTP) and is the engine the nightly optimizer evaluates against.

### Nightly TTS Trainer (`nightly_tts_trainer.py`)

This script orchestrates the full nightly improvement loop:

1. **Synthesize benchmark clips** — Three fixed benchmark prompts are sent to the local GPT-SoVITS inference endpoint (`127.0.0.1:9880`) using a verified reference clip.
2. **MFCC comparison** — Each candidate output is compared against the reference using 20-dimensional MFCC profiles (mean + std, L2-normalized). Cosine similarity determines quality.
3. **State tracking** — Results are written to `nightly_eval/state.json` and appended to `nightly_eval/history.jsonl` for longitudinal tracking.
4. **Conditional retraining** — If quality degrades below threshold, the script triggers a fine-tune pass using `run_sage_finetune.py`.

### Fine-Tune Runner (`run_sage_finetune.py`)

A five-stage pipeline that:

- Converts isolated vocal clips (from `/opt/raphael-tts-dataset/isolated`) into 32 kHz mono WAVs via ffmpeg with highpass filtering
- Builds a `train.list` manifest mapping each clip to its transcript
- Runs GPT-SoVITS v2 training stages: phoneme/BERT extraction → S2 data preparation → S2 model training → S1 model training
- Outputs new weights to `/opt/gpt-sovits/custom_weights`, with previous weights backed up to `backup_prev/`

The eight verified clips used are Great Sage dialogue lines (IDs 0008, 0009, 0021, 0026, 0038, 0113, 0134, 0161).

### Dataset Miner (`mine-sage-dataset.yml`)

An Ansible playbook that deploys `mine_and_align_sage.py` to orin-nano and runs it. This script mines additional Great Sage vocal clips from source media, performs strict transcript alignment, and populates the isolated clips directory for future training runs.

### Piper Training Pipeline (z170n)

Deployed via `deploy_raphael_train_z170n.yml`, this is an alternative TTS path using the Piper engine on z170n's GTX 1080 Ti:

- Clones the `rhasspy/piper` repository
- Installs a full ML/audio stack (PyTorch Lightning, librosa, demucs, faster-whisper, speechbrain)
- Downloads the `en_US-amy-medium` base checkpoint for transfer learning
- Includes a `run_training.sh` wrapper that pauses `llama-server` during training to free GPU memory

### Voice Synthesis at Inference Time

At runtime, when Raphael needs to speak, `ai-master` sends response text to **orin-nano:8880**, where **Kokoro-82M** generates speech with custom DSP (pitch-lift, pre-emphasis, multi-tap stereo comb filtering via `raphael_dsp.json`). The GPT-SoVITS model on port 9880 serves the Great Sage voice specifically.

---

## 3. How It's Deployed & Wired Together

### Deployment Method

| Method | Target | Playbook/Script |
|--------|--------|-----------------|
| Ansible | `orin-nano` | `mine-sage-dataset.yml` |
| Ansible | `z170n` | `deploy_raphael_train_z170n.yml` |
| systemd unit | `orin-nano` | `raphael-tts` service |
| Cron/nightly | `orin-nano` | `nightly_tts_trainer.py` |

### Data Flow

1. **Source audio** → `mine_and_align_sage.py` extracts and aligns vocal clips → `/opt/raphael-tts-dataset/isolated/`
2. **Isolated clips** → `run_sage_finetune.py` preprocesses (ffmpeg highpass, 32kHz mono) → `/opt/raphael-tts-dataset/train_sage/wavs/`
3. **Training** → GPT-SoVITS v2 produces new weights → `/opt/gpt-sovits/custom_weights/`
4. **Inference** → GPT-SoVITS serves on `127.0.0.1:9880`; Kokoro-82M serves on `orin-nano:8880`
5. **Evaluation** → `nightly_tts_trainer.py` hits port 9880, compares MFCC profiles, logs to `nightly_eval/`, and conditionally triggers retraining

### Key Ports

- **9880** — GPT-SoVITS v2 inference API (orin-nano, localhost)
- **8880** — Kokoro-82M voice synthesis endpoint (orin-nano, network-facing)

### Python Environments

Two isolated venvs prevent dependency conflicts on orin-nano:

- `/opt/gpt-sovits/venv` — GPT-So

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 03:27 AM EST.*
