# Raphael Train & Nightly TTS Training Pipeline

## Overview

The Raphael TTS pipeline trains a custom text-to-speech model to replicate the voice of the "Great Sage" character. It runs primarily on **orin-nano** using **GPT-SoVITS v2** as the core engine, with an optional **Piper-based** training path on **z170n** (GTX 1080 Ti). An autonomous nightly optimizer incrementally improves voice quality by evaluating output against benchmark prompts, comparing MFCC profiles, and retraining on verified clips.

---

## 1. What Is Installed & Configured

| Component | Host (`IP`) | Path |
|---------|-------------|------|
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
| Dataset miner & aligner | `orin-nano` | `/opt/raphael-tts-dataset/mine_and_align_sage.py` |
| Piper training pipeline | `z170n` | `/opt/raphael-train` |
| Piper venv | `z170n` | `/opt/raphael-train/.venv` |
| Piper base checkpoint | `z170n` | `/opt/raphael-train/base_ckpt/amy_medium.ckpt` |
| systemd: `raphael-tts` | `orin-nano` | — |
| systemd: `gpt-sovits-backend` | `orin-nano` | — |

---

## 2. What Each Service Does

### GPT-SoVITS v2 (Primary Engine — orin-nano)

GPT-SoVITS v2 is a few-shot voice cloning TTS system. It takes a short reference audio clip and a text prompt, then synthesizes speech matching the reference speaker's timbre and prosody. The homelab fine-tunes it on eight verified Great Sage vocal clips (IDs `0008` through `0161`) to produce a dedicated character voice.

### Nightly TTS Trainer (`nightly_tts_trainer.py`)

This script orchestrates the full nightly improvement loop:

1. **Synthesize candidates** — Calls the GPT-SoVITS inference API on `127.0.0.1:9880` with three benchmark prompts, using the current model weights and a reference clip.
2. **Evaluate quality** — Extracts a 40-dimensional MFCC profile (20 coefficients × mean + std) from each candidate and the reference, then computes cosine similarity.
3. **Score & decide** — Compares against a stored `state.json` baseline. If the new score improves, it promotes the weights and logs to `history.jsonl`.
4. **Retrain if needed** — Triggers fine-tuning on verified clips when quality degrades or new clips are added.

### Fine-Tune Runner (`run_sage_finetune.py`)

A five-stage pipeline executed inside the GPT-SoVITS repo:

- **[1/5]** Extract phonemes & BERT features from isolated vocal clips
- **[2/5]** Extract HuBERT content features
- **[3/5]** Train the S2 (semantic-to-mel) model
- **[4/5]** Train the S1 (text-to-semantic) model
- **[5/5]** Copy final weights to `/opt/gpt-sovits/custom_weights`

Each stage uses pretrained checkpoints (`s2G2333k.pth`, `s2D2333k.pth`, `s1bert25hz` ckpt) as starting points for transfer learning.

### Dataset Miner & Aligner (`mine_and_align_sage.py`)

Deployed via the `mine-sage-dataset.yml` Ansible playbook. It mines raw anime episode audio, isolates Great Sage vocals using UVR-MDX-NET, and produces strictly aligned transcript-to-audio pairs for training.

### Piper Training Pipeline (z170n)

A secondary TTS path using the Piper engine (rhasspy/piper). It clones the Piper repo, installs a full ML/audio stack (PyTorch Lightning, speechbrain, faster-whisper, demucs, librosa), and downloads the `en_US-amy-medium` base checkpoint for transfer learning. A wrapper script (`run_training.sh`) pauses `llama-server` during training to free GPU VRAM.

---

## 3. How It Is Deployed & Wired Together

### Ansible Playbooks (IaC)

| Playbook | Target | Purpose |
|----------|--------|---------|
| `finetune-gpt-sovits.yml` | `orin-nano` | Stop inference, copy finetune script, run training |
| `mine-sage-dataset.yml` | `orin-nano` | Deploy & run dataset miner |
| `deploy_raphael_train_z170n.yml` | `z170n` | Full Piper pipeline setup |
| `fix_jetson_units.yml` | `orin-nano` | Repair nightly training env |

### Data Flow

1. **Mining** → `mine_and_align_sage.py` produces isolated vocal clips in `/opt/raphael-tts-dataset/isolated/`
2. **Preparation** → `run_sage_finetune.py` converts clips to 32 kHz mono WAV, writes `train.list`
3. **Training** → GPT-SoVITS S1/S2 stages produce new weights in `train_sage/logs/raphael_sage/`
4. **Promotion** → Best weights copied to `/opt/gpt-sovits/custom_weights/`
5. **Evaluation** → `nightly_tts_trainer.py` hits the inference API on port **9880**, scores candidates via MFCC cosine similarity, and updates `state.json`

### Memory & Service Coordination

The `finetune-gpt-sovits.yml` playbook explicitly stops both `raphael-tts` and `gpt-sovits-backend` systemd units before training begins, freeing the Orin Nano's unified memory. On z170n, `run_training.sh` detects and pauses `llama-server` to reclaim discrete VRAM.

### Key Ports & Endpoints

- **GPT-SoVITS inference API**: `127.0.0.1:9880` (local to orin-nano)
- **Inference parameters**: `top_k=5`, `top_p=0.85`, `temperature=0.6`

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **TTS** | Text-to-Speech | The core capability—converting text to Great Sage's voice |
| **MFCC** | Mel

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 01:57 AM EST.*
