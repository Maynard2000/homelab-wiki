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

### GPT-SoVITS v2 (Primary Engine — `orin-nano`)

GPT-SoVITS is a zero-shot / few-shot TTS system that combines a GPT-style language model for prosody with a SoVITS (SoftVC VITS) vocoder for waveform generation. In this homelab it is fine-tuned on eight verified Great Sage voice clips to produce a character-accurate speech model.

- **`mine_and_align_sage.py`** — Mines raw audio sources, isolates vocals via UVR-MDX-NET, and performs strict transcript alignment so each clip is paired with its exact text.
- **`run_sage_finetune.py`** — Orchestrates the full 5-step fine-tuning pipeline: phoneme/BERT feature extraction, S2 data prep, S2 model training, S1 model training, and weight export to `/opt/gpt-sovits/custom_weights`.
- **`nightly_tts_trainer.py`** — The autonomous nightly optimizer. It synthesizes benchmark prompts, extracts MFCC profiles from both reference and candidate audio, computes cosine similarity, and triggers retraining only when quality degrades below threshold.

### Piper Training Pipeline (Secondary — `z170n`)

Piper is a fast, lightweight neural TTS engine. The homelab maintains a Piper training path on **z170n** (GTX 1080 Ti) as a backup/alternative voice. It uses transfer learning from the `en_US-amy-medium` base checkpoint. The deployment playbook (`deploy_raphael_train_z170n.yml`) installs the full ML stack (PyTorch, librosa, demucs, faster-whisper, speechbrain), clones the Piper repo, builds the `monotonic_align` Cython extension, and deploys a `run_training.sh` wrapper that pauses `llama-server` during training to free VRAM.

### Nightly Evaluation Loop

The `nightly_tts_trainer.py` script runs a closed-loop quality cycle:

1. **Synthesize** — Sends three benchmark prompts to the local GPT-SoVITS inference API at `127.0.0.1:9880`.
2. **Extract MFCC** — Computes 20-dimensional MFCC mean+std vectors (40-dim total) from both reference clips and candidate outputs using `librosa`.
3. **Score** — Calculates cosine similarity between reference and candidate profiles.
4. **Decide** — If quality drops below threshold, triggers `run_sage_finetune.py` for retraining.
5. **Log** — Appends results to `history.jsonl` and updates `state.json` in the nightly eval directory.

---

## 3. How It Is Deployed & Wired Together

### Ansible Playbooks (IaC)

All deployment is declarative via Ansible playbooks in `~/homelab-iac`:

| Playbook | Target | Purpose |
|----------|--------|---------|
| `finetune-gpt-sovits.yml` | `orin-nano` | Stops inference services, copies `run_sage_finetune.py`, runs fine-tuning |
| `mine-sage-dataset.yml` | `orin-nano` | Deploys and executes `mine_and_align_sage.py` |
| `fix_jetson_units.yml` | `orin-nano` | Fixes nightly TTS training environment on Jetson |
| `deploy_raphael_train_z170n.yml` | `z170n` | Full Piper pipeline setup (deps, venv, checkpoint, runner) |

### Data Flow & Ports

- **Inference API**: GPT-SoVITS backend listens on `127.0.0.1:9880` (HTTP). The nightly trainer POSTs synthesis requests with text, reference audio path, and generation parameters (`top_k=5`, `top_p=0.85`, `temperature=0.6`).
- **Memory management**: The `finetune-gpt-sovits.yml` playbook explicitly stops `raphael-tts` and `gpt-sovits-backend` systemd units before training to free the Orin Nano's unified memory.
- **VRAM management on z170n**: The `run_training.sh` wrapper detects if `llama-server` is running, pauses it during Piper training, then resumes it afterward.
- **Weight lifecycle**: New weights are written to `/opt/gpt-sovits/custom_weights`; previous weights are backed up to `backup_prev/` before each training run.
- **Audio preprocessing**: All clips are resampled to 32 kHz mono PCM s16le via `ffmpeg` with highpass filtering at 80 Hz and silence removal.

### Training Pipeline Steps (GPT-SoVITS)

1. Extract phonemes & BERT features (using `chinese-roberta-wwm-ext-large` and `chinese-hubert-base`)
2. Prepare S2 training data
3. Train S2 model (from `s2G2333k.pth` / `s2D2333k.pth` pretrained)
4. Train S1 model (from `s1bert25hz-5kh-longer` checkpoint

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 04:28 AM EST.*
