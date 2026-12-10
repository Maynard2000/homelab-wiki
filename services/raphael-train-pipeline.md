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

The main TTS engine. It uses a two-stage architecture:

- **Stage 1 (s1):** BERT-based text encoder that maps input text to a semantic representation. Uses `chinese-roberta-wwm-ext-large` and `chinese-hubert-base` pretrained models.
- **Stage 2 (s2):** VITS-based acoustic model that generates the waveform from the semantic representation, conditioned on a reference audio clip for voice cloning.

The custom weights in `/opt/gpt-sovits/custom_weights` are fine-tuned specifically for the Great Sage voice. The previous generation is backed up to `backup_prev/` before each new training cycle overwrites it.

### Nightly TTS Trainer (`nightly_tts_trainer.py`)

An autonomous quality-improvement loop that runs on a schedule. Its workflow:

1. **Evaluate** — Sends three benchmark prompts to the local GPT-SoVITS inference server (`127.0.0.1:9880`) and captures candidate WAVs.
2. **Score** — Extracts 20-bin MFCC profiles (mean + std, L2-normalized) from both the reference clips and candidate outputs using `librosa`. Compares cosine similarity between reference and generated profiles.
3. **Decide** — If quality has degraded or a new verified clip is available, triggers retraining.
4. **Retrain** — Invokes the fine-tune pipeline on the updated dataset.
5. **Log** — Appends results to `nightly_eval/history.jsonl` and updates `nightly_eval/state.json`.

The script uses a curated set of **verified clips** (IDs 0008, 0009, 0021, 0026, 0038, 0113, 0134, 0161) with known-good transcripts for strict alignment.

### Fine-Tune Runner (`run_sage_finetune.py`)

A five-step training pipeline executed on orin-nano's GPU:

1. **Prepare wavs** — Trims isolated vocal clips with ffmpeg (highpass 80 Hz, 32 kHz mono PCM), writes `train.list`.
2. **Extract phonemes & BERT features** — Runs GPT-SoVITS feature extraction with pretrained s1/s2 checkpoints.
3. **Train s2 (acoustic model)** — Fine-tunes the VITS decoder on the Sage voice data.
4. **Train s1 (text encoder)** — Fine-tunes the BERT text-to-semantic mapping.
5. **Export weights** — Copies final `.pth`/`.ckpt` files to `/opt/gpt-sovits/custom_weights`.

All steps run with `CUDA_VISIBLE_DEVICES=0`, full precision (`is_half=False`), and version `v2`.

### Dataset Miner (`mine-sage-dataset.yml`)

An Ansible playbook that deploys `mine_and_align_sage.py` to orin-nano and runs it. This script extracts new Great Sage vocal clips from source media, aligns them against known transcripts, and populates the isolated clips directory for future training rounds.

### Piper Training Pipeline (z170n)

A secondary/alternative TTS path deployed via `deploy_raphael_train_z170n.yml`. It:

- Clones the [Piper repo](https://github.com/rhasspy/piper.git) into `/opt/raphael-train/piper`
- Creates a venv with the full ML/audio stack (numpy, scipy, librosa, demucs, speechbrain, faster-whisper, pytorch-lightning, onnxruntime)
- Builds the `monotonic_align` Cython extension required for VITS training
- Downloads the `en_US-amy-medium` base checkpoint for transfer learning
- Deploys a `run_training.sh` wrapper that **pauses llama-server** during training to free GPU VRAM, then resumes it afterward

---

## 3. How It's Deployed & Wired Together

### Deployment Method

| Playbook | Target | Purpose |
|----------|--------|---------|
| `mine-sage-dataset.yml` | `orin-nano` | Deploy & run dataset miner |
| `deploy_raphael_train_z170n.yml` | `z170n` | Full Piper training setup |

Both are standard Ansible playbooks run from the control node. The z170n playbook uses `become: true` for system package installs and drops privileges to the `maynard` user for pip/git operations.

### Data Flow

```
Source media → mine_and_align_sage.py → /opt/raphael-tts-dataset/isolated/
                                              ↓
                    run_sage_finetune.py (ffmpeg trim → train.list)
                                              ↓
                    /opt/raphael-tts-dataset/train_sage/wavs/
                                              ↓
                    GPT-SoVITS s2 + s1 training → custom_weights/
                                              ↓
                    Inference server on 127.0.0.1:9880
                                              ↓
                    nightly_tts_trainer.py evaluates → retrain if needed
```

### Key Ports & Endpoints

- **GPT-SoVITS inference:** `127.0.0.1:9880` (local HTTP API on orin-nano)
- **Training:** GPU-only, no network ports exposed

### systemd

The `raphael-tts` service on orin-nano manages

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 10:12 PM EST.*
