# SAGE Dataset Filtering & Finetuning Pipeline

## Overview

This pipeline builds a custom voice model for **Great Sage** (Raphael's persona from *So I'm a Spider, So What?*) using **GPT-SoVITS v2**. It takes raw audio recordings, filters them to isolate only Great Sage–style dialogue, cleans the audio, and then finetunes a pretrained GPT-SoVITS v2 model on the curated dataset. The entire workflow runs on the **Orin Nano** and is orchestrated via Ansible playbooks and standalone Python scripts.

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

## 2. Pipeline Stages — What Each Component Does

### Stage A: Raw Audio Filtering (`filter_pure_sage.py`)

This script scans every `.wav` in `/opt/raphael-tts-dataset/raw/` and keeps only clips that sound like Great Sage:

1. **Duration gate** — clips shorter than 2.2 s or longer than 12.0 s are discarded.
2. **STT transcription** — uses **Faster-Whisper** (`small.en` model, CPU int8) with word-level timestamps and VAD filtering to produce a text transcript.
3. **Regex persona matching** — two regexes do the heavy lifting:
   - `SAGE_START_RE` — matches Great Sage's signature opening phrases ("Notice…", "Answer…", "Confirmed…", "Analysis…", "Warning…", etc.).
   - `RIMURU_NOISE_RE` — rejects clips containing Rimuru-era casual language ("gonna", "dude", "awesome", "heck", etc.).
4. **Vocal separation** — matched clips are run through **UVR-MDX-NET-Inst_HQ_3** (via the `audio-separator` library) to strip background music/noise, keeping only the vocal stem.
5. **Audio cleaning** — `ffmpeg` applies a highpass at 85 Hz, FFT denoise (`afftdn`), and loudness normalization (`loudnorm=I=-16:TP=-1.5:LRA=7`), then resamples to 32 kHz mono 16-bit PCM.
6. **Manifest output** — writes `pure_sage_manifest.json` with file paths, durations, and transcripts.

### Stage B: Dataset Mining & Alignment (`mine_and_align_sage.py`)

Deployed via the `mine-sage-dataset.yml` Ansible playbook. This script performs strict transcript-to-audio alignment against a set of **anchor clip IDs** (e.g., `0008`, `0009`, `0021`, `0026`, `0038`, `0113`, `0134`, `0161`). It produces:

- `verified_sage_dataset.json` — a JSON manifest of verified clips with exact text.
- `sage_train.list` — the pipe-delimited training list consumed by GPT-SoVITS.

The Ansible playbook copies the script to the Orin Nano and runs it inside the dataset venv, then prints a mining summary.

### Stage C: Finetuning (`run_sage_finetune.py`)

This is the core training orchestrator. It executes a **5-step pipeline** inside the GPT-SoVITS repo:

1. **Prepare training list** — copies isolated vocal stems from `/opt/raphael-tts-dataset/isolated/`, applies a highpass at 80 Hz via `ffmpeg`, resamples to 32 kHz mono, and writes `train.list` in GPT-SoVITS format (`path|speaker|language|text`).
2. **Extract phonemes & BERT features** — runs GPT-SoVITS's data preparation to tokenize text and extract HuBERT features.
3. **S2 generator finetuning** — trains the S2 generator (`s2G2333k.pth`) using the S2 config (`configs/s2.json`), starting from the pretrained checkpoint.
4. **S2 discriminator training** — trains the S2 discriminator (`s2D2333k.pth`) adversarially.
5. **Export custom weights** — saves finetuned checkpoints to `/opt/gpt-sovits/custom_weights/`.

All steps run with `PYTHONPATH` set to include both the repo root and `GPT_SoVITS/`, using the dedicated GPT-SoVITS venv (`/opt/gpt-sovits/venv/bin/python3`).

---

## 3. How It's Wired Together

### Ansible Playbooks

| Playbook | Target Host | What It Does |
|----------|-------------|--------------|
| `mine-sage-dataset.yml` | `orin-nano` | Copies `mine_and_align_sage.py`, runs it in dataset venv |
| `inspect-tts-env.yml` | `orin-nano` | Fetches `curate_refs.py` and `filter_pure_sage.py` for inspection |

### Data Flow

```
raw/*.wav
  │
  ▼
filter_pure_sage.py ──► isolated/ (vocal stems)
  │                      │
  │                      ▼
  │               mine_and_align_sage.py
  │                      │
  │                      ▼
  │               train_sage/
  │                 ├── verified_sage_dataset.json
  │                 ├── sage_train.list
  │                 └── wavs/sage_*.wav
  │                      │
  │                      ▼
  └──────────────► run_sage_finetune.py
                         │
                         ▼
                  custom_weights/ (finetuned .pth)
```

### Key Technical Details

- **Audio format**: All processed audio is 32 kHz, mono, 16-bit PCM WAV — the format GPT-SoVITS v2 expects.
- **STT model**: Faster-Whisper `small.en` runs on CPU with int8 quantization for efficiency on the Orin Nano's ARM GPU.
- **Vocal separation model**: UVR-MDX-NET-Inst_HQ_3 (ONNX format) — a high-quality instrument/vocal separator.
- **Finetuning**: Full-precision (`is_half=False`) on CUDA device 0, starting from v2final pretrained weights.
- **Experiment name**: `raphael_sage` — logs

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 02:22 AM EST.*
