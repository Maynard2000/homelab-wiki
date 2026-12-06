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

Deployed via the `mine-sage-dataset.yml` Ansible playbook, this script runs on orin-nano using the dataset venv (`/opt/raphael-tts-dataset/venv/bin/python`). It mines raw vocal clips from source material, isolates the Great Sage's voice (using UVR-MDX-NET-Inst_HQ_3 vocal separation), and produces strict transcript-aligned training samples. The isolated clips land in `/opt/raphael-tts-dataset/isolated/` with filenames like `raphael_0008_(Vocals)_UVR-MDX-NET-Inst_HQ_3.wav`.

### Initial Fine-Tune (`run_sage_finetune.py`)

This script performs the first full fine-tune on a curated set of **8 verified clips** (IDs 0008, 0009, 0021, 0026, 0038, 0113, 0134, 0161). It executes a five-step pipeline:

1. **Audio preparation** — Each isolated clip is resampled to 32 kHz mono PCM via `ffmpeg` with a highpass filter at 80 Hz, then written to `/opt/raphael-tts-dataset/train_sage/wavs/` as `sage_<id>.wav`.
2. **Feature extraction** — Phonemes and BERT/HuBERT features are extracted using the GPT-SoVITS preprocessing pipeline with pretrained models from `gsv-v2final-pretrained`.
3. **S2 training** — The VITS generative model trains on the extracted features.
4. **S1 training** — The semantic BERT model trains on the phoneme/semantic TSV files.
5. **Weight export** — Final checkpoints are saved to `/opt/gpt-sovits/custom_weights`.

Pretrained weights used as starting points: `s2G2333k.pth`, `s2D2333k.pth` (Stage 2), and `s1bert25hz-5kh-longer-epoch=12-step=369668.ckpt` (Stage 1).

### Nightly TTS Trainer (`nightly_tts_trainer.py`)

This is the **autonomous retraining loop**. It:

1. **Evaluates** the current model against three benchmark prompts by calling the inference backend at `127.0.0.1:9880` and extracting MFCC profiles (20 coefficients, mean+std, L2-normalized) from both reference and generated audio.
2. **Decides** whether to retrain based on evaluation scores, tracked in `state.json` and `history.jsonl` under `/opt/raphael-tts-dataset/nightly_eval/`.
3. **Retrains** by generating fresh S1 and S2 configs (batch size 2, fp16 disabled, single GPU), pointing at the latest pretrained checkpoints, and running training epochs.
4. **Updates inference** by writing a new `tts_infer.yaml` pointing at the latest S1 `.ckpt` and S2 `.pth` files, then restarting `gpt-sovits-backend` and waiting 15 seconds for it to come up.

The deprecated `nightly_tts_trainer.py` is explicitly removed by the `nightly-tts-train.yml` playbook and replaced with `autonomous_voice_optimizer.py`.

### Piper Training Pipeline (z170n)

Deployed via `deploy_raphael_train_z170n.yml`, this is an alternative training path on the GTX 1080 Ti. It clones the `rhasspy/piper` repo, installs a full ML stack (PyTorch Lightning, librosa, demucs, faster-whisper, speechbrain, onnxruntime), downloads a base `en_US-amy-medium` checkpoint for transfer learning, and builds the `monotonic_align` Cython extension. A wrapper script (`run_training.sh`) pauses `llama-server` during training to free GPU memory.

---

## 3. How It Is Deployed & Wired Together

### Ansible Playbooks

| Playbook | Target | What It Does |
|----------|--------|--------------|
| `finetune-gpt-sovits.yml` | orin-nano | Stops `raphael-tts` and `gpt-sovits-backend` services to free unified memory, ensures training directory exists, runs fine-tune |
| `nightly-tts-train.yml` | orin-nano | Removes deprecated trainer, deploys `autonomous_voice_optimizer.py` |
| `mine-sage-dataset.yml` | orin-nano | Copies and runs `mine_and_align_sage.py` for dataset preparation |
| `deploy_raphael_train_z170n.yml` | z170n | Full Piper pipeline setup: system deps, venv, repo clone, base checkpoint, training wrapper |

### Service Lifecycle During Training

The Orin Nano uses unified memory shared between CPU and GPU. Training requires stopping inference services first:

```
systemctl stop raphael-tts gpt-sovits-backend
# ... training runs ...
systemctl start gpt-sovits-backend
sleep 15  # wait for model to load
```

### Data Flow

```
Raw source audio
  → mine_and_align_sage.py (isolation + alignment)
  → /opt/raphael-tts-dataset/isolated/
  → run_sage_finetune.py (ffmpeg resample → feature extraction → S1+S2 training)
  → /opt/gpt-sovits/custom_weights/
  → nightly_tts_trainer.py (eval → retrain → update tts_infer.yaml)
  → gpt-sovits-backend on port 9880 (inference)
```

### Key Ports & Paths

- **Inference API:** `127.0.0.1:9880` (GPT-SoVITS backend)
- **Training configs:** `s1_raphael.yaml` and `s2_raphael.json` written to `/opt/raphael-tts-dataset/train_sage/`
- **Weight backup:** Previous checkpoints stored in `/opt/gpt-sovits/custom_weights/backup_prev/`
- **Experiment logs:** `/opt/raphael-tts-dataset/train_sage/logs/raphael_sage/`

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 17:39 UTC.*
