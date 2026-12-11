# Raphael Train & Nightly TTS Training Pipeline

## Overview

The Raphael TTS pipeline trains a custom text-to-speech model to replicate the voice of the "Great Sage" character. It runs primarily on **orin-nano** using **GPT-SoVITS v2** as the core engine, with an optional **Piper-based** training path on **z170n** (GTX 1080 Ti). An autonomous nightly optimizer incrementally improves voice quality by evaluating output against benchmark prompts, comparing MFCC profiles, and retraining on verified clips.

---

## 1. What Is Installed & Configured

| Component | Host (`IP`) | Path |
|---------|-------------|------|
| GPT-SoVITS v2 repo | `orin-nano` | `/opt/gpt-sovits/repo` |
| GPT-SoVITS venv | `orin-nano` | `/opt/gpt-sovits/venv` |
| Custom weights | `orin-nano` | `/opt/gpt-sovits/custom_weights` |
| Weight backups | `orin-nano` | `/opt/gpt-sovits/custom_weights/backup_prev` |
| Raphael TTS dataset | `orin-nano` | `/opt/raphael-tts-dataset` |
| Dataset venv | `orin-nano` | `/opt/raphael-tts-dataset/venv` |
| Isolated vocal clips | `orin-nano` | `/opt/raphael-tts-dataset/isolated` |
| Training wavs & logs | `orin-nano` | `/opt/raphael-tts-dataset/train_sage` |
| Nightly eval dir | `orin-nano` | `/opt/raphael-tts-dataset/nightly_eval` |
| Autonomous optimizer | `orin-nano` | `/opt/raphael-tts-dataset/train_sage/autonomous_voice_optimizer.py` |
| Nightly trainer script | `orin-nano` | `nightly_tts_trainer.py` |
| Fine-tune runner | `orin-nano` | `run_sage_finetune.py` |
| Dataset miner & aligner | `orin-nano` | `/opt/raphael-tts-dataset/mine_and_align_sage.py` |
| Piper training pipeline | `z170n` | `/opt/raphael-train` |
| Piper venv | `z170n` | `/opt/raphael-train/.venv` |
| Piper base checkpoint | `z170n` | `/opt/raphael-train/base_ckpt/amy_medium.ckpt` |
| systemd: `raphael-tts` | `orin-nano` | inference service (stopped during training) |
| systemd: `gpt-sovits-backend` | `orin-nano` | backend API (stopped during training) |

---

## 2. What Each Service & Component Does

### GPT-SoVITS v2 (Primary Engine — orin-nano)

GPT-SoVITS is a few-shot voice cloning TTS system. It takes a short reference audio clip and a text prompt, then synthesizes speech matching the reference speaker's timbre and cadence. The pipeline fine-tunes the model on eight verified Great Sage vocal clips (IDs `0008` through `0161`) extracted from anime source material.

### Dataset Miner & Aligner (`mine_and_align_sage.py`)

This script mines raw audio sources, runs **UVR-MDX-NET-Inst_HQ_3** vocal separation to isolate clean speech, and performs strict transcript alignment so each clip is paired with its exact text. Output lands in `/opt/raphael-tts-dataset/isolated/`.

### Fine-Tune Runner (`run_sage_finetune.py`)

A five-stage pipeline that:

1. **Prepares wavs** — highpass filter at 80 Hz, resample to 32 kHz mono PCM S16LE via `ffmpeg`
2. **Extracts phonemes & BERT features** — uses `chinese-roberta-wwm-ext-large` for text encoding and `chinese-hubert-base` for audio features
3. **Trains S2 (acoustic model)** — GPT-style decoder predicting mel spectrograms
4. **Trains S1 (duration/length predictor)** — BERT-based model mapping text to phoneme durations
5. **Exports weights** — copies final `.pth` checkpoints to `/opt/gpt-sovits/custom_weights/`

### Nightly Trainer (`nightly_tts_trainer.py`)

The autonomous improvement loop:

- **Evaluates** current model output against three benchmark prompts via the local GPT-SoVITS inference API at `127.0.0.1:9880`
- **Compares MFCC profiles** — extracts 20-coefficient MFCC mean+std vectors from reference and candidate wavs using `librosa`, computes cosine similarity
- **Decides** whether quality has degraded or improved relative to `state.json` history
- **Retrains** on verified clips if improvement is warranted, backing up previous weights to `backup_prev/`
- **Logs** results to `history.jsonl` for trend tracking

### Piper Pipeline (Secondary — z170n)

An alternative TTS path using the **Piper** engine (rhasspy/piper). It clones the repo, installs a full ML stack (PyTorch Lightning, speechbrain, faster-whisper, demucs), downloads the `en_US-amy-medium` base checkpoint for transfer learning, and runs training with a wrapper script that pauses `llama-server` to free GPU VRAM during the training window.

---

## 3. How It Is Deployed & Wired Together

### Ansible Playbooks (IaC)

All deployment is declarative via `~/homelab-iac`:

| Playbook | Target | Purpose |
|----------|--------|---------|
| `mine-sage-dataset.yml` | `orin-nano` | Copy & run dataset miner |
| `finetune-gpt-sovits.yml` | `orin-nano` | Stop services, copy runner, execute fine-tune |
| `fix_jetson_units.yml` | `orin-nano` | Repair nightly training env/systemd units |
| `deploy_raphael_train_z170n.yml` | `z170n` | Full Piper pipeline setup |

### Data Flow

```
Raw anime audio
  → mine_and_align_sage.py (UVR separation + alignment)
    → /opt/raphael-tts-dataset/isolated/*.wav
      → run_sage_finetune.py (ffmpeg prep → BERT/HuBERT features → S2 → S1 → export)
        → /opt/gpt-sovits/custom_weights/*.pth
          → raphael-tts systemd service (inference on :9880)
            → nightly_tts_trainer.py (eval loop → retrain if needed)
```

### Service Coordination

The `finetune-gpt-sovits.yml` playbook explicitly **stops** `raphael-tts` and `gpt-sovits-backend` before training begins, freeing the Orin Nano's unified memory (shared between CPU and GPU). After training completes, weights are swapped and services restart. On `z170n`, the `run_training.sh` wrapper detects whether `llama-server` is running, pauses it during training, and resumes afterward.

### Key Ports & Endpoints

- **GPT-SoVITS inference API**: `127.0.0.1:9880` on `orin-nano` — the nightly trainer POSTs synthesis requests here with `text`, `ref_audio_path`, `top_k`, `top_p`, and `temperature` parameters
- **Training uses CUDA device 0** exclusively (`_CUDA_VISIBLE_DEVICES=0`)

### State & History

- `nightly_eval/state.json` — current best metrics snapshot
- `nightly_eval/history.jsonl` — append-only log of every nightly evaluation run
- `train_sage/logs/raphael_sage/` —

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 04:59 PM EST.*
