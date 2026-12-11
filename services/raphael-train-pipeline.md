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
| systemd: `raphael-tts` | `orin-nano` | Inference service (stopped during training) |
| systemd: `gpt-sovits-backend` | `orin-nano` | Backend API (stopped during training) |

---

## 2. What Each Service & Script Does

### GPT-SoVITS v2 (Primary Engine — `orin-nano`)

GPT-SoVITS is a zero-shot and few-shot TTS system that combines a GPT-style language model for prosody with a SoVITS (VITS-based) acoustic model for waveform generation. The homelab fine-tunes it on eight verified Great Sage voice clips to produce a dedicated character voice.

- **`run_sage_finetune.py`** — Orchestrates the full 5-step fine-tune: (1) extract phonemes & BERT features, (2) extract HuBERT content features, (3) train the S2G (semantic-to-phoneme GPT), (4) train the S2D (acoustic model), (5) export final weights to `/opt/gpt-sovits/custom_weights`. It uses pretrained checkpoints (`s2G2333k.pth`, `s2D2333k.pth`, `s1bert25hz` BERT) and a Chinese-RoBERTa tokenizer for text encoding.
- **`nightly_tts_trainer.py`** — The autonomous nightly optimizer. It synthesizes three benchmark prompts via the local inference API on port **9880**, extracts **MFCC** (Mel-Frequency Cepstral Coefficient) profiles from both reference and candidate audio, computes cosine similarity, and decides whether to trigger a retrain. State is persisted in `state.json` and `history.jsonl` inside the nightly eval directory.
- **`mine_and_align_sage.py`** — Mines raw audio sources, isolates vocals using UVR-MDX-NET, and performs strict transcript alignment to produce clean training pairs.

### Piper Pipeline (Secondary — `z170n`)

Piper is a fast, lightweight neural TTS engine. The homelab uses it as a transfer-learning path: a base `en_US-amy-medium` checkpoint is fine-tuned on the Great Sage dataset. The `deploy_raphael_train_z170n.yml` playbook installs the full stack (PyTorch Lightning, Demucs, faster-whisper, speechbrain), clones the Piper repo, builds the `monotonic_align` Cython extension, and deploys a `run_training.sh` wrapper that pauses `llama-server` during training to free GPU VRAM.

### Dataset Mining & Alignment

The `mine-sage-dataset.yml` Ansible playbook copies `mine_and_align_sage.py` to `orin-nano` and executes it. This script isolates vocal stems from source audio, aligns transcripts, and writes clean WAV files into `/opt/raphael-tts-dataset/isolated/`.

---

## 3. How It Is Deployed & Wired Together

### Ansible Playbooks (IaC)

All deployment is declarative via Ansible playbooks in `~/homelab-iac`:

| Playbook | Target | Purpose |
|----------|--------|---------|
| `finetune-gpt-sovits.yml` | `orin-nano` | Stop inference services, copy `run_sage_finetune.py`, execute training |
| `mine-sage-dataset.yml` | `orin-nano` | Deploy and run dataset miner/aligner |
| `deploy_raphael_train_z170n.yml` | `z170n` | Full Piper pipeline setup |
| `fix_jetson_units.yml` | `orin-nano` | Repair nightly TTS training environment |

### Data Flow

1. **Mining** → `mine_and_align_sage.py` isolates vocals → `/opt/raphael-tts-dataset/isolated/`
2. **Preparation** → `run_sage_finetune.py` trims/resamples WAVs (32 kHz, mono, PCM S16LE via ffmpeg), writes `train.list`
3. **Training** → GPT-SoVITS S2G + S2D stages produce new weights → `/opt/gpt-sovits/custom_weights/`
4. **Evaluation** → `nightly_tts_trainer.py` calls inference API (`127.0.0.1:9880`), computes MFCC similarity against reference clips
5. **Decision** → If quality degrades, the optimizer triggers a retrain cycle; previous weights are backed up to `backup_prev/`

### Memory & Service Coordination

The `finetune-gpt-sovits.yml` playbook explicitly stops `raphael-tts` and `gpt-sovits-backend` systemd units before training begins, freeing the Orin Nano's unified memory. On `z170n`, the `run_training.sh` wrapper detects and pauses `llama-server` to avoid VRAM contention with the GTX 1080 Ti.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|-----------|-----------|---------------------|
| **TTS** | Text-to-Speech | The entire pipeline's goal — converting text to the Great Sage's voice |
| **MFCC** | Mel-Frequency Cepstral Coefficients | Feature representation used to compare voice quality between reference and generated audio |
| **IaC** | Infrastructure as Code | All training environments

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 01:13 PM EST.*
