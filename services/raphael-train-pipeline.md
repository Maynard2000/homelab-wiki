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

## 2. What Each Service/Component Does

### GPT-SoVITS v2 (Primary Engine — orin-nano)

GPT-SoVITS is a few-shot voice cloning TTS system. It takes a short reference audio clip and a text prompt, then synthesizes speech matching the reference speaker's timbre and cadence. The pipeline fine-tunes the model on eight verified Great Sage clips (IDs `0008` through `0161`) extracted from anime source material.

### Dataset Miner & Aligner (`mine_and_align_sage.py`)

This script mines raw audio sources, isolates vocal tracks using UVR-MDX-NET (via `demucs`), and performs strict transcript alignment so each clip has a verified text-to-audio pairing. Output lands in `/opt/raphael-tts-dataset/isolated/`.

### Fine-Tune Runner (`run_sage_finetune.py`)

A five-stage pipeline that:

1. **Prepares wavs** — highpass-filters, resamples to 32 kHz mono, writes `train.list`
2. **Extracts phonemes & BERT features** — uses Chinese-RoBERTa-wwm-ext-large for text encoding and Chinese-HuBERT-base for audio representation
3. **Trains S1 (text→phoneme)** — BERT-based duration predictor
4. **Trains S2 (phoneme→mel)** — VITS-based acoustic model with HiFi-GAN vocoder
5. **Exports weights** — copies final `.pth` checkpoints to `/opt/gpt-sovits/custom_weights/`

### Nightly Trainer (`nightly_tts_trainer.py`)

The autonomous optimizer that runs on a schedule. It:

- Generates candidate speech from **benchmark prompts** via the local GPT-SoVITS API at `127.0.0.1:9880`
- Extracts **MFCC profiles** (20 coefficients, mean + std) from reference and candidate wavs using `librosa`
- Compares cosine similarity between reference and candidate embeddings
- If quality degrades below threshold, triggers retraining on verified clips
- Logs results to `nightly_eval/history.jsonl` and maintains state in `nightly_eval/state.json`

### Piper Training Pipeline (Secondary — z170n)

An alternative TTS path using the Piper engine on the GTX 1080 Ti. It clones the `rhasspy/piper` repo, installs a full ML/audio stack (PyTorch Lightning, SpeechBrain, faster-whisper, demucs, onnxruntime), downloads the `en_US-amy-medium` base checkpoint for transfer learning, and includes a wrapper script (`run_training.sh`) that pauses `llama-server` during training to free VRAM.

---

## 3. How It Is Deployed & Wired Together

### Ansible Playbooks (IaC)

All deployment is declarative via `~/homelab-iac`:

| Playbook | Target | Purpose |
|----------|--------|---------|
| `finetune-gpt-sovits.yml` | `orin-nano` | Stops inference services, copies `run_sage_finetune.py`, executes training |
| `mine-sage-dataset.yml` | `orin-nano` | Deploys and runs `mine_and_align_sage.py` |
| `fix_jetson_units.yml` | `orin-nano` | Repairs nightly TTS training environment |
| `deploy_raphael_train_z170n.yml` | `z170n` | Full Piper pipeline setup (deps, venv, checkpoint, runner) |

### Data Flow

```
Source Audio → mine_and_align_sage.py → /isolated/ (vocal clips)
                                          ↓
run_sage_finetune.py → ffmpeg prep → train.list → GPT-SoVITS S1+S2 training
                                          ↓
/opt/gpt-sovits/custom_weights/ → raphael-tts service loads weights
                                          ↓
nightly_tts_trainer.py → benchmark eval via :9880 → MFCC comparison
                                          ↓
If degraded → triggers re-finetune cycle
```

### Memory & Service Coordination

The Orin Nano uses unified memory (shared between CPU and GPU). The `finetune-gpt-sovits.yml` playbook explicitly **stops** `raphael-tts` and `gpt-sovits-backend` systemd units before training begins, then the training script runs in the foreground. On `z170n`, the `run_training.sh` wrapper detects and pauses `llama-server` to avoid OOM on the 11 GB GTX 1080 Ti.

### Key Ports & Endpoints

- **GPT-SoVITS inference API**: `127.0.0.1:9880` on `orin-nano` (localhost only)
- **Training uses CUDA device 0** exclusively (`_CUDA_VISIBLE_DEVICES=0`)
- **No external network calls** — all processing is local-first per homelab privacy policy

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **TTS** | Text-to-Speech | The

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 08:13 AM EST.*
