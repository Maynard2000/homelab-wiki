# SAGE Dataset Filtering & Finetuning Pipeline

## Overview

This pipeline builds a custom voice model for **Great Sage** (Raphael's persona from *So I'm a Spider, So What?*) using **GPT-SoVITS v2**. It takes raw audio recordings, filters them to isolate only Great Sage–style dialogue, cleans the audio, and then finetunes a pretrained GPT-SoVITS v2 model on the curated dataset. The entire workflow runs on the **Orin Nano** and is orchestrated via Ansible playbooks and standalone Python scripts.

---

## 1. What Is Installed & Configured

| Component | Path / Location | Purpose |
|-----------|----------------|---------|
| Raw dataset dir | `/opt/raphael-tts-dataset/raw/` | Source `.wav` files (unfiltered) |
| Pure SAGE output | `/opt/raphael-tts-dataset/pure_sage/` | Cleaned vocal clips + manifest |
| Isolated stems | `/opt/raphael-tts-dataset/isolated/` | Intermediate vocal separation |
| Training directory | `/opt/raphael-tts-dataset/train_sage/` | Final wavs, logs, `train.list` |
| Dataset venv | `/opt/raphael-tts-dataset/venv/bin/python` | Python env for dataset scripts |
| GPT-SoVITS repo | `/opt/gpt-sovits/repo/GPT_SoVITS/` | Model code & pretrained weights |
| GPT-SoVITS venv | `/opt/gpt-sovits/venv/bin/python3` | Python env for finetuning |
| Custom weights | `/opt/gpt-sovits/custom_weights/` | Exported finetuned checkpoints |

**Pretrained model assets** (under `pretrained_models/` in the GPT-SoVITS repo):

- `gsv-v2final-pretrained/s2G2333k.pth` — S2 generator checkpoint
- `gsv-v2final-pretrained/s2D2333k.pth` — S2 discriminator checkpoint
- `gsv-v2final-pretrained/s1bert25hz-5kh-longer-epoch=12-step=369668.ckpt` — S1 BERT checkpoint
- `chinese-roberta-wwm-ext-large/` — BERT text encoder
- `chinese-hubert-base/` — HuBERT audio encoder

---

## 2. What Each Component Does (Plain English)

### Stage 1 — Filtering (`filter_pure_sage.py`)

This script scans every `.wav` in `/opt/raphael-tts-dataset/raw/` and keeps only clips that sound like Great Sage speaking. It works in three passes:

1. **Duration gate** — clips shorter than 2.2 s or longer than 12.0 s are discarded immediately.
2. **Transcription & regex matching** — each surviving clip is transcribed with **Faster Whisper** (`small.en` model, CPU int8). The transcript is tested against two regexes:
   - `SAGE_START_RE` — matches Great Sage's characteristic opening phrases (*"Notice," "Confirmed," "Analysis," "Warning," "Acquisition,"* etc.).
   - `RIMURU_NOISE_RE` — rejects clips containing casual/human filler words (*"gonna," "dude," "heck," "awesome,"* etc.) that indicate Rimuru or another character is speaking.
3. **Vocal separation & audio cleaning** — matched clips are run through **UVR-MDX-NET-Inst_HQ_3** (via `audio-separator`) to strip background music/effects, then cleaned with **ffmpeg**:
   - High-pass filter at 85 Hz (remove rumble)
   - FFT denoise (`afftdn=nf=-25`)
   - Loudness normalization to −16 LUFS, true-peak −1.5 dB
   - Resampled to 32 kHz mono 16-bit PCM

Output: cleaned `.wav` files in `pure_sage/` plus a `pure_sage_manifest.json` with transcripts and metadata.

### Stage 2 — Dataset Mining (`mine_and_align_sage.py`)

Deployed and executed via the **`mine-sage-dataset.yml`** Ansible playbook. This script performs strict transcript alignment against a set of **anchor clip IDs** (e.g., `0008`, `0009`, `0021`, `0026`, `0038`, `0113`, `0134`, `0161`) — known Great Sage lines with verified text. It produces:

- `verified_sage_dataset.json` — a manifest of confirmed clips with exact transcripts
- `sage_train.list` — a GPT-SoVITS-compatible training list file

The Ansible playbook copies the script to the Orin Nano, runs it with the dataset venv, and prints the mining summary.

### Stage 3 — Finetuning (`run_sage_finetune.py`)

This script drives the full GPT-SoVITS v2 finetuning pipeline in five steps:

1. **Prepare training data** — takes isolated vocal stems from `isolated/`, applies a high-pass filter at 80 Hz via ffmpeg, resamples to 32 kHz mono, and writes `train.list` with pipe-delimited entries: `filepath|experiment_name|language|transcript`.
2. **Extract phonemes & BERT features** — runs GPT-SoVITS's preprocessing to tokenize text and extract HuBERT audio features.
3. **Train S1 (BERT/VITS stage)** — finetunes the S1 model on the extracted features.
4. **Train S2 (generator/discriminator stage)** — finetunes the S2 GAN-based acoustic model using `s2G2333k.pth` and `s2D2333k.pth` as starting weights.
5. **Export weights** — saves the finetuned checkpoints to `/opt/gpt-sovits/custom_weights/`.

All training runs on CUDA device 0 (the Orin Nano's integrated GPU) in full precision (`is_half: False`).

---

## 3. How It's Wired Together

### Data Flow

```
raw/*.wav
  │
  ▼  filter_pure_sage.py (Whisper + regex + UVR + ffmpeg)
pure_sage/*.wav  +  pure_sage_manifest.json
  │
  ▼  mine_and_align_sage.py (anchor alignment)
train_sage/verified_sage_dataset.json  +  sage_train.list
  │
  ▼  run_sage_finetune.py (GPT-SoVITS v2 pipeline)
custom_weights/  (finetuned .pth / .ckpt)
```

### Ansible Orchestration

| Playbook | Target Host | What It Does |
|----------|-------------|--------------|
| `mine-sage-dataset.yml` | `orin-nano` | Copies & runs `mine_and_align_sage.py` |
| `inspect-tts-env.yml` | `orin-nano` | Fetches `curate_refs.py` and `filter_pure_sage.py` for inspection |

Both playbooks use `gather_facts: false` for speed and target the Orin Nano exclusively. The dataset venv (`/opt/raphael-tts-dataset/venv/bin/python`) is used for dataset scripts; the GPT-SoVITS venv (`/opt/gpt-sovits/venv/bin/python3`) is used for finetuning.

### Key Dependencies

- **Faster Whisper** (`small.en`, CPU int8) — transcription for filtering
- **audio-separator** with `UVR-MDX-NET-Inst_HQ_3.onnx` — vocal isolation
- **ffmpeg** — audio cleaning, resampling, format conversion
- **GPT-SoVITS v2** — pretrained model weights, training configs (`configs/s2.json`), and finetuning code
- **PyTorch + CUDA** — GPU-accelerated training on the Orin Nano

---

## Learning Corner: Acronyms (TLAs) &

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 04:10 PM EST.*
