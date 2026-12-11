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

## 2. What Each Service & Component Does

### GPT-SoVITS v2 (Primary Engine — `orin-nano`)

GPT-SoVITS is a zero-shot and few-shot TTS system that combines a GPT-style language model with a VITS-based vocoder. In this homelab it is fine-tuned on eight verified Great Sage voice clips to produce a custom voice model. The inference backend listens on **port 9880** (HTTP) and accepts synthesis requests with reference audio, text, and sampling parameters (`top_k`, `top_p`, `temperature`).

### Dataset Miner & Aligner (`mine_and_align_sage.py`)

This script extracts isolated vocal stems from source audio using UVR-MDX-NET-Inst_HQ_3 separation, then strictly aligns transcripts to each clip. It populates `/opt/raphael-tts-dataset/isolated` with cleaned WAV files ready for training. Deployed via the `mine-sage-dataset.yml` Ansible playbook.

### Fine-Tune Runner (`run_sage_finetune.py`)

A five-step pipeline that:
1. **Prepares WAVs** — highpass filter at 80 Hz, resample to 32 kHz mono PCM
2. **Extracts phonemes & BERT features** — uses Chinese-RoBERTa-wwm-ext-large and HuBERT-base for feature extraction
3. **Trains S2 (semantic/acoustic model)** — fine-tunes from `s2G2333k.pth` pretrained checkpoint
4. **Trains S1 (duration/BERT predictor)** — fine-tunes from `s1bert25hz` checkpoint
5. **Exports final weights** — copies trained `.pth` files to `/opt/gpt-sovits/custom_weights`

### Nightly Trainer (`nightly_tts_trainer.py`)

The autonomous optimizer that runs on a schedule. It:
- Generates candidate audio for three **benchmark prompts** via the inference API on `127.0.0.1:9880`
- Extracts **MFCC profiles** (20 coefficients, mean + std, L2-normalized) from reference and candidate WAVs using `librosa`
- Compares cosine similarity between reference and candidate embeddings
- Maintains `state.json` and `history.jsonl` in the eval directory for tracking quality over time
- Triggers retraining when quality degrades below threshold

### Piper Training Pipeline (`z170n`)

An alternative TTS path using the **Piper** engine (rhasspy/piper). It uses transfer learning from the `en_US-amy-medium` base checkpoint. The deployment playbook (`deploy_raphael_train_z170n.yml`) installs the full ML/audio stack (PyTorch Lightning, speechbrain, faster-whisper, demucs, onnxruntime), clones the Piper repo, builds the `monotonic_align` Cython extension, and deploys a background runner that **pauses llama-server** during training to free GPU VRAM.

---

## 3. How It Is Deployed & Wired Together

### Ansible Playbooks (IaC)

All deployment is declarative via `~/homelab-iac`:

| Playbook | Target | Purpose |
|----------|--------|---------|
| `finetune-gpt-sovits.yml` | `orin-nano` | Stops inference services, copies `run_sage_finetune.py`, executes training |
| `mine-sage-dataset.yml` | `orin-nano` | Deploys and runs dataset miner/aligner |
| `deploy_raphael_train_z170n.yml` | `z170n` | Full Piper pipeline setup with dependencies |
| `fix_jetson_units.yml` | `orin-nano` | Repairs nightly TTS training environment |

### Data Flow

```
Source Audio → mine_and_align_sage.py → /opt/raphael-tts-dataset/isolated/
                                              ↓
                              run_sage_finetune.py (5-step pipeline)
                                              ↓
                              /opt/gpt-sovits/custom_weights/
                                              ↓
                              gpt-sovits-backend (port 9880)
                                              ↓
                              nightly_tts_trainer.py (eval loop)
                                              ↓
                              history.jsonl + state.json (quality tracking)
```

### Memory & Service Coordination

The Orin Nano uses **unified memory** (CPU+GPU shared). Before training, the `finetune-gpt-sovits.yml` playbook explicitly stops both `raphael-tts` and `gpt-sovits-backend` systemd units to free memory. On `z170n`, the `run_training.sh` wrapper detects and pauses `llama-server` during Piper training to avoid VRAM contention on the GTX 1080 Ti.

### Key Ports & Endpoints

- **9880** — GPT-SoVITS inference API on `orin-nano` (localhost only during nightly eval)
- Training scripts communicate via `subprocess` calls to Python within the GPT-SoVITS virtualenv
- Weight files are plain `.pth` checkpoints copied between directories

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 05:41 AM EST.*
