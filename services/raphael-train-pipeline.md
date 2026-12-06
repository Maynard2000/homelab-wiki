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

### Dataset Mining & Alignment

The `mine_and_align_sage.py` script (deployed via the `mine-sage-dataset.yml` Ansible playbook) extracts isolated vocal clips from source audio, aligns them against known transcripts, and populates `/opt/raphael-tts-dataset/isolated/` with cleaned WAV files. It runs in its own venv (`/opt/raphael-tts-dataset/venv`) to avoid dependency conflicts with the training stack.

### Nightly TTS Trainer (`nightly_tts_trainer.py`)

This is the core autonomous optimizer. Each night it:

1. **Evaluates** the current model by synthesizing three benchmark prompts via the inference backend on `127.0.0.1:9880`, comparing MFCC profiles of output against reference clips using cosine similarity.
2. **Decides** whether to retrain based on quality scores tracked in `state.json` and `history.jsonl`.
3. **Trains** S1 and S2 stages incrementally — bumping epoch counts, writing config files (`s1_raphael.yaml`, `s2_raphael.json`), and launching training subprocesses.
4. **Swaps weights** — backs up previous checkpoints to `backup_prev/`, promotes new ones, rewrites `tts_infer.yaml`, and restarts `gpt-sovits-backend`.

Training uses batch size 2, fp32 precision (no half-precision on the Orin Nano), single GPU (`gpu_numbers: "0"`), and saves weights every epoch.

### One-Shot Fine-Tune (`run_sage_finetune.py`)

A manual/initial training script that runs the full 5-step pipeline: phoneme extraction → BERT feature extraction → S2 training → S1 training → weight export. It processes 8 verified clips (IDs 0008, 0009, 0021, 0026, 0038, 0113, 0134, 0161), converting them to 32kHz mono PCM via ffmpeg before training.

### Piper Pipeline (z170n)

An alternative approach on the GTX 1080 Ti machine. The `deploy_raphael_train_z170n.yml` playbook installs system dependencies (ffmpeg, espeak-ng, libsndfile), clones the Piper repo, builds the `monotonic_align` Cython extension, downloads a base `en_US-amy-medium` checkpoint for transfer learning, and deploys a training wrapper that pauses `llama-server` during training to free GPU memory.

---

## 3. How It's Deployed & Wired Together

### Ansible Playbooks

| Playbook | Target | Action |
|----------|--------|--------|
| `finetune-gpt-sovits.yml` | orin-nano | Stops `raphael-tts` and `gpt-sovits-backend` services, ensures training directory exists, runs fine-tune |
| `nightly-tts-train.yml` | orin-nano | Removes deprecated `nightly_tts_trainer.py`, deploys `autonomous_voice_optimizer.py` |
| `mine-sage-dataset.yml` | orin-nano | Copies and executes dataset mining script |
| `deploy_raphael_train_z170n.yml` | z170n | Full Piper pipeline setup (deps, repo, venv, checkpoint, wrapper) |

### Service Lifecycle During Training

The Orin Nano uses unified memory (CPU+GPU shared), so inference services must be stopped before training:

```
systemctl stop raphael-tts gpt-sovits-backend
# ... training runs ...
systemctl start gpt-sovits-backend
sleep 15  # wait for model to load
```

### Data Flow

```
Source audio → mine_and_align_sage.py → /opt/raphael-tts-dataset/isolated/
                                              ↓
                              ffmpeg (32kHz mono PCM) → train_sage/wavs/
                                              ↓
                              S1 training (BERT semantic) → logs_s1/
                              S2 training (VITS waveform) → logs_s2/
                                              ↓
                              /opt/gpt-sovits/custom_weights/ (raphael_sage-e*.ckpt, raphael_sage_e*.pth)
                                              ↓
                              tts_infer.yaml rewritten → gpt-sovits-backend restarts on :9880
                                              ↓
                              Nightly eval hits :9880, scores output, updates state.json
```

### Key Ports & Endpoints

- **9880** — GPT-SoVITS inference backend (HTTP, localhost only on orin-nano)
- Inference requests include: `text`, `ref_audio_path`, `prompt_text`, `top_k`, `top_p`, `temperature`

### State & History Tracking

- `/opt/raphael-tts-dataset/nightly_eval/state.json` — current model quality score, last training epoch
- `/opt/raphael-tts-dataset/nightly_eval/history.jsonl` — append-only log of nightly evaluations
- `/opt/gpt-sovits/custom_weights/backup_prev/` — previous checkpoint backup before each swap

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 14:02 UTC.*
