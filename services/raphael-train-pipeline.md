# Raphael Train & Nightly TTS Training Pipeline

## Overview

The Raphael Train & Nightly TTS Training Pipeline is a multi-stage voice cloning and fine-tuning system that trains a custom text-to-speech model to replicate the voice of the "Great Sage" character. The pipeline runs primarily on **orin-nano** (NVIDIA Jetson Orin Nano) and optionally on **z170n** (GTX 1080 Ti) for Piper-based training. It uses **GPT-SoVITS v2** as the core TTS engine, with an autonomous nightly optimizer that incrementally improves voice quality by evaluating output against benchmark prompts and retraining on verified clips.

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

### Dataset Mining & Alignment

The `mine_and_align_sage.py` script (deployed via the `mine-sage-dataset.yml` Ansible playbook) extracts isolated vocal clips from source audio using UVR-MDX-NET-Inst_HQ_3 separation, then performs strict transcript alignment to ensure each clip matches its expected text. Verified clips are stored in `/opt/raphael-tts-dataset/isolated/` with filenames like `raphael_0008_(Vocals)_UVR-MDX-NET-Inst_HQ_3.wav`.

### Nightly TTS Trainer (`nightly_tts_trainer.py`)

This is the core training orchestration script. It:

1. **Prepares training data** — converts isolated clips to 32kHz mono PCM WAVs via ffmpeg, builds a `train.list` manifest mapping each clip to its transcript.
2. **Runs S1 training** — configures `s1longer-v2.yaml` with batch size 2, 32-bit precision, saves checkpoints to `/opt/gpt-sovits/custom_weights`.
3. **Runs S2 training** — configures `s2.json` with batch size 2, fp16 disabled, saves epoch checkpoints.
4. **Updates inference config** — writes `tts_infer.yaml` pointing to the latest S1/S2 weights, then restarts `gpt-sovits-backend`.

### Autonomous Voice Optimizer (`autonomous_voice_optimizer.py`)

Deployed via `nightly-tts-train.yml`, this replaces the deprecated `nightly_tts_trainer.py`. It orchestrates the full nightly cycle: evaluate current model quality against benchmark prompts, decide whether retraining is warranted, and trigger incremental training runs.

### Evaluation System

The trainer evaluates model output by:
- Synthesizing **benchmark prompts** (e.g., *"Notice, power distribution across all cluster nodes is stable."*) using the current model via HTTP on port **9880**.
- Extracting **MFCC profiles** (20 coefficients, mean+std, L2-normalized) from both reference and candidate WAVs using `librosa`.
- Comparing candidate embeddings against reference embeddings to score voice similarity.
- Logging results to `state.json` and `history.jsonl` in the nightly eval directory.

### Piper Training Pipeline (z170n)

An alternative pipeline on the GTX 1080 Ti machine. Deployed via `deploy_raphael_train_z170n.yml`, it:
- Installs system dependencies (ffmpeg, espeak-ng, libsndfile, build-essential).
- Clones the `rhasspy/piper` repository.
- Creates a venv with the full ML stack (pytorch-lightning, speechbrain, faster-whisper, demucs, librosa, onnxruntime).
- Builds the `monotonic_align` Cython extension required by Piper's VITS implementation.
- Downloads a base `en_US-amy-medium` checkpoint from HuggingFace for transfer learning.
- Deploys a `run_training.sh` wrapper that **pauses llama-server** during training to free GPU memory, then resumes it afterward.

---

## 3. How It Is Deployed & Wired Together

### Ansible Playbooks

| Playbook | Target | Function |
|----------|--------|----------|
| `finetune-gpt-sovits.yml` | orin-nano | Stops inference services, ensures training dirs exist, runs fine-tuning |
| `nightly-tts-train.yml` | orin-nano | Deploys `autonomous_voice_optimizer.py`, removes deprecated trainer |
| `mine-sage-dataset.yml` | orin-nano | Copies and runs `mine_and_align_sage.py` for dataset extraction |
| `deploy_raphael_train_z170n.yml` | z170n | Full Piper pipeline setup (deps, venv, repo, checkpoint, runner script) |

### Service Lifecycle During Training

The `finetune-gpt-sovits.yml` playbook explicitly **stops** both `raphael-tts` and `gpt-sovits-backend` systemd services before training begins. This frees the Jetson Orin Nano's unified memory for the training workload. After training completes, the nightly trainer script restarts `gpt-sovits-backend` via `sudo systemctl start gpt-sovits-backend` and waits 15 seconds for it to initialize.

### Inference Configuration

After training, the script writes `/opt/gpt-sovits/repo/GPT_SoVITS/configs/tts_infer.yaml` with:
- `bert_base_path` → `chinese-roberta-wwm-ext-large`
- `cnhuhbert_base_path` → `chinese-hubert-base`
- `t2s_weights_path` → latest S1 `.ckpt` file
- `vits_weights_path` → latest S2 `.pth` file
- `device: cuda`, `is_half: False`, `version: v2`

### Data Flow

```
Source Audio → UVR-MDX-NET separation → Isolated clips (/opt/raphael-tts-dataset/isolated/)
    → ffmpeg trim/highpass/resample → Training WAVs (/opt/raphael-tts-dataset/train_sage/wavs/)
    → S1 training (BERT semantic) → S2 training (VITS waveform)
    → Custom weights (/opt/gpt-sovits/custom_weights/)
    → Inference config update → gpt-sovits-backend restart → HTTP :9880
```

### Key Ports & Paths

- **Inference API:** `127.0.0.1:9880` (GPT-SoVITS backend HTTP endpoint)
- **Pretrained models:** `/opt/gpt-sovits/repo/GPT_SoVITS/pretrained_models/gsv-v2final-pretrained/` (s2G2333k.pth, s2D2333k.pth, s1bert25hz-5kh-longer-epoch=12-step=369668.ckpt)
- **Experiment logs:** `/opt/raphael-tts-dataset/train_sage/logs/raphael_sage/`
- **Weight backups:** `/opt/gpt-sovits/custom_weights/backup_prev/`

### Training Parameters

Both S1 and S2 use batch size 2, save every epoch, save latest weights, and run on GPU 0 only (`gpu_numbers: "0"`). S1 uses 32-bit precision (`precision: "32-true"`); S2 disables fp16 (`fp16_run: False`). These conservative settings accommodate the Jetson Orin Nano's constrained memory.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 12:13 PM EST.*
