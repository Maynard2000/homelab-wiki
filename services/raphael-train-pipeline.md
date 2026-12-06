# Raphael Train & Nightly TTS Training Pipeline

## Overview

The Raphael Train & Nightly TTS Training Pipeline is a multi-stage voice cloning and fine-tuning system that trains a custom text-to-speech model to replicate the voice of the "Great Sage" character (from *So I'm a Spider, So What?*). The pipeline runs primarily on the **orin-nano** (NVIDIA Jetson Orin Nano) and optionally on **z170n** (GTX 1080 Ti) for Piper-based training. It uses **GPT-SoVITS v2** as the core TTS engine, with an autonomous nightly optimizer that incrementally improves voice quality by evaluating output against benchmark prompts and retraining on verified clips.

---

## 1. What Is Installed & Configured

| Component | Host | Path | Purpose |
|-----------|------|------|---------|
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
| systemd: `gpt-sovits-backend` | orin-nano | — | GPT-SoVITS inference backend |

---

## 2. What Each Service/Component Does

### GPT-SoVITS v2 (Primary Engine)

GPT-SoVITS is a two-stage voice cloning architecture:

- **Stage 1 (S1):** A BERT-based semantic model that converts text into intermediate representations. Uses `chinese-roberta-wwm-ext-large` for BERT features and `chinese-hubert-base` for HuBERT audio features.
- **Stage 2 (S2):** A VITS-based generative model that synthesizes the final waveform from S1's output, conditioned on a reference audio clip.

The trained model produces speech in the cloned voice when given new text plus a reference audio sample.

### Dataset Mining & Alignment (`mine_and_align_sage.py`)

Deployed via the `mine-sage-dataset.yml` Ansible playbook, this script runs on orin-nano using the dataset venv (`/opt/raphael-tts-dataset/venv/bin/python`). It mines raw vocal clips from source media, isolates the Great Sage's voice using UVR-MDX-NET-Inst_HQ_3 separation, and performs strict transcript alignment so each clip is paired with its exact spoken text. The output lands in `/opt/raphael-tts-dataset/isolated/` as files named `raphael_{clip_id}_(Vocals)_UVR-MDX-NET-Inst_HQ_3.wav`.

### Fine-Tuning Script (`run_sage_finetune.py`)

This is the initial full training run. It executes a five-step pipeline:

1. **Prepare wavs** — Copies isolated clips into `/opt/raphael-tts-dataset/train_sage/wavs/`, applies an 80 Hz highpass filter via ffmpeg, resamples to 32 kHz mono PCM s16le, and builds a `train.list` manifest mapping each wav to its transcript.
2. **Extract phonemes & BERT features** — Runs GPT-SoVITS's data preparation pipeline using the BERT and HuBERT pretrained models.
3. **Train S1** — Fine-tunes the semantic model using `s1bert25hz-5kh-longer-epoch=12-step=369668.ckpt` as the pretrained starting point.
4. **Train S2** — Fine-tunes the generative VITS model using `s2G2333k.pth` and `s2D2333k.pth` pretrained weights.
5. **Deploy weights** — Copies final checkpoints to `/opt/gpt-sovits/custom_weights/`.

### Nightly TTS Trainer (`nightly_tts_trainer.py`)

The deprecated trainer (now removed by the `nightly-tts-train.yml` playbook) performed incremental retraining. It read the latest S1 and S2 checkpoints by modification time, wrote updated training configs (`s1_raphael.yaml`, `s2_raphael.json`) with incremented epoch counts, ran additional training passes, then restarted the inference backend and wrote a new `tts_infer.yaml` pointing at the freshest weights.

### Autonomous Voice Optimizer (`autonomous_voice_optimizer.py`)

Deployed via `nightly-tts-train.yml` as the replacement for the nightly trainer. This is the current orchestrator. It:

- Stops the `raphael-tts` and `gpt-sovits-backend` systemd services to free the Orin Nano's unified memory for training.
- Evaluates the current model against three **benchmark prompts** (e.g., *"Notice, power distribution across all cluster nodes is stable."*) by synthesizing speech via the inference API on `127.0.0.1:9880`.
- Extracts **MFCC profiles** (20 coefficients, mean+std, L2-normalized) from both reference and candidate wavs using librosa, then compares them to score voice similarity.
- Tracks state in `/opt/raphael-tts-dataset/nightly_eval/state.json` and appends to `history.jsonl`.
- If quality meets or exceeds thresholds, it triggers incremental retraining on verified clips and promotes the new weights.

### Piper Training Pipeline (z170n)

Deployed via `deploy_raphael_train_z170n.yml`, this is an alternative approach using the **Piper** TTS engine on the GTX 1080 Ti. The playbook:

- Installs system dependencies (ffmpeg, espeak-ng, libsndfile, build-essential).
- Clones the `rhasspy/piper` repo into `/opt/raphael-train/piper`.
- Creates a venv with the full ML stack: numpy, scipy, soundfile, librosa, demucs, speechbrain, faster-whisper, pytorch-lightning, onnxruntime.
- Installs `piper-train` in editable mode and builds the `monotonic_align` Cython extension.
- Downloads a base `en_US-amy-medium` checkpoint from HuggingFace for transfer learning.
- Deploys a `run_training.sh` wrapper that pauses `llama-server` during training to free GPU memory.

---

## 3. How It Is Deployed & Wired Together

### Ansible Playbooks

| Playbook | Target | Action |
|----------|--------|--------|
| `mine-sage-dataset.yml` | orin-nano | Copies and runs `mine_and_align_sage.py` to produce isolated vocal clips |
| `finetune-gpt-sovits.yml` | orin-nano | Stops inference services, ensures training dirs exist, runs fine-tuning |
| `nightly-tts-train.yml` | orin-nano | Removes deprecated trainer, deploys `autonomous_voice_optimizer.py` |
| `deploy_raphael_train_z170n.yml` | z170n | Full Piper pipeline setup with dependencies, repo clone, venv, base checkpoint |

### Data Flow

```
Source Media
    │
    ▼
mine_and_align_sage.py ──► /opt/raphael-tts-dataset/isolated/
    │                              │
    │                    (8 verified clips)
    │                              │
    ▼                              ▼
run_sage_finetune.py ◄────────────┘
    │
    ├── ffmpeg: highpass 80Hz, 32kHz mono
    ├── BERT + HuBERT feature extraction
    ├── S1 training ──► raphael_sage-e*.ckpt
    ├── S2 training ──► raphael_sage_e*.pth
    │
    ▼
/opt/gpt-sovits/custom_weights/
    │
    ▼
autonomous_voice_optimizer.py (nightly)
    ├── Stop raphael-tts + gpt-sovits-backend
    ├── Synthesize benchmark prompts via 127.0.0.1:9880
    ├── MFCC similarity scoring
    ├── Incremental retrain if needed
    └── Update state.json / history.jsonl
```

### Ports & Services

- **GPT-SoVITS inference** listens on `127.0.0.1:9880` (HTTP). The optimizer and evaluation scripts hit this endpoint to synthesize test audio.
- **`raphael-tts`** and **`gpt-sovits-backend`** are systemd units on orin-nano. Both are stopped before training to reclaim the Jetson's shared CPU/GPU memory, then restarted after weights are updated.
- The nightly trainer writes `tts_infer.yaml` into the GPT-SoVITS config directory, pointing the inference backend at the latest checkpoint files before restarting the service.

### Key Config Files

| File | Location | Role |
|------|----------|------|
| `s1_raphael.yaml` | `/opt/raphael-tts-dataset/train_sage/` | S1 training config (epochs, batch size, pretrained path) |
| `s2_raphael.json` | `/opt/raphael-tts-dataset/train_sage/` | S2 training config (epochs, batch size, fp16 off, GPU 0) |
| `tts_infer.yaml` | `/opt/gpt-sovits/repo/GPT_SoVITS/configs/` | Inference config pointing at latest S1/S2 weights |
| `state.json` | `/opt/raphael-tts-dataset/nightly_eval/` | Current optimizer state (last eval scores, epoch counter) |
| `history.jsonl` | `/opt/raphael-tts-dataset/nightly_eval/` | Append-only log of nightly evaluation results |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 21:42 UTC.*
