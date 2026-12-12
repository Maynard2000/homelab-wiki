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
| systemd: `raphael-tts` | `orin-nano` | Inference service (stopped during training) |
| systemd: `gpt-sovits-backend` | `orin-nano` | Backend API (stopped during training) |

---

## 2. What Each Service/Component Does

### GPT-SoVITS v2 (Primary Engine — `orin-nano`)

GPT-SoVITS is a few-shot voice cloning and TTS system. It takes a short reference audio clip and a text prompt, then synthesizes speech matching the reference speaker's timbre and cadence. The homelab fine-tunes it on eight verified Great Sage clips to produce a dedicated character voice.

### Dataset Miner & Aligner (`mine_and_align_sage.py`)

Scrapes or locates Great Sage dialogue clips from source audio, isolates vocals using UVR-MDX-NET, and strictly aligns transcripts to audio segments. Deployed via the `mine-sage-dataset.yml` Ansible playbook.

### Nightly Trainer (`nightly_tts_trainer.py`)

The autonomous optimizer that runs nightly. Its workflow:

1. **Evaluate** — Sends benchmark prompts to the live GPT-SoVITS inference endpoint on `127.0.0.1:9880`, generating candidate WAVs.
2. **Score** — Extracts 20-bin MFCC profiles (mean + std, L2-normalized) from both reference and candidate audio using `librosa`, then computes cosine similarity.
3. **Decide** — Compares scores against stored state in `nightly_eval/state.json` and appends to `history.jsonl`.
4. **Retrain** — If quality has degraded or new verified clips are available, triggers fine-tuning and backs up previous weights to `backup_prev/`.

### Fine-Tune Runner (`run_sage_finetune.py`)

A five-stage pipeline executed inside the GPT-SoVITS repo:

- **[1/5]** Extract phonemes & BERT features (Chinese-RoBERTa-wwm-ext-large + HuBERT)
- **[2/5]** Prepare S2 (semantic token) training data
- **[3/5]** Train S2G (generator) from pretrained `s2G2333k.pth`
- **[4/5]** Train S2D (discriminator) from pretrained `s2D2333k.pth`
- **[5/5]** Export final weights to `/opt/gpt-sovits/custom_weights`

All clips are preprocessed with `ffmpeg` (highpass 80 Hz, 32 kHz mono PCM S16LE) before training.

### Piper Training Pipeline (`z170n`)

A secondary/alternative TTS path using the Piper engine (VITS-based). Deployed via `deploy_raphael_train_z170n.yml`. It:

- Installs system audio deps (`ffmpeg`, `espeak-ng`, `libsndfile1`)
- Clones the Piper repo and builds the `monotonic_align` Cython extension
- Downloads the `en_US-amy-medium` base checkpoint for transfer learning
- Deploys a `run_training.sh` wrapper that **pauses `llama-server`** during training to free GPU VRAM

---

## 3. How It Is Deployed & Wired Together

### Ansible Playbooks (IaC)

| Playbook | Target | Purpose |
|----------|--------|---------|
| `finetune-gpt-sovits.yml` | `orin-nano` | Stops inference services, copies `run_sage_finetune.py`, executes training |
| `mine-sage-dataset.yml` | `orin-nano` | Deploys and runs the dataset miner/aligner |
| `deploy_raphael_train_z170n.yml` | `z170n` | Full Piper environment setup + training runner |
| `fix_jetson_units.yml` | `orin-nano` | Repairs nightly TTS training environment |

### Data Flow

```
Source Audio → mine_and_align_sage.py → /opt/raphael-tts-dataset/isolated/
                                              ↓
              run_sage_finetune.py (ffmpeg prep → train.list → 5-stage training)
                                              ↓
              /opt/gpt-sovits/custom_weights/  ←→  backup_prev/
                                              ↓
              raphael-tts systemd service (inference on :9880)
                                              ↓
              nightly_tts_trainer.py (eval loop → retrain if degraded)
```

### Key Ports & Services

- **GPT-SoVITS inference API**: `127.0.0.1:9880` on `orin-nano` (localhost only)
- **Training memory management**: The `finetune-gpt-sovits.yml` playbook explicitly stops `raphael-tts` and `gpt-sovits-backend` systemd units before training to free the Orin Nano's unified memory
- **z170n VRAM management**: `run_training.sh` detects and pauses `llama-server` before Piper training begins

### State & History Tracking

- `nightly_eval/state.json` — Current best score and model version
- `nightly_eval/history.jsonl` — Append-only log of all nightly evaluation runs (timestamp, score, action taken)

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 03:44 PM EST.*
