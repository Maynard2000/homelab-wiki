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
   - `SAGE_START_RE` — matches canonical Great Sage opening phrases ("Notice…", "Answer…", "Confirmed…", "Analysis…", etc.).
   - `RIMURU_NOISE_RE` — rejects clips containing Rimuru/casual speech patterns ("gonna", "dude", "awesome", "slime", etc.).
4. **Vocal separation** — matched clips are passed through **UVR-MDX-NET-Inst_HQ_3** (via the `audio-separator` library) to strip background music/noise, keeping only the vocal stem.
5. **Audio cleaning** — each isolated vocal is processed with **ffmpeg**:
   - `highpass=f=85` — removes low-frequency rumble
   - `afftdn=nf=-25` — FFT-based denoise
   - `loudnorm=I=-16:TP=-1.5:LRA=7` — EBU R128 loudness normalization
   - Output: 32 kHz, mono, 16-bit PCM WAV
6. **Manifest** — results are written to `pure_sage_manifest.json` with transcript, duration, and file path for each clip.

### Stage B: Dataset Mining & Alignment (`mine_and_align_sage.py`)

Deployed via the **`mine-sage-dataset.yml`** Ansible playbook. This script:

- Copies itself to the Orin Nano and runs under the dataset venv.
- Uses a set of **anchor clip IDs** (`0008`, `0009`, `0021`, `0026`, `0038`, `0113`, `0134`, `0161`) — known Great Sage lines — to perform strict transcript alignment.
- Produces `verified_sage_dataset.json` and `sage_train.list` in the training directory.

### Stage C: Finetuning (`run_sage_finetune.py`)

The finetuning script orchestrates the full GPT-SoVITS v2 training loop in five steps:

1. **Prepare wavs** — copies anchor clips from `isolated/` into `train_sage/wavs/`, applies highpass filtering, and writes `train.list` (pipe-delimited: path | experiment name | language | transcript).
2. **Extract phonemes & BERT features** — runs GPT-SoVITS's data preparation to tokenize text and extract HuBERT features.
3. **S2 fine-tune** — trains the S2 generator/discriminator pair using the pretrained checkpoints.
4. **S1 fine-tune** — trains the S1 BERT-based duration/pitch predictor.
5. **Export weights** — saves final checkpoints to `/opt/gpt-sovits/custom_weights/`.

All steps run under the GPT-SoVITS venv with `PYTHONPATH` set to the repo root and `GPT_SoVITS/` directory.

---

## 3. How It Is Wired Together

### Ansible Orchestration

| Playbook | Target Host | What It Does |
|----------|-------------|--------------|
| `mine-sage-dataset.yml` | `orin-nano` | Copies & runs `mine_and_align_sage.py` |
| `inspect-tts-env.yml` | `orin-nano` | Fetches `curate_refs.py` and `filter_pure_sage.py` for inspection |

The `mine-sage-dataset.yml` playbook uses `ansible.builtin.copy` to push the mining script to the Orin Nano, then `ansible.builtin.command` to execute it with the dataset venv's Python interpreter. Output is captured and displayed via `ansible.builtin.debug`.

### Data Flow

```
raw/*.wav
  │
  ▼  filter_pure_sage.py (Whisper STT + regex + UVR + ffmpeg)
  │
  ├──→ isolated/  (vocal stems)
  ├──→ pure_sage/ (cleaned clips + manifest)
  │
  ▼  mine_and_align_sage.py (anchor alignment)
  │
  └──→ train_sage/
        ├── wavs/           (final training clips)
        ├── train.list      (GPT-SoVITS training manifest)
        ├── verified_sage_dataset.json
        └── logs/raphael_sage/
              └── logs_s2_v2/
  │
  ▼  run_sage_finetune.py (5-step finetune)
  │
  └──→ /opt/gpt-sovits/custom_weights/
```

### Key Technical Details

- **Two separate Python venvs** isolate dataset tooling (Whisper, audio-separator, numpy) from the finetuning environment (PyTorch, GPT-SoVITS internals).
- **ffmpeg** is invoked as a subprocess for all audio transformations — no Python audio libraries for mixing.
- **GPU usage** is pinned to device 0 via `_CUDA_VISIBLE_DEVICES=0` during finetuning.
- **Half-precision is disabled** (`is_half: False`)

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 09:50 AM EST.*
