# Raphael Train & Nightly TTS Training Pipeline

## Overview

The Raphael Train & Nightly TTS Training Pipeline is a multi-stage voice cloning and fine-tuning system that trains a custom text-to-speech model to replicate the voice of the "Great Sage" character. The pipeline runs primarily on **orin-nano** (NVIDIA Jetson Orin Nano) and optionally on **z170n** (GTX 1080 Ti) for Piper-based training. It uses **GPT-SoVITS v2** as the core TTS engine, with an autonomous nightly optimizer that incrementally improves voice quality by evaluating output against benchmark prompts and retraining on verified clips.

---

## 1. What Is Installed & Configured

| Component | Host | Path | Purpose |
|---------|------|------|---------|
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

---

## 2. What Each Service/Component Does

### GPT-SoVITS v2 (orin-nano)

The primary TTS engine. GPT-SoVITS v2 uses a two-stage architecture:

- **Stage 1 (S1):** A BERT-based text encoder that converts input text into semantic tokens. Uses `chinese-roberta-wwm-ext-large` for text encoding and `chinese-hubert-base` for audio feature extraction.
- **Stage 2 (S2):** A generative model that produces mel-spectrograms from the semantic tokens, conditioned on a reference audio clip for voice cloning.

The inference server listens on **port 9880** (localhost) and accepts POST requests with text, reference audio path, and generation parameters (`top_k`, `top_p`, `temperature`).

### Nightly TTS Trainer (`nightly_tts_trainer.py`)

The autonomous optimizer that runs on a nightly schedule. Its workflow:

1. **Benchmark synthesis** — Generates speech from three fixed benchmark prompts via the local inference API on port 9880.
2. **MFCC evaluation** — Extracts 20-dimensional MFCC profiles (mean + std, L2-normalized) from both the reference clip and each candidate output using `librosa`.
3. **Cosine similarity scoring** — Compares candidate embeddings against the reference to produce a quality score.
4. **State tracking** — Writes results to `state.json` and appends to `history.jsonl` in `/opt/raphael-tts-dataset/nightly_eval/`.
5. **Conditional retrain** — If quality drops below threshold, triggers a fine-tuning pass using verified clips.

**Verified clips** are eight specific vocal samples (IDs 0008, 0009, 0021, 0026, 0038, 0113, 0134, 0161) with known-good transcriptions. These serve as ground-truth training data.

### Fine-Tuning Runner (`run_sage_finetune.py`)

A five-step pipeline executed from the GPT-SoVITS repo:

1. **WAV preparation** — Applies highpass filter at 80 Hz, resamples to 32 kHz mono PCM s16le via ffmpeg.
2. **Phoneme & BERT feature extraction** — Runs GPT-SoVITS preprocessing with the training list.
3. **S2 fine-tuning** — Trains the generative stage using pretrained `s2G2333k.pth` weights.
4. **S1 fine-tuning** — Trains the text encoder using pretrained `s1bert25hz` checkpoint.
5. **Weight export** — Copies final checkpoints to `/opt/gpt-sovits/custom_weights/` with backup of previous weights in `backup_prev/`.

### Dataset Harvester (`deploy_raphael_harvester.yml`)

An Ansible playbook that deploys `harvest_dataset.py` to orin-nano. It uses a `sources.txt` manifest mapping episode URLs and full-season files to specific timestamp ranges (e.g., `00:03:25-00:04:45`). The harvester script uses ffmpeg silence-slicing to extract clean vocal segments from source media.

### Dataset Miner (`mine-sage-dataset.yml`)

Deploys and runs `mine_and_align_sage.py` on orin-nano. This script mines additional vocal clips from the isolated directory and performs strict transcript alignment to ensure training data quality.

### Piper Training Pipeline (z170n)

An alternative voice training path using the **Piper** TTS engine on the GTX 1080 Ti:

- Clones the `rhasspy/piper` repository
- Downloads the `en_US-amy-medium` base checkpoint for transfer learning
- Installs a full ML stack: PyTorch Lightning, librosa, demucs, speechbrain, faster-whisper, ONNX Runtime
- Builds the `monotonic_align` Cython extension for VITS alignment
- Deploys a `run_training.sh` wrapper that **pauses llama-server** during training to free GPU memory, then resumes it afterward

---

## 3. How It Is Deployed & Wired Together

### Deployment Method

All components are deployed via **Ansible playbooks** from `homelab-iac`:

| Playbook | Target | What It Does |
|----------|--------|--------------|
| `deploy_raphael_train_z170n.yml` | z170n | Full Piper pipeline setup |
| `deploy_raphael_harvester.yml` | orin-nano | Dataset harvester scripts |
| `mine-sage-dataset.yml` | orin-nano | Dataset mining & alignment |

### Data Flow

```
Source Media (episodes)
    │
    ▼
harvest_dataset.py ──► /opt/raphael-tts-dataset/isolated/
    │                         │
    ▼                         ▼
mine_and_align_sage.py   run_sage_finetune.py
    │                         │
    ▼                         ▼
Verified clips +          Custom weights ──► /opt/gpt-sovits/custom_weights/
transcripts                    │
    │                         ▼
    ▼                   raphael-tts service (port 9880)
nightly_tts_trainer.py        │
    │                         ▼
    ▼                   Inference API
state.json / history.jsonl   (text + ref_audio → speech)
```

### Key Ports & Paths

- **Inference API:** `127.0.0.1:9880` on orin-nano (localhost only)
- **Training logs:** `/opt/raphael-tts-dataset/train_sage/logs/raphael_sage/`
- **Weight backups:** `/opt/gpt-sovits/custom_weights/backup_prev/`

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 02:54 AM EST.*
