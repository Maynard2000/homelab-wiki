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

1. **Duration gate** — discards clips shorter than 2.2 s or longer than 12.0 s.
2. **STT transcription** — runs **Faster-Whisper** (`small.en`, CPU int8) with word-level timestamps and VAD filtering to get a text transcript.
3. **Regex persona match** — two regexes do the heavy lifting:
   - `SAGE_START_RE` — the transcript must *start* with a Great Sage signature phrase ("Notice", "Answer", "Confirmed", "Analysis", "Warning", etc.).
   - `RIMURU_NOISE_RE` — the transcript must *not* contain casual/human filler ("gonna", "dude", "awesome", "heck", etc.).
4. **Vocal separation** — matched clips are passed through **UVR-MDX-NET-Inst_HQ_3** (via the `audio-separator` library) to strip background music/noise, keeping only the vocal stem.
5. **Audio cleaning** — `ffmpeg` applies a highpass at 85 Hz, FFT denoise (`afftdn`), and loudness normalization (`loudnorm I=-16:TP=-1.5:LRA=7`), then resamples to 32 kHz mono PCM s16le.
6. **Manifest** — writes `pure_sage_manifest.json` with file paths, durations, and transcripts.

### Stage B: Dataset Mining & Alignment (`mine_and_align_sage.py`)

Deployed and executed via the **`mine-sage-dataset.yml`** Ansible playbook. This script:

- Targets a curated set of **anchor clip IDs** (`0008`, `0009`, `0021`, `0026`, `0038`, `0113`, `0134`, `0161`) — known Great Sage lines.
- Performs strict transcript alignment against expected reference text.
- Outputs `verified_sage_dataset.json` and `sage_train.list` into `/opt/raphael-tts-dataset/train_sage/`.

The Ansible playbook copies the script to the Orin Nano, runs it with the dataset venv, and prints the mining summary.

### Stage C: Finetuning (`run_sage_finetune.py`)

This script orchestrates the full GPT-SoVITS v2 finetuning in five steps:

1. **Prepare wavs** — copies anchor clips from `isolated/` into `train_sage/wavs/`, applies highpass at 80 Hz, resamples to 32 kHz mono, and writes `train.list` (pipe-delimited: path | experiment name | language | reference text).
2. **Extract phonemes & BERT features** — runs the GPT-SoVITS preprocessing pipeline with the Chinese RoBERTa text encoder and HuBERT audio encoder.
3. **Finetune S1** — trains the BERT-based semantic token predictor.
4. **Finetune S2** — trains the VITS-based generator (with discriminator) using the S2 config (`configs/s2.json`).
5. **Export weights** — saves finetuned checkpoints to `/opt/gpt-sovits/custom_weights/`.

All steps run with `PYTHONPATH` set to include both the repo root and `GPT_SoVITS/`, using the dedicated GPT-SoVITS venv.

---

## 3. How It Is Wired Together

### Ansible Playbooks

| Playbook | Target Host | Action |
|----------|-------------|--------|
| `mine-sage-dataset.yml` | `orin-nano` | Copy + run `mine_and_align_sage.py` |
| `inspect-tts-env.yml` | `orin-nano` | Fetch `curate_refs.py` & `filter_pure_sage.py` to control node |

### Data Flow

```
raw/*.wav
  │
  ▼  filter_pure_sage.py (Whisper STT + regex + UVR + ffmpeg)
pure_sage/sage_*.wav  +  pure_sage_manifest.json
  │
  ▼  mine_and_align_sage.py (anchor alignment)
train_sage/verified_sage_dataset.json  +  sage_train.list
  │
  ▼  run_sage_finetune.py (GPT-SoVITS v2 5-step finetune)
custom_weights/  (exported .pth checkpoints)
```

### Key Technical Details

- **Two separate Python venvs** isolate dataset tooling (Whisper, audio-separator, numpy) from the finetuning stack (PyTorch, GPT-SoVITS internals).
- **`ffmpeg`** is called as a subprocess for all audio resampling and normalization — no Python audio library overhead.
- **Faster-Whisper** runs on CPU with int8 quantization, suitable for the Orin Nano's ARM GPU constraints.
- **UVR-MDX-NET-Inst_HQ_3** is an ONNX model loaded via the `audio-separator` library for high-quality vocal isolation.
- The finetuning script hardcodes eight anchor clips with their exact reference transcripts, ensuring the model learns precise Great Sage phrasing.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **TTS** | Text-to-Speech | The end goal —

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 05:25 PM EST.*
