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

The `mine_and_align_sage.py` script (deployed via the `mine-sage-dataset.yml` playbook) extracts isolated vocal clips from source audio, aligns them against known transcripts, and populates the `/opt/raphael-tts-dataset/isolated` directory with cleaned, labeled wav files. It runs inside the dataset-specific venv at `/opt/raphael-tts-dataset/venv`.

### Nightly Voice Optimizer

The `autonomous_voice_optimizer.py` (replacing the deprecated `nightly_tts_trainer.py`) orchestrates the nightly improvement loop:

1. **Evaluate** — Sends benchmark prompts to the running inference backend on `127.0.0.1:9880`, captures output wavs, and computes MFCC similarity scores against reference clips using librosa.
2. **Decide** — Compares scores against `state.json` history; if quality has regressed or insufficient epochs have been trained, it triggers retraining.
3. **Retrain** — Runs S1 and S2 training steps with updated configs, incrementing epoch counts.
4. **Deploy** — Writes new `tts_infer.yaml`, restarts `gpt-sovits-backend`, and logs results to `history.jsonl`.

### Fine-Tuning Script (`run_sage_finetune.py`)

This script performs a full five-step fine-tune from scratch on the verified clip set:

1. Prepares wavs (ffmpeg highpass, 32kHz mono PCM)
2. Extracts phonemes & BERT features
3. Trains S2 (VITS generative model)
4. Trains S1 (BERT semantic model)
5. Exports final weights to `/opt/gpt-sovits/custom_weights`

### Piper Pipeline (z170n)

An alternative path using the Piper TTS engine. The `deploy_raphael_train_z170n.yml` playbook installs system dependencies (ffmpeg, espeak-ng, libsndfile), clones the Piper repo, builds the `monotonic_align` Cython extension, downloads a base `en_US-amy-medium` checkpoint for transfer learning, and deploys a `run_training.sh` wrapper that pauses `llama-server` during training to free GPU memory.

---

## 3. How It Is Deployed & Wired Together

### Ansible Playbooks

| Playbook | Target | Action |
|----------|--------|--------|
| `finetune-gpt-sovits.yml` | orin-nano | Stops `raphael-tts` and `gpt-sovits-backend` services, ensures training dir exists, runs fine-tune |
| `nightly-tts-train.yml` | orin-nano | Removes deprecated trainer, deploys `autonomous_voice_optimizer.py` |
| `mine-sage-dataset.yml` | orin-nano | Copies and executes `mine_and_align_sage.py` |
| `deploy_raphael_train_z170n.yml` | z170n | Full Piper environment setup from scratch |

### Training Configuration Flow

The nightly trainer dynamically generates configs at runtime:

- **S1 config:** Loads `configs/s1longer-v2.yaml`, sets `epochs`, `batch_size=2`, `precision=32-true`, points `train_semantic_path` and `train_phoneme_path` to experiment artifacts, writes `s1_raphael.yaml`.
- **S2 config:** Loads `configs/s2.json`, sets `version=v2`, `batch_size=2`, `fp16_run=False`, configures pretrained S2G/S2D weights, writes `s2_raphael.json`.
- **Inference config:** After training completes, writes `configs/tts_infer.yaml` pointing to the latest S1 `.ckpt` and S2 `.pth` files by modification time.

### Service Lifecycle During Training

```
[Stop] raphael-tts + gpt-sovits-backend  (free unified memory)
   ↓
[Train] S1 → S2 (epochs increment nightly)
   ↓
[Write] new tts_infer.yaml with latest weights
   ↓
[Start] gpt-sovits-backend (wait 15s for model load)
   ↓
[Evaluate] benchmark prompts → MFCC scoring → history.jsonl
```

### Key Ports & Endpoints

- **Inference API:** `http://127.0.0.1:9880` — the GPT-SoVITS backend accepts POST requests with `text`, `ref_audio_path`, `prompt_text`, `temperature`, `top_k`, and `top_p` parameters.
- **GPU:** Single device (`cuda:0` / `_CUDA_VISIBLE_DEVICES=0`) on both hosts.

### Data Flow Summary

```
Source audio → mine_and_align_sage.py → /opt/raphael-tts-dataset/isolated/
    → ffmpeg trim/convert → /opt/raphael-tts-dataset/train_sage/wavs/
    → S1 + S2 training → /opt/gpt-sovits/custom_weights/
    → tts_infer.yaml → gpt-sovits-backend :9880
    → nightly eval → state.json / history.jsonl → decision to retrain
```

The system is fully autonomous once deployed: each night it evaluates current quality, decides whether to retrain, runs incremental epochs, and hot-swaps the inference backend — all without manual intervention.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 02:52 PM EST.*
