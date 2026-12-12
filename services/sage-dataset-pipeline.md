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

## 2. What Each Script & Playbook Does

### `filter_pure_sage.py` — Dataset Curation

This script is the **quality gate** of the pipeline. It reads every `.wav` file from `/opt/raphael-tts-dataset/raw/` and applies a multi-stage filter:

1. **Duration filter** — Discards clips shorter than 2.2 s or longer than 12.0 s.
2. **STT transcription** — Runs **Faster Whisper** (`small.en` model, CPU int8) with word-level timestamps and VAD filtering to get a text transcript.
3. **Regex persona matching** — Two opposing regexes decide keep/discard:
   - `SAGE_START_RE` — Matches canonical Great Sage speech patterns: *"notice"*, *"confirmed"*, *"analysis"*, *"acquisition"*, *"warning"*, etc.
   - `RIMURU_NOISE_RE` — Rejects clips containing Rimuru-voice or casual filler words: *"gonna"*, *"dude"*, *"awesome"*, *"heck"*, etc.
4. **Vocal separation** — Passing clips are run through **UVR-MDX-NET-Inst_HQ_3** (via `audio-separator`) to isolate the vocal stem from background music/noise.
5. **Audio cleaning** — `ffmpeg` applies a highpass at 85 Hz, FFT denoise (`afftdn`), and loudness normalization (`loudnorm=I=-16:TP=-1.5:LRA=7`), then resamples to **32 kHz mono PCM s16le**.
6. **Manifest output** — Writes `pure_sage_manifest.json` with file paths, durations, and transcripts.

### `mine_and_align_sage.py` — Autonomous Mining & Alignment

Deployed via the **`mine-sage-dataset.yml`** Ansible playbook. This script performs strict transcript-to-audio alignment against a set of **anchor clip IDs** (`0008`, `0009`, `0021`, `0026`, `0038`, `0113`, `0134`, `0161`). It produces:

- `verified_sage_dataset.json` — A verified manifest with exact text-audio pairs.
- `sage_train.list` — A GPT-SoVITS-compatible training list.

The playbook copies the script to the Orin Nano and executes it using the dataset venv.

### `run_sage_finetune.py` — Model Finetuning

This is the **training orchestrator**. It runs a 5-step finetuning process:

1. **Prepare wavs** — Copies isolated vocal stems for the 8 anchor clips, applies highpass at 80 Hz, resamples to 32 kHz mono, and writes `train.list` in GPT-SoVITS format (`path|speaker|language|text`).
2. **Extract phonemes & BERT features** — Runs GPT-SoVITS's feature extraction pipeline using the Chinese RoBERTa text encoder and HuBERT audio encoder.
3. **Finetune S1 (BERT/phoneme model)** — Trains the S1 BERT checkpoint on the curated text-audio pairs.
4. **Finetune S2 (generator + discriminator)** — Trains the S2 generator (`s2G2333k.pth`) and discriminator (`s2D2333k.pth`) using the `s2.json` config.
5. **Export custom weights** — Saves finetuned checkpoints to `/opt/gpt-sovits/custom_weights/`.

All steps run with `CUDA_VISIBLE_DEVICES=0` (GPU 0 on the Orin Nano) and use `PYTHONPATH` pointing to the GPT-SoVITS repo.

### `inspect-tts-env.yml` — Inspection Playbook

A diagnostic playbook that **fetches** `curate_refs.py` and `filter_pure_sage.py` from the Orin Nano back to the control node for review. Useful for auditing the current state of dataset scripts without SSH-ing in.

---

## 3. How It's Wired Together

### Data Flow

```
raw/*.wav
  │
  ▼
filter_pure_sage.py ──► isolated/ (vocal stems)
  │                      │
  ▼                      ▼
pure_sage/          mine_and_align_sage.py
  │                      │
  ▼                      ▼
pure_sage_manifest   train_sage/verified_sage_dataset.json
                     train_sage/sage_train.list
                            │
                            ▼
                     run_sage_finetune.py
                            │
                            ▼
                     custom_weights/ (finetuned model)
```

### Ansible Orchestration

| Playbook | Target Host | Action |
|----------|-------------|--------|
| `mine-sage-dataset.yml` | `orin-nano` | Copy + run mining script |
| `inspect-tts-env.yml` | `orin-nano` | Fetch scripts for review |

### Key Technical Details

- **Two separate Python venvs** isolate dataset tooling (Whisper, audio-separator, numpy) from the finetuning environment (PyTorch, GPT-SoVITS internals).
- **FFmpeg** is used at two stages: once during filtering (aggressive cleaning + loudnorm) and once during finetuning prep (lighter highpass only).
- **Audio format** is standardized to **32 kHz, mono, 16-bit PCM** throughout — this is GPT-SoVITS v2's expected input format.
- The **anchor clips** are a hardcoded set of 8 known Great Sage lines used as ground-truth training pairs, ensuring the model learns the distinctive cadence and vocabulary.
- The finetuning script sets `

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 04:53 AM EST.*
