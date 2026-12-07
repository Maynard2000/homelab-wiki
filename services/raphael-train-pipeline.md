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

Deployed via the `mine-sage-dataset.yml` Ansible playbook, this script runs on orin-nano using the dataset venv (`/opt/raphael-tts-dataset/venv/bin/python`). It extracts isolated vocal clips from source audio, aligns transcripts, and populates the `/opt/raphael-tts-dataset/isolated` directory with labeled clips ready for training.

### Nightly TTS Trainer (`nightly_tts_trainer.py`)

The core training orchestrator. It:

1. **Prepares training wavs** — runs `ffmpeg` to highpass-filter, silence-trim, resample to 32 kHz mono PCM, and writes them to `/opt/raphael-tts-dataset/train_sage/wavs/`.
2. **Trains S1** — writes a `s1_raphael.yaml` config (epochs, batch size 2, 32-bit precision, pretrained checkpoint path, semantic/phoneme TSV paths), then invokes GPT-SoVITS training.
3. **Trains S2** — writes a `s2_raphael.json` config (epochs, batch size 2, fp16 disabled, pretrained S2G/S2D checkpoints, experiment directory), then invokes GPT-SoVITS training.
4. **Updates inference config** — writes `tts_infer.yaml` pointing to the latest S1 `.ckpt` and S2 `.pth` weights by modification time.
5. **Restarts inference** — calls `sudo systemctl start gpt-sovits-backend` and waits 15 seconds.

### Autonomous Voice Optimizer (`autonomous_voice_optimizer.py`)

Deployed via `nightly-tts-train.yml`, this replaces the deprecated `nightly_tts_trainer.py`. It orchestrates the full nightly loop: evaluate current model quality against benchmark prompts, decide whether to retrain, run incremental training, and track state in `state.json` and `history.jsonl`.

### Evaluation System

The trainer evaluates model output by:

- Extracting **MFCC profiles** (20 coefficients, mean+std, L2-normalized) from reference wavs using `librosa`.
- Sending **benchmark prompts** (hardcoded Great Sage lines) to the inference backend at `127.0.0.1:9880` via HTTP.
- Comparing generated output MFCCs against reference profiles to score voice similarity.
- Writing candidate wavs to `/opt/raphael-tts-dataset/nightly_eval/` and appending results to `history.jsonl`.

### Verified Clips

Eight specific clips (IDs 0008, 0009, 0021, 0026, 0038, 0113, 0134, 0161) are hardcoded as the training corpus. Each has an exact transcript string. These are isolated vocal stems named `raphael_{id}_(Vocals)_UVR-MDX-NET-Inst_HQ_3.wav` in the isolated directory.

### Piper Pipeline (z170n)

Deployed via `deploy_raphael_train_z170n.yml`, this is an alternative training path on the GTX 1080 Ti. It clones the Piper repo, installs a full ML stack (PyTorch Lightning, librosa, demucs, speechbrain, faster-whisper, onnxruntime), downloads a base `en_US-amy-medium` checkpoint for transfer learning, and builds the `monotonic_align` Cython extension. A wrapper script (`run_training.sh`) pauses `llama-server` during training to free GPU memory.

---

## 3. How It Is Deployed & Wired Together

### Ansible Playbooks

| Playbook | Target | Action |
|----------|--------|--------|
| `finetune-gpt-sovits.yml` | orin-nano | Stops `raphael-tts` and `gpt-sovits-backend` services, ensures training directory exists, runs fine-tuning |
| `nightly-tts-train.yml` | orin-nano | Removes deprecated trainer, deploys `autonomous_voice_optimizer.py` |
| `mine-sage-dataset.yml` | orin-nano | Copies and runs `mine_and_align_sage.py` |
| `deploy_raphael_train_z170n.yml` | z170n | Full Piper pipeline setup (apt deps, venv, git clone, checkpoint download) |

### Service Lifecycle During Training

The Orin Nano uses **unified memory** (CPU+GPU shared), so inference services must be stopped before training:

1. `systemctl stop raphael-tts gpt-sovits-backend` — frees memory
2. Training runs (S1 then S2, batch size 2, single GPU)
3. Inference config updated to point to latest weights
4. `systemctl start gpt-sovits-backend` — resumes inference on port **9880**

### Data Flow

```
Source audio → mine_and_align_sage.py → /opt/raphael-tts-dataset/isolated/
    → ffmpeg (highpass, trim, resample) → /opt/raphael-tts-dataset/train_sage/wavs/
    → S1 training (BERT semantic) → logs_s1/ checkpoints
    → S2 training (VITS generative) → logs_s2/ checkpoints
    → /opt/gpt-sovits/custom_weights/ (raphael_sage-e*.ckpt, raphael_sage_e*.pth)
    → tts_infer.yaml updated → gpt-sovits-backend serves on :9880
```

### Key Ports & Paths

- **Inference API:** `127.0.0.1:9880` (GPT-SoVITS backend)
- **Pretrained models:** `/opt/gpt-sovits/repo/GPT_SoVITS/pretrained_models/` (s1bert25hz, s2G2333k, s2D2333k, chinese-roberta-wwm-ext-large, chinese-hubert-base)
- **State tracking:** `/opt/raphael-tts-dataset/nightly_eval/state.json` and `history.jsonl`
- **Weight backups:** `/opt/gpt-sovits/custom_weights/backup_prev/`

### Training Configuration Details

Both S1 and S2 use conservative settings suited to the Orin Nano's constrained memory: batch size 2, single GPU (`gpu_numbers: "0"`), fp16 disabled for S2, 32-bit precision for S1, save-every-epoch enabled, and latest-weights-only saving. The experiment name is `raphael_sage` throughout.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 11:03 PM EST.*
