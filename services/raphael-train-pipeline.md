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

### GPT-SoVITS v2 (Primary Engine)

GPT-SoVITS is a few-shot voice cloning TTS system. It takes a short reference audio clip and a text prompt, then synthesizes speech matching the reference speaker's timbre and prosody. The pipeline fine-tunes the model on eight verified Great Sage vocal clips (IDs `0008` through `0161`) extracted from anime source material using UVR-MDX-NET vocal isolation.

### Dataset Miner & Aligner (`mine_and_align_sage.py`)

Scrapes and aligns Great Sage dialogue transcripts against isolated vocal stems. It produces a strict clip-to-text mapping so the training pipeline knows exactly what words each audio file contains. Deployed via the `mine-sage-dataset.yml` Ansible playbook.

### Fine-Tune Runner (`run_sage_finetune.py`)

Executes the full 5-step GPT-SoVITS v2 training sequence:

1. **Phoneme & BERT feature extraction** — converts text to phoneme tokens using Chinese-RoBERTa-wwm-ext-large and extracts HuBERT features from audio.
2. **S1 (semantic token) training** — trains the BERT-based text-to-semantic-token model.
3. **S2 (acoustic model) training** — trains the G2/D2 adversarial pair that maps semantic tokens to mel-spectrograms.
4. **Vocoder synthesis** — generates final waveforms.
5. **Weight export** — copies final `.pth` checkpoints to `/opt/gpt-sovits/custom_weights`.

### Nightly Trainer (`nightly_tts_trainer.py`)

The autonomous improvement loop:

- **Evaluates** current model output against three benchmark prompts via the local GPT-SoVITS API at `127.0.0.1:9880`.
- **Extracts MFCC profiles** (20 coefficients, mean + std, L2-normalized) from both reference and candidate wavs using `librosa`.
- **Compares cosine similarity** between reference and generated MFCC vectors.
- **Retrains** if quality drops below threshold, backing up previous weights to `backup_prev/`.
- **Logs** state to `state.json` and appends to `history.jsonl` for trend analysis.

### Piper Training Path (Secondary, `z170n`)

A lighter-weight alternative using the Piper TTS framework. The `deploy_raphael_train_z170n.yml` playbook:

- Installs system dependencies (ffmpeg, espeak-ng, libsndfile, build-essential).
- Clones the Piper repo and installs `piper-train` with the monotonic alignment Cython extension.
- Downloads the `en_US-amy-medium` base checkpoint for transfer learning.
- Deploys a `run_training.sh` wrapper that pauses `llama-server` during training to free GPU VRAM.

---

## 3. How It Is Deployed & Wired Together

### Ansible Playbooks (IaC)

| Playbook | Target | Purpose |
|----------|--------|---------|
| `finetune-gpt-sovits.yml` | `orin-nano` | Stops inference services, copies `run_sage_finetune.py`, executes training |
| `mine-sage-dataset.yml` | `orin-nano` | Deploys and runs the dataset miner/aligner |
| `fix_jetson_units.yml` | `orin-nano` | Repairs nightly TTS training environment |
| `deploy_raphael_train_z170n.yml` | `z170n` | Full Piper pipeline setup from scratch |

### Data Flow

1. **Source audio** → UVR-MDX-NET isolates vocals → stored in `/opt/raphael-tts-dataset/isolated/`
2. **Miner** aligns transcripts → writes `train.list` mapping wav paths to text
3. **Fine-tune runner** preprocesses wavs (highpass 80 Hz, resample to 32 kHz mono PCM S16LE) → runs 5-step training → exports weights
4. **Nightly optimizer** calls inference API on port `9880`, evaluates MFCC similarity, triggers retraining if needed
5. **Weight promotion** — new weights land in `custom_weights/`, previous backed up to `backup_prev/`

### Memory & Service Coordination

The Orin Nano uses unified memory (CPU + GPU shared). Before training, the `finetune-gpt-sovits.yml` playbook stops both `raphael-tts` and `gpt-sovits-backend` systemd units to free VRAM. On `z170n`, the `run_training.sh` wrapper similarly pauses `llama-server` during Piper training to avoid OOM conditions.

### Key Ports & Endpoints

- **GPT-SoVITS inference API**: `127.0.0.1:9880` (local only, used by nightly evaluator)
- **Training**: No network ports — runs as a local subprocess via `subprocess.run()` with `PYTHONPATH` set to the repo root.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 09:25 AM EST.*
