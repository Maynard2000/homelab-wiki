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

Deployed via the `mine-sage-dataset.yml` Ansible playbook, this script runs on orin-nano using the dataset venv (`/opt/raphael-tts-dataset/venv/bin/python`). It extracts isolated vocal clips from source audio, aligns transcripts to clips, and populates the `/opt/raphael-tts-dataset/isolated` directory with labeled WAV files.

### Nightly TTS Trainer (`nightly_tts_trainer.py`)

The core training orchestrator. It:

1. **Prepares training wavs** — takes verified clips from `/opt/raphael-tts-dataset/isolated`, applies ffmpeg filtering (highpass at 80 Hz, silence removal, resample to 32 kHz mono PCM), and writes them to `/opt/raphael-tts-dataset/train_sage/wavs`.
2. **Configures S1 training** — reads `s1longer-v2.yaml`, sets epochs, batch size (2), precision (`32-true`), pretrained checkpoint paths, and writes `s1_raphael.yaml`.
3. **Configures S2 training** — reads `s2.json`, sets version to `v2`, batch size (2), disables fp16, configures pretrained S2G/S2D weights, and writes `s2_raphael.json`.
4. **Runs training** — invokes GPT-SoVITS training scripts via subprocess with `PYTHONPATH` set to the repo root.
5. **Updates inference config** — writes `tts_infer.yaml` pointing to the latest S1/S2 checkpoints, then restarts `gpt-sovits-backend`.

### Autonomous Voice Optimizer (`autonomous_voice_optimizer.py`)

Deployed via `nightly-tts-train.yml`, this replaces the deprecated `nightly_tts_trainer.py`. It orchestrates the full nightly loop: evaluate current model quality against benchmark prompts, decide whether to retrain, run incremental training, and update weights. State is tracked in `/opt/raphael-tts-dataset/nightly_eval/state.json` with history appended to `history.jsonl`.

### Evaluation System

The trainer evaluates model quality by:

- Extracting **MFCC profiles** (20 coefficients, mean + std, L2-normalized) from reference clips using `librosa`.
- Sending **benchmark prompts** (hardcoded Great Sage lines) to the inference backend at `127.0.0.1:9880` via HTTP.
- Comparing output MFCC similarity against reference profiles to score voice fidelity.

### Verified Clips

Eight specific clips are used as ground truth for training and evaluation:

| Clip ID | Text |
|---------|------|
| 0008 | "Attainment of both heat resistance and cold resistance has resulted in a new skill, thermal fluctuation resistance." |
| 0009 | "Deletion of data via electronic current has failed due to insufficient information." |
| 0021 | "It allows you to ingest objects and analyze them within your body..." |
| 0026 | "Confirmed, analysis complete. It is a Hippokite herb..." |
| 0038 | "Answer, because you have the pain notification skill, you do not feel pain." |
| 0113 | "Menace Attack Damage Report sixteen people fled." |
| 0134 | "Answer, due to thermal fluctuation resistance fire attacks are being automatically nullified..." |
| 0161 | "Success! Unify the completed artificial superior spirit of Earth with Gail Gibson." |

### Piper Training Pipeline (z170n)

An alternative pipeline on the GTX 1080 Ti machine. Deployed via `deploy_raphael_train_z170n.yml`, it:

- Installs system dependencies (ffmpeg, espeak-ng, libsndfile, build-essential).
- Clones the `rhasspy/piper` repo and installs `piper-train` with a Cython extension (`monotonic_align`).
- Downloads a base `en_US-amy-medium` checkpoint from HuggingFace for transfer learning.
- Includes a `run_training.sh` wrapper that pauses `llama-server` during training to free GPU memory.

---

## 3. How It Is Deployed & Wired Together

### Ansible Playbooks

| Playbook | Target | Function |
|----------|--------|----------|
| `finetune-gpt-sovits.yml` | orin-nano | Stops inference services, ensures training dirs exist, runs fine-tuning |
| `nightly-tts-train.yml` | orin-nano | Removes deprecated trainer, deploys `autonomous_voice_optimizer.py` |
| `mine-sage-dataset.yml` | orin-nano | Copies and runs dataset mining/alignment script |
| `deploy_raphael_train_z170n.yml` | z170n | Full Piper pipeline setup (deps, repo, venv, checkpoint, runner) |

### Service Lifecycle During Training

The `finetune-gpt-sovits.yml` playbook explicitly stops both `raphael-tts` and `gpt-sovits-backend` systemd services before training begins. This is critical because the Jetson Orin Nano uses **unified memory** — inference services would compete with training for the same GPU/RAM pool. After training completes, the nightly trainer restarts `gpt-sovits-backend` and waits 15 seconds before writing the new inference config.

### Data Flow

```
Source Audio → mine_and_align_sage.py → /opt/raphael-tts-dataset/isolated/
                                              ↓
                              ffmpeg (highpass, resample, silence trim)
                                              ↓
                              /opt/raphael-tts-dataset/train_sage/wavs/
                                              ↓
                    S1 Training (BERT semantic) → logs_s1/ → S1 checkpoint (.ckpt)
                    S2 Training (VITS generative) → logs_s2/ → S2 checkpoint (.pth)
                                              ↓
                              /opt/gpt-sovits/custom_weights/
                                              ↓
                    tts_infer.yaml updated → gpt-sovits-backend restarted
                                              ↓
                    Inference at 127.0.0.1:9880 (HTTP)
```

### Key Ports & Endpoints

- **9880** — GPT-SoVITS inference backend (HTTP API on orin-nano, localhost only). The evaluation system sends POST requests with text, reference audio path, and generation parameters (top_k=5, top_p=0.85, temperature=0.6).

### Weight Management

- **Current weights:** `/opt/gpt-sovits/custom_weights/` — latest S1 (`.ckpt`) and S2 (`.pth`) files named `raphael_sage_e*.ckpt` / `raphael_sage_e*.pth`.
- **Backup:** `/opt/gpt-sovits/custom_weights/backup_prev/` — previous generation weights preserved before overwrite.
- **Pretrained bases:** `/opt/gpt-sovits/repo/GPT_SoVITS/pretrained_models/gsv-v2final-pretrained/` — S2G2333k.pth, S2D2333k.pth, and s1bert25hz checkpoint used as initialization for fine-tuning.

### Training Configuration Details

Both S1 and S2 are configured with conservative settings suited to the Orin Nano's constraints:

- **Batch size:** 2 (both stages)
- **Precision:** 32-true for S1, fp16 disabled for S2
- **GPU:** Single device (`gpu_numbers: "0"`)
- **Workers:** 2 (S1 data loading)
- **Save behavior:** Every epoch, latest weights always saved

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 09:05 PM EST.*
