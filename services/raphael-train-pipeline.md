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

### Dataset Mining (`mine_and_align_sage.py`)

Deployed via `mine-sage-dataset.yml`, this script extracts vocal clips from source media, isolates the Great Sage's voice using UVR-MDX-NET (vocal separation), and aligns transcripts to audio segments. Output goes to `/opt/raphael-tts-dataset/isolated/` as individual WAV files with clip IDs (e.g., `raphael_0008_(Vocals)_UVR-MDX-NET-Inst_HQ_3.wav`).

### Fine-Tuning (`run_sage_finetune.py`)

The initial training script that:
1. Takes 8 verified clips from the isolated dataset
2. Preprocesses them with ffmpeg (highpass filter at 80 Hz, resample to 32 kHz mono PCM)
3. Runs the 5-step GPT-SoVITS pipeline: phoneme extraction → BERT features → S1 training → S2 training → weight export
4. Outputs checkpoints to `/opt/gpt-sovits/custom_weights/`

### Nightly TTS Trainer (`nightly_tts_trainer.py`)

The autonomous improvement loop that:
1. **Evaluates** current model quality by synthesizing 3 benchmark prompts via the inference API (`127.0.0.1:9880`)
2. **Computes MFCC similarity** between synthesized output and reference clips using librosa
3. **Decides** whether to retrain based on quality scores
4. **Trains** additional epochs on S1 and S2 if warranted, using the latest pretrained weights as starting points
5. **Updates** the inference config (`tts_infer.yaml`) to point at the newest checkpoints
6. **Restarts** `gpt-sovits-backend` to serve the improved model

### Autonomous Voice Optimizer (`autonomous_voice_optimizer.py`)

Deployed by `nightly-tts-train.yml` as the successor to `nightly_tts_trainer.py`. This is the current production script that orchestrates the nightly cycle autonomously.

### Piper Pipeline (z170n)

An alternative/parallel training path using the Piper TTS engine on a GTX 1080 Ti. It:
- Downloads a base `en_US-amy-medium` checkpoint for transfer learning
- Installs the full Piper training stack (pytorch-lightning, speechbrain, faster-whisper, demucs)
- Includes a wrapper (`run_training.sh`) that pauses `llama-server` during training to free GPU memory

---

## 3. How It's Deployed & Wired Together

### Ansible Playbooks

| Playbook | Target | Function |
|----------|--------|----------|
| `finetune-gpt-sovits.yml` | orin-nano | Stops inference services, ensures training dirs exist, runs fine-tuning |
| `nightly-tts-train.yml` | orin-nano | Deploys the autonomous optimizer, removes deprecated trainer |
| `mine-sage-dataset.yml` | orin-nano | Copies and executes dataset mining script |
| `deploy_raphael_train_z170n.yml` | z170n | Full Piper pipeline setup (deps, venv, checkpoints, training wrapper) |

### Memory Management Strategy

The Orin Nano has unified memory shared between CPU and GPU. Before training, the playbook explicitly stops both `raphael-tts` and `gpt-sovits-backend` systemd services. After training/evaluation, the trainer restarts `gpt-sovits-backend` and waits 15 seconds for it to initialize.

### Data Flow

```
Source Media
    │
    ▼ (mine_and_align_sage.py)
/opt/raphael-tts-dataset/isolated/  ← vocal-isolated WAVs
    │
    ▼ (run_sage_finetune.py / ffmpeg preprocessing)
/opt/raphael-tts-dataset/train_sage/wavs/  ← 32kHz mono PCM
    │
    ▼ (GPT-SoVITS training pipeline)
/opt/gpt-sovits/custom_weights/  ← S1 .ckpt + S2 .pth files
    │
    ▼ (tts_infer.yaml config update)
gpt-sovits-backend (port 9880)  ← inference serving
    │
    ▼ (nightly eval loop)
/opt/raphael-tts-dataset/nightly_eval/  ← state.json, history.jsonl, candidate WAVs
```

### Key Ports & Services

| Service | Port | Role |
|---------|------|------|
| `gpt-sovits-backend` | 9880 | TTS inference API (text + reference audio → speech) |
| `raphael-tts` | — | Higher-level TTS service wrapping the backend |
| `llama-server` | — | LLM inference (paused during Piper training on z170n) |

### Training Configuration Details

- **Batch size:** 2 (constrained by Orin Nano memory)
- **Precision:** FP32 (`fp16_run: False`, `precision: 32-true`)
- **GPU:** Single device (`gpu_numbers: "0"`)
- **Checkpoint saving:** Every epoch, with latest-weights flag enabled
- **Pretrained models:** `gsv-v2final-pretrained` suite (s2G2333k.pth, s2D2333k.pth, s1bert25hz-5kh-longer)

### Nightly Cycle (Autonomous)

1. Cron/systemd timer triggers the optimizer
2. Optimizer calls inference API with benchmark prompts
3. MFCC cosine similarity is computed against reference embeddings
4. If quality is below threshold → additional training epochs are scheduled
5. New weights are saved, inference config updated, backend restarted
6. State is persisted to `state.json` and `history.jsonl` for tracking progress over time

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 13:53 UTC.*
