# Raphael Train & Nightly TTS Training Pipeline

## Overview

The Raphael Train & Nightly TTS Training Pipeline is a multi-stage voice cloning and fine-tuning system that trains a custom text-to-speech model to replicate the voice of the "Great Sage" character. The pipeline runs primarily on **orin-nano** (NVIDIA Jetson Orin Nano) and optionally on **z170n** (GTX 1080 Ti) for Piper-based training. It uses **GPT-SoVITS v2** as the core TTS engine, with an autonomous nightly optimizer that incrementally improves voice quality by evaluating output against benchmark prompts and retraining on verified clips.

---

## 1. What Is Installed & Configured

| Component | Host | Path | Purpose |
|---------|------|------|---------|
| GPT-SoVITS v2 repo | `orin-nano` | `/opt/gpt-sovits/repo` | Core TTS model & inference |
| GPT-SoVITS venv | `orin-nano` | `/opt/gpt-sovits/venv` | Python venv for training/inference |
| Custom weights | `orin-nano` | `/opt/gpt-sovits/custom_weights` | Trained checkpoints (S1 & S2) |
| Raphael TTS dataset | `orin-nano` | `/opt/raphael-tts-dataset` | Vocal clips, training wavs, eval |
| Dataset venv | `orin-nano` | `/opt/raphael-tts-dataset/venv` | Venv for dataset mining/alignment |
| Nightly eval dir | `orin-nano` | `/opt/raphael-tts-dataset/nightly_eval` | Benchmark outputs, state, history |
| Autonomous optimizer | `orin-nano` | `/opt/raphael-tts-dataset/train_sage/autonomous_voice_optimizer.py` | Nightly retrain orchestrator |
| Piper training pipeline | `z170n` | `/opt/raphael-train` | Alternative Piper-based voice training |
| Piper venv | `z170n` | `/opt/raphael-train/.venv` | ML/audio stack for Piper |
| systemd: `raphael-tts` | `orin-nano` | — | Raphael TTS inference service |

---

## 2. What Each Service Does

### GPT-SoVITS v2 (Primary Engine — orin-nano)

The core TTS system. It uses a two-stage architecture:

- **Stage 1 (S1):** BERT-based text encoder that converts input text into phoneme/semantic representations. Uses `s1bert25hz-5kh-longer-epoch=12-step=369668.ckpt` as the pretrained base.
- **Stage 2 (S2):** VITS-based acoustic model that generates the waveform from S1 embeddings. Uses `s2G2333k.pth` (generator) and `s2D2333k.pth` (discriminator) as pretrained bases.

The inference server listens on **port 9880** (localhost) and accepts POST requests with text, reference audio, and generation parameters (`top_k`, `top_p`, `temperature`).

### Nightly TTS Trainer (`nightly_tts_trainer.py`)

The autonomous improvement loop. Each night it:

1. **Evaluates** the current model by synthesizing three benchmark prompts via the inference API on `127.0.0.1:9880`.
2. **Scores** output quality by extracting MFCC profiles (20 coefficients, mean + std) from generated wavs and comparing them against reference clips using cosine similarity.
3. **Decides** whether to retrain based on quality thresholds tracked in `state.json` and `history.jsonl`.
4. **Prepares training data** by trimming and normalizing verified clips (highpass at 80 Hz, silence removal, resample to 32 kHz mono PCM).
5. **Triggers retraining** using the verified clip set (8 clips: `0008`, `0009`, `0021`, `0026`, `0038`, `0113`, `0134`, `0161`).
6. **Backs up** previous weights to `backup_prev/` before overwriting.

### Fine-Tuning Runner (`run_sage_finetune.py`)

A five-step pipeline executed on orin-nano:

- **Step 1:** Extract phonemes & BERT features from prepared wavs using `chinese-roberta-wwm-ext-large` and `chinese-hubert-base` models.
- **Steps 2–5:** Train S2 generator/discriminator, then S1 text encoder, producing new checkpoints in `/opt/gpt-sovits/custom_weights`.

All steps run with `CUDA_VISIBLE_DEVICES=0` and `is_half=False` (full precision).

### Dataset Miner (`mine_and_align_sage.py`)

Deployed via the `mine-sage-dataset.yml` Ansible playbook. It mines vocal clips from source media, aligns transcripts, and populates the isolated clip directory at `/opt/raphael-tts-dataset/isolated`.

### Incremental Batch Harvester (`harvest_dataset.py`)

Deployed via `deploy_raphael_harvester.yml`. Uses ffmpeg silence-slicing with a `sources.txt` manifest that maps source URLs to timestamp ranges (e.g., `00:03:25-00:04:45`). Extracts clean vocal segments for training.

### Piper Pipeline (z170n — GTX 1080 Ti)

An alternative training path deployed via `deploy_raphael_train_z170n.yml`:

- Clones `rhasspy/piper` from GitHub
- Downloads `en_US-amy-medium` base checkpoint for transfer learning
- Installs full ML stack: PyTorch Lightning, librosa, demucs, speechbrain, faster-whisper, ONNX Runtime
- Builds the `monotonic_align` Cython extension for VITS alignment
- Runs a wrapper script (`run_training.sh`) that **pauses llama-server** during training to free GPU memory

---

## 3. How It's Wired Together

### Deployment Flow

```
Ansible Playbooks
├── mine-sage-dataset.yml ──► orin-nano: mine clips + align transcripts
├── deploy_raphael_harvester.yml ──► orin-nano: deploy harvester + sources.txt
└── deploy_raphael_train_z170n.yml ──► z170n: full Piper training stack
```

### Data Flow (Nightly Loop)

1. **Source media** → `harvest_dataset.py` slices wavs by timestamp ranges from `sources.txt`
2. **Raw wavs** → `mine_and_align_sage.py` isolates vocals, aligns transcripts → `/opt/raphael-tts-dataset/isolated/`
3. **Isolated clips** → `run_sage_finetune.py` preprocesses (ffmpeg: highpass 80 Hz, 32 kHz mono) → `train_sage/wavs/`
4. **Training** → GPT-SoVITS S1+S2 training → new weights in `/opt/gpt-sovits/custom_weights/`
5. **Evaluation** → `nightly_tts_trainer.py` calls inference API on `127.0.0.1:9880`, scores with MFCC cosine similarity
6. **State tracking** → Results appended to `nightly_eval/history.jsonl`, current state in `state.json`

### Key Ports & Paths

- **Inference API:** `127.0.0.1:9880` (GPT-SoVITS server on orin-nano)
- **Training data:** `/opt/raphael-tts-dataset/isolated/` (source clips) → `train_sage/wavs/` (preprocessed)
- **Weights:** `/opt/gpt-sovits/custom_weights/` (active), `backup_prev/` (previous

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 05:59 AM EST.*
