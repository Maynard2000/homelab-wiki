# Raphael Train & Nightly TTS Training Pipeline

## Overview

The Raphael TTS pipeline trains a custom text-to-speech model to replicate the voice of the "Great Sage" character. It runs primarily on **orin-nano** using **GPT-SoVITS v2** as the core engine, with an optional **Piper-based** training path on **z170n** (GTX 1080 Ti). An autonomous nightly optimizer incrementally improves voice quality by evaluating output against benchmark prompts, comparing MFCC profiles, and retraining on verified clips.

---

## 1. What Is Installed & Configured

| Component | Host | Path |
|---------|------|------|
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
| Piper training pipeline | `z170n` | `/opt/raphael-train` |
| Piper venv | `z170n` | `/opt/raphael-train/.venv` |
| Piper base checkpoint | `z170n` | `/opt/raphael-train/base_ckpt/amy_medium.ckpt` |
| systemd: `raphael-tts` | `orin-nano` | — |

---

## 2. What Each Service Does

### GPT-SoVITS v2 (Primary Engine — orin-nano)

The main TTS engine. It uses a two-stage architecture: a **semantic token model** (Stage 1) converts text to discrete tokens, and an **acoustic model** (Stage 2) converts those tokens into a waveform. The custom weights in `/opt/gpt-sovits/custom_weights` are fine-tuned on Great Sage voice clips so the model speaks in-character.

- **Inference endpoint:** `orin-nano:9880` — accepts HTTP POST with text, reference audio, and generation parameters (top_k, top_p, temperature).
- **Kokoro-82M** also runs on `orin-nano:8880` for lightweight real-time synthesis with custom DSP (pitch-lift, pre-emphasis, multi-tap stereo comb filtering via `raphael_dsp.json`).

### Nightly Trainer (`nightly_tts_trainer.py`)

An autonomous script that runs on a nightly schedule. Its workflow:

1. **Synthesize benchmark prompts** — sends three fixed "Great Sage" lines to the inference endpoint at `127.0.0.1:9880`.
2. **Evaluate quality** — extracts 20-bin MFCC profiles (mean + std, L2-normalized) from each candidate output and compares them against a reference clip using cosine similarity.
3. **Score and decide** — writes results to `nightly_eval/state.json` and appends to `nightly_eval/history.jsonl`. If quality degrades or a new verified clip is available, it triggers retraining.
4. **Retrain** — invokes the fine-tune pipeline on newly verified clips, backs up previous weights to `backup_prev`, and installs new weights.

### Fine-Tune Runner (`run_sage_finetune.py`)

A five-step pipeline executed on orin-nano:

1. **Prepare wavs** — copies isolated vocal clips from `/opt/raphael-tts-dataset/isolated`, applies highpass filter at 80 Hz, resamples to 32 kHz mono PCM.
2. **Extract phonemes & BERT features** — runs GPT-SoVITS feature extraction using `chinese-roberta-wwm-ext-large` and `chinese-hubert-base` pretrained models.
3. **Train Stage 1** (semantic) — fine-tunes from `s1bert25hz-5kh-longer` checkpoint.
4. **Train Stage 2** (acoustic) — fine-tunes from `s2G2333k` / `s2D2333k` checkpoints.
5. **Export weights** — copies final `.pth` files to `/opt/gpt-sovits/custom_weights`.

All training uses `CUDA_VISIBLE_DEVICES=0` and the GPT-SoVITS venv at `/opt/gpt-sovits/venv`.

### Dataset Miner (`mine-sage-dataset.yml`)

An Ansible playbook targeting `orin-nano` that deploys and runs `mine_and_align_sage.py`. This script extracts Great Sage vocal lines from source media, aligns transcripts to audio, and populates the isolated clips directory.

### Piper Pipeline (z170n — GTX 1080 Ti)

A secondary training path deployed via `deploy_raphael_train_z170n.yml`. It clones the **rhasspy/piper** repo, builds the `monotonic_align` Cython extension, and downloads the `en_US-amy-medium` base checkpoint for transfer learning. The runner wrapper (`run_training.sh`) pauses `llama-server` during training to free GPU memory.

---

## 3. How It's Wired Together

### Ports & Endpoints

| Service | Host | Port |
|---------|------|------|
| GPT-SoVITS inference | `orin-nano` | `9880` |
| Kokoro-82M (real-time) | `orin-nano` | `8880` |
| Qdrant (RAG vectors) | `orin-nano` | `8002` |

### Data Flow

1. **Source audio** → `mine_and_align_sage.py` extracts isolated vocals → `/opt/raphael-tts-dataset/isolated/`
2. **Isolated clips** → `run_sage_finetune.py` prepares wavs, extracts features, trains S1+S2 → new weights in `/opt/gpt-sovits/custom_weights/`
3. **Nightly loop** → `nightly_tts_trainer.py` hits `127.0.0.1:9880`, scores MFCC similarity, triggers retrain if needed
4. **Inference** → `ai-master` sends text to `orin-nano:8880` (Kokoro) or `9880` (GPT-SoVITS) for speech synthesis
5. **DSP post-processing** → pitch-lift, pre-emphasis, and comb filtering applied via `raphael_dsp.json`

### Deployment

- **orin-nano** components are managed via the `raphael-tts` systemd unit and Ansible playbooks (`mine-sage-dataset.yml`).
- **z170n** Piper pipeline is deployed via `deploy_raphael_train_z170n.yml` with full dependency installation, venv creation, and checkpoint download.
- Both paths feed into the same custom weights directory, allowing the homelab to use whichever engine produces the best output for

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 02:43 PM EST.*
