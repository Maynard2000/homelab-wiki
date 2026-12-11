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

This script scans every `.wav` in `/opt/raphael-tts-dataset/raw/` and decides whether it sounds like Great Sage or not.

1. **Duration gate** — clips shorter than 2.2 s or longer than 12.0 s are skipped immediately.
2. **Transcription** — each surviving clip is run through **Faster Whisper** (`small.en` model, CPU, int8 quantisation) with word-level timestamps and VAD filtering.
3. **Regex classification** — the transcript is tested against two regexes:
   - `SAGE_START_RE` — matches Great Sage's signature opening phrases ("Notice…", "Answer…", "Confirmed…", "Analysis…", "Warning…", etc.).
   - `RIMURU_NOISE_RE` — rejects clips containing Rimuru-voice filler ("gonna", "dude", "awesome", "heck", etc.).
4. **Vocal separation** — matched clips are passed through **UVR-MDX-NET-Inst_HQ_3** (via the `audio-separator` library) to strip background music/effects, keeping only the vocal stem.
5. **Audio cleaning** — each isolated vocal is processed with **ffmpeg**:
   - `highpass=f=85` — removes sub-bass rumble
   - `afftdn=nf=-25` — FFT-based denoise
   - `loudnorm=I=-16:TP=-1.5:LRA=7` — EBU R128 loudness normalisation
   - Output: 32 kHz, mono, 16-bit PCM WAV
6. **Manifest** — all curated clips are written to `pure_sage_manifest.json` with source path, duration, and transcript.

### Stage B: Dataset Mining & Alignment (`mine_and_align_sage.py`)

Deployed via the `mine-sage-dataset.yml` Ansible playbook. This script performs a stricter pass:

- Targets a known set of **anchor clip IDs** (`0008`, `0009`, `0021`, `0026`, `0038`, `0113`, `0134`, `0161`) — verified Great Sage lines.
- Produces `verified_sage_dataset.json` and `sage_train.list` in the training directory.
- Aligns transcripts precisely to audio segments for training fidelity.

The Ansible playbook copies the script to the Orin Nano and runs it inside the dataset venv, then prints the mining summary.

### Stage C: Finetuning (`run_sage_finetune.py`)

This script drives the full GPT-SoVITS v2 finetuning loop in five steps:

1. **Prepare wavs** — copies anchor clips from `isolated/` into `train_sage/wavs/`, applies `highpass=f=80`, resamples to 32 kHz mono, and writes `train.list` in GPT-SoVITS format (`path|exp_name|language|text`).
2. **Extract phonemes & BERT features** — runs the S2 feature extraction pipeline using the Chinese RoBERTa text encoder and HuBERT audio encoder.
3. **Finetune S2 generator** — trains the S2 generator (`s2G2333k.pth` as starting point) with the S2 discriminator (`s2D2333k.pth`) for adversarial training.
4. **Finetune S1 BERT** — trains the S1 BERT model (`s1bert25hz` checkpoint) to learn the pitch/duration/energy predictions for the target voice.
5. **Export weights** — saves final checkpoints to `/opt/gpt-sovits/custom_weights/`.

All steps run with `CUDA_VISIBLE_DEVICES=0` (GPU 0 on the Orin Nano), full precision (`is_half=False`), and `PYTHONPATH` set to include both the repo root and `GPT_SoVITS/`.

---

## 3. How It's Wired Together

### Ansible Orchestration

| Playbook | Target Host | What It Does |
|----------|-------------|--------------|
| `mine-sage-dataset.yml` | `orin-nano` | Copies & runs `mine_and_align_sage.py` |
| `inspect-tts-env.yml` | `orin-nano` | Fetches `curate_refs.py` and `filter_pure_sage.py` for inspection |

### Data Flow

```
raw/*.wav
  │
  ▼  filter_pure_sage.py (Whisper + regex + UVR + ffmpeg)
  │
  ├── isolated/*(Vocals)*.wav     ← intermediate stems
  ├── pure_sage/sage_*.wav        ← cleaned clips
  └── pure_sage/pure_sage_manifest.json
  │
  ▼  mine_and_align_sage.py (anchor alignment)
  │
  ├── train_sage/verified_sage_dataset.json
  └── train_sage/sage_train.list
  │
  ▼  run_sage_finetune.py (GPT-SoVITS v2 training)
  │
  ├── train_sage/wavs/sage_*.wav  ← final training wavs
  ├── train_sage/train.list       ← GPT-SoVITS training manifest
  ├── train_sage/logs/raphael_sage/  ← training logs & checkpoints
  └── /opt/gpt-sovits/custom_weights/  ← exported model
```

### Key Dependencies

- **Faster Whisper** (`small.en`, int8 on CPU) — used only during filtering, not training

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 01:39 PM EST.*
