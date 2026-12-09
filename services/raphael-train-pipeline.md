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

GPT-SoVITS v2 is a few-shot voice cloning TTS system. It takes a short reference audio clip and a target text string, then synthesizes speech that matches the timbre and cadence of the reference speaker. The pipeline uses eight verified vocal clips from the Great Sage character (clip IDs `0008` through `0161`) as both training data and reference audio for inference.

**Key paths:**
- **Pretrained models:** `gsv-v2final-pretrained/` (S1 BERT checkpoint, S2 generator/discriminator)
- **BERT/HuBERT:** `chinese-roberta-wwm-ext-large`, `chinese-hubert-base`
- **Inference port:** `9880` (localhost HTTP API)

### Nightly TTS Trainer (`nightly_tts_trainer.py`)

This is the autonomous retraining orchestrator. Each night it:

1. **Evaluates** the current model by synthesizing three benchmark prompts via the inference API at `127.0.0.1:9880`
2. **Scores** each output using MFCC profile comparison (20-bin MFCC, mean+std, L2-normalized) against the reference clip
3. **Decides** whether to retrain based on quality thresholds stored in `state.json`
4. **Retrains** by running the S2 fine-tuning pipeline on verified clips, backing up previous weights to `backup_prev/`
5. **Logs** results to `history.jsonl` for trend tracking

Audio preprocessing uses ffmpeg with an 80 Hz highpass filter, silence removal at −40 dB threshold, resampling to 32 kHz mono PCM S16LE.

### Fine-Tuning Runner (`run_sage_finetune.py`)

A five-step training pipeline executed on orin-nano:

1. **Extract phonemes & BERT features** from the eight verified clips
2. **Train S2 (GAN) model** — the acoustic model that maps phonemes to mel spectrograms
3. **Train S1 (BERT) model** — the duration/pitch predictor
4. **Export** final checkpoints to `/opt/gpt-sovits/custom_weights`
5. **Restart** the `raphael-tts` systemd service to load new weights

Each clip is preprocessed with ffmpeg (highpass 80 Hz, 32 kHz mono) and written to a `train.list` manifest in GPT-SoVITS format.

### Dataset Miner (`mine_and_align_sage.py`)

Deployed via the `mine-sage-dataset.yml` Ansible playbook. This script mines raw episode audio, isolates Great Sage vocals using UVR-MDX-NET-Inst_HQ_3 separation, and performs strict transcript alignment to produce labeled training pairs. Output lands in `/opt/raphael-tts-dataset/isolated/`.

### Harvester (`deploy_raphael_harvester.yml`)

An Ansible playbook that deploys `harvest_dataset.py` and a `sources.txt` manifest mapping episode URLs to specific timestamp ranges (e.g., `00:03:25-00:04:45`). The harvester script uses ffmpeg to slice these segments from source media, producing individual WAV files for the dataset.

### Piper Training Pipeline (z170n — GTX 1080 Ti)

An alternative voice training path using the **Piper** TTS engine. Deployed via `deploy_raphael_train_z170n.yml`:

- Clones `rhasspy/piper` from GitHub
- Installs a full ML stack: PyTorch Lightning, librosa, demucs, speechbrain, faster-whisper, ONNX Runtime
- Downloads `en_US-amy-medium` base checkpoint for transfer learning
- Builds the `monotonic_align` Cython extension required for VITS training
- Includes a `run_training.sh` wrapper that **pauses llama-server** during training to free GPU VRAM, then resumes it afterward

---

## 3. How It Is Deployed & Wired Together

### Deployment Method

All components are deployed via **Ansible playbooks** from the `homelab-iac` repository:

| Playbook | Target Host | What It Does |
|----------|-------------|--------------|
| `mine-sage-dataset.yml` | `orin-nano` | Copies & runs dataset miner |
| `deploy_raphael_harvester.yml` | `orin-nano` | Deploys harvester + sources.txt |
| `deploy_raphael_train_z170n.yml` | `z170n` | Full Piper training setup |

### Data Flow

```
Raw Episodes
  → Harvester (ffmpeg slice by timestamp)
    → Dataset Miner (UVR vocal isolation + alignment)
      → /opt/raphael-tts-dataset/isolated/
        → run_sage_finetune.py (5-step GPT-SoVITS training)
          → /opt/gpt-sovits/custom_weights/
            → raphael-tts systemd service (inference on :9880)
              → nightly_tts_trainer.py (eval loop)
                → retrain if quality drops
```

### Key Ports & Services

- **Inference API:** `127.0.0.1:9880` on orin-nano (GPT-SoVITS HTTP server)
- **systemd unit:** `raphael-tts` — manages the inference process lifecycle; restarted after each successful retrain
- **GPU contention management:** On z170n, `run_training.sh` stops llama-server before Piper training and restarts it after, preventing VRAM conflicts

### State & History

- **`state.json`** (`/opt/

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 09:06 AM EST.*
