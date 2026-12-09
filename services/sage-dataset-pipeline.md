# SAGE Dataset Filtering & Finetuning Pipeline

## Overview

This pipeline builds a custom voice model for **Great Sage** (Raphael's persona from *So I'm a Spider, So What?*) using GPT-SoVITS v2. It takes raw audio recordings, filters them to isolate only Great Sage–style dialogue, cleans the audio, and then finetunes a pretrained GPT-SoVITS v2 model on the curated dataset. The entire workflow runs on the **Orin Nano** and is orchestrated via Ansible playbooks and standalone Python scripts.

---

## 1. What Is Installed & Configured

| Component | Path / Location | Purpose |
|-----------|----------------|---------|
| Raw dataset directory | `/opt/raphael-tts-dataset/raw/` | Source `.wav` files (unfiltered) |
| Pure SAGE output | `/opt/raphael-tts-dataset/pure_sage/` | Cleaned vocal clips + manifest |
| Isolated stems | `/opt/raphael-tts-dataset/isolated/` | Intermediate vocal separation |
| Training directory | `/opt/raphael-tts-dataset/train_sage/` | Final wavs, logs, `train.list` |
| Dataset venv | `/opt/raphael-tts-dataset/venv/bin/python` | Python env for dataset scripts |
| GPT-SoVITS repo | `/opt/gpt-sovits/repo/GPT_SoVITS/` | Model code & pretrained weights |
| GPT-SoVITS venv | `/opt/gpt-sovits/venv/bin/python3` | Python env for finetuning |
| Custom weights output | `/opt/gpt-sovits/custom_weights/` | Exported finetuned checkpoints |

**Pretrained model assets** (all under `pretrained_models/` inside the GPT-SoVITS repo):

- `gsv-v2final-pretrained/s2G2333k.pth` — S2 generator checkpoint
- `gsv-v2final-pretrained/s2D2333k.pth` — S2 discriminator checkpoint
- `gsv-v2final-pretrained/s1bert25hz-5kh-longer-epoch=12-step=369668.ckpt` — S1 BERT checkpoint
- `chinese-roberta-wwm-ext-large/` — BERT text encoder
- `chinese-hubert-base/` — HuBERT audio encoder

**ML models loaded at runtime:**

- **UVR-MDX-NET-Inst_HQ_3** (ONNX) — vocal/instrumental separation via `audio_separator`
- **Whisper `small.en`** (CPU, int8) — speech-to-text transcription via `faster_whisper`

---

## 2. What Each Stage Does

### Stage A — Dataset Mining (`mine-sage-dataset.yml`)

An Ansible playbook targets `orin-nano`, copies `mine_and_align_sage.py` into `/opt/raphael-tts-dataset/`, and executes it with the dataset venv. The script harvests candidate clips from source media, aligns transcripts, and populates the raw directory.

### Stage B — Filtering (`filter_pure_sage.py`)

This script isolates only Great Sage–style dialogue from raw audio:

1. **Duration gate** — skips clips shorter than 2.2 s or longer than 12 s.
2. **Transcription** — runs Whisper `small.en` with word-level timestamps and VAD filtering.
3. **Regex matching** — accepts clips whose transcript starts with Great Sage signature phrases (`notice`, `answer`, `confirmed`, `analysis`, `unique skill`, etc.) and rejects clips containing Rimuru-casual noise words (`gonna`, `dude`, `heck`, `awesome`, etc.).
4. **Vocal separation** — passes matched clips through UVR-MDX-NET-Inst_HQ_3 to extract the vocal stem; instrumental stems are deleted.
5. **Audio cleaning** — applies ffmpeg filters: `highpass=f=85`, `afftdn=nf=-25` (FFT denoise), `loudnorm=I=-16:TP=-1.5:LRA=7`, resampled to 32 kHz mono PCM s16le.
6. **Manifest** — writes `pure_sage_manifest.json` with file paths, durations, and transcripts.

### Stage C — Finetuning (`run_sage_finetune.py`)

A five-step finetuning process using GPT-SoVITS v2:

1. **Prepare training wavs** — copies isolated vocal stems into `train_sage/wavs/`, applies a `highpass=f=80` filter, resamples to 32 kHz mono, and generates `train.list` (pipe-delimited: path | experiment name | language | transcript text).
2. **Extract phonemes & BERT features** — runs GPT-SoVITS data preparation with BERT and HuBERT pretrained models.
3. **Finetune S1** — trains the BERT-based text-to-semantic stage using the S1 checkpoint.
4. **Finetune S2** — trains the semantic-to-mel stage using S2G and S2D checkpoints with `s2.json` config.
5. **Export weights** — saves final checkpoints to `/opt/gpt-sovits/custom_weights/`.

The script sets `PYTHONPATH` to include both the repo root and `GPT_SoVITS/` directory, runs all subprocesses from within `GPT_SoVITS/`, and uses `_CUDA_VISIBLE_DEVICES=0` for GPU selection.

---

## 3. How It's Wired Together

### Data Flow

```
raw/*.wav
  → filter_pure_sage.py
    → isolated/ (vocal stems)
    → pure_sage/*.wav + pure_sage_manifest.json
      → run_sage_finetune.py
        → train_sage/wavs/ + train.list
        → train_sage/logs/raphael_sage/
        → /opt/gpt-sovits/custom_weights/
```

### Deployment Mechanism

| Method | Target | Details |
|--------|--------|---------|
| Ansible playbook | `orin-nano` | `mine-sage-dataset.yml` deploys & runs miner |
| Ansible playbook | `orin-nano` | `deploy_raphael_harvester.yml` deploys batch harvester + ffmpeg silence-slicer |
| Standalone scripts | Orin Nano filesystem | `filter_pure_sage.py`, `run_sage_finetune.py` |

### Key Configuration Details

- **Experiment name:** `raphael_sage`
- **Training list format:** `<wav_path>|raphael_sage|en|<transcript>`
- **Audio format for training:** 32 kHz, mono, PCM s16le WAV
- **Finetuning mode:** full (not half-precision; `is_half=False`)
- **GSV version:** v2
- **S2 config:** `configs/s2.json`

The pipeline is fully self-contained on the Orin Nano—no external services or network calls are required beyond initial model downloads. All intermediate artifacts persist on disk, allowing incremental re-runs of individual stages.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 03:17 AM EST.*
