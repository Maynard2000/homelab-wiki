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

---

## 2. What Each Component Does

### `filter_pure_sage.py` — Dataset Filtering & Cleaning

This script is the quality gate. It processes every `.wav` in `/opt/raphael-tts-dataset/raw/` through a multi-stage filter:

1. **Duration gate** — Discards clips shorter than 2.2 s or longer than 12.0 s (too short to be useful training data, too long for single-utterance finetuning).
2. **Transcription** — Runs `faster-whisper` (`small.en` model, CPU int8) with word-level timestamps and VAD filtering to get a text transcript.
3. **SAGE dialogue match** — A regex (`SAGE_START_RE`) checks whether the transcript begins with canonical Great Sage phrases: *"notice"*, *"answer"*, *"confirmed"*, *"understood"*, *"report"*, *"warning"*, *"affirmative"*, *"negative"*, *"unique skill"*, *"extra skill"*, *"analysis"*, *"announcement"*, etc.
4. **Rimuru noise rejection** — A second regex (`RIMURU_NOISE_RE`) rejects any clip containing casual/human dialogue markers (*"gonna"*, *"dude"*, *"heck"*, *"slime"*, *"baldi"*, etc.) to ensure only Great Sage–style speech survives.
5. **Vocal separation** — Passing clips are run through `audio_separator` using the `UVR-MDX-NET-Inst_HQ_3.onnx` model to extract the clean vocal stem, discarding instrumental/background stems.
6. **Audio normalization** — `ffmpeg` applies a highpass at 85 Hz, FFT denoise (`afftdn=nf=-25`), and loudness normalization (`loudnorm=I=-16:TP=-1.5:LRA=7`), then resamples to 32 kHz mono PCM s16le.
7. **Manifest output** — Writes `pure_sage_manifest.json` to `/opt/raphael-tts-dataset/pure_sage/` with each clip's raw path, duration, transcript, and cleaned file path.

### `run_sage_finetune.py` — GPT-SoVITS v2 Finetuning

This script drives the full finetuning pipeline in five steps:

1. **Clip preparation** — Takes eight curated clips (hardcoded in the `CLIPS` list with their expected transcripts), applies an 80 Hz highpass via `ffmpeg`, resamples to 32 kHz mono, and writes them to `/opt/raphael-tts-dataset/train_sage/wavs/`.
2. **Training list generation** — Builds `train.list` in GPT-SoVITS format: `path|speaker|language|transcript`.
3. **Feature extraction** — Runs GPT-SoVITS's data preparation to extract phonemes and BERT/HuBERT features from the prepared wavs.
4. **S2 finetuning** — Finetunes the S2 generator and discriminator starting from the pretrained `s2G2333k.pth` / `s2D2333k.pth` checkpoints, using the v2 config (`configs/s2.json`).
5. **Weight export** — Copies the resulting finetuned checkpoints to `/opt/gpt-sovits/custom_weights/`.

All subprocesses run with `PYTHONPATH` set to include both the repo root and `GPT_SoVITS/`, using the dedicated GPT-SoVITS venv (`/opt/gpt-sovits/venv/bin/python3`).

### `mine-sage-dataset.yml` — Ansible Orchestration

This playbook automates dataset mining on the Orin Nano:

- **Target**: `orin-nano` host
- **Deploys** `mine_and_align_sage.py` to `/opt/raphael-tts-dataset/` (mode `0755`)
- **Executes** the script using the dataset venv (`/opt/raphael-tts-dataset/venv/bin/python`)
- **Reports** the mining summary from stdout

### `deploy_raphael_harvester.yml` — Incremental Batch Harvester

This playbook deploys a `harvest_dataset.py` script and a `sources.txt` file containing episode URLs and timestamp ranges for automated audio harvesting. The harvester uses `ffmpeg` silence-slicing to extract candidate clips from source media.

---

## 3. How It's Wired Together

### Data Flow

```
Raw .wav files
  └─ /opt/raphael-tts-dataset/raw/
       │
       ▼  filter_pure_sage.py
       │  (whisper → regex filter → UVR separation → ffmpeg normalize)
       │
  Clean vocal clips + manifest
  └─ /opt/raphael-tts-dataset/pure_sage/
       │
       ▼  run_sage_finetune.py
       │  (ffmpeg prep → train.list → feature extraction → S2 finetune)
       │
  Finetuned checkpoints
  └─ /opt/gpt-sovits/custom_weights/
```

### Key Paths & Dependencies

| Resource | Location |
|----------|----------|
| Dataset scripts | `/opt/raphael-tts-dataset/` |
| GPT-SoVITS code | `/opt/gpt-sovits/repo/GPT_SoVITS/` |
| S2 config | `GPT_SoVITS/configs/s2.json` |
| Training logs | `/opt/raphael-tts-dataset/train_sage/logs/raphael_sage/` |

### Deployment Model

- **Ansible playbooks** (`mine-sage-dataset.yml`, `deploy_raphael_harvester.yml`) handle script deployment and execution on the Orin Nano.
- **Python scripts** (`

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 03:42 PM EST.*
