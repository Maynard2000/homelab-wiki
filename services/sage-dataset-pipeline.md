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

## 2. What Each Script / Component Does

### `filter_pure_sage.py` — Dataset Curation

This script is the **quality gate** between raw recordings and training-ready audio. It runs a multi-stage filter:

1. **Duration filter** — Discards clips shorter than 2.2 s or longer than 12.0 s (too short to learn from, too long to be a single Great Sage line).
2. **STT transcription** — Runs **Faster-Whisper** (`small.en` model, CPU int8) with word-level timestamps and VAD (Voice Activity Detection) to produce a text transcript for each `.wav`.
3. **Regex persona matching** — Two regexes do the heavy lifting:
   - `SAGE_START_RE` — Matches transcripts that *begin* with Great Sage's signature phrases ("Notice", "Answer", "Confirmed", "Analysis", "Warning", etc.).
   - `RIMURU_NOISE_RE` — Rejects clips containing casual/human filler words ("gonna", "dude", "heck", "slime", etc.) that indicate Rimuru's voice leaked in.
4. **Vocal separation** — Passes matched clips through **UVR-MDX-NET-Inst_HQ_3** (via the `audio-separator` library) to strip background music/effects and isolate the vocal stem.
5. **Audio cleaning** — Runs `ffmpeg` on each isolated vocal with:
   - `highpass=f=85` — Removes low-frequency rumble
   - `afftdn=nf=-25` — FFT-based denoise
   - `loudnorm=I=-16:TP=-1.5:LRA=7` — EBU R128 loudness normalization
   - Output: 32 kHz, mono, 16-bit PCM WAV
6. **Manifest** — Writes `pure_sage_manifest.json` with file paths, durations, and transcripts for downstream steps.

### `mine_and_align_sage.py` — Autonomous Mining & Alignment

Deployed via the `mine-sage-dataset.yml` Ansible playbook. This script mines the raw dataset for additional Great Sage clips using a set of **anchor IDs** (known-good reference clips like `0008`, `0009`, `0021`, etc.) and performs strict transcript alignment to produce `verified_sage_dataset.json` and `sage_train.list` in the training directory.

### `run_sage_finetune.py` — Finetuning Orchestrator

This script drives the full GPT-SoVITS v2 finetuning pipeline in five phases:

1. **Prepare training list** — Copies isolated vocal stems for 8 anchor clips into `train_sage/wavs/`, applies a highpass filter (80 Hz), and writes `train.list` in GPT-SoVITS format (`path|speaker|language|text`).
2. **Extract phonemes & BERT features** — Runs the S2 feature extraction step using the Chinese RoBERTa text encoder and HuBERT audio encoder.
3. **Finetune S2 (generator + discriminator)** — Trains the S2 acoustic model using the pretrained `s2G2333k.pth` and `s2D2333k.pth` checkpoints.
4. **Finetune S1 (BERT/phoneme model)** — Trains the S1 text-to-phoneme alignment model.
5. **Export weights** — Copies final checkpoints to `/opt/gpt-sovits/custom_weights/`.

All steps run with `PYTHONPATH` set to include both the repo root and `GPT_SoVITS/` directory, using the dedicated GPT-SoVITS venv.

---

## 3. How It Is Deployed & Wired Together

### Ansible Orchestration

| Playbook | Target Host | What It Does |
|----------|-------------|--------------|
| `mine-sage-dataset.yml` | `orin-nano` | Copies `mine_and_align_sage.py` to the Orin Nano, runs it via the dataset venv, and prints the mining summary |
| `inspect-tts-env.yml` | `orin-nano` | Fetches `curate_refs.py` and `filter_pure_sage.py` from the Orin Nano back to the control node for inspection |

### Data Flow (End-to-End)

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
pure_sage_manifest.json  train_sage/verified_sage_dataset.json
                         train_sage/sage_train.list
                              │
                              ▼
                      run_sage_finetune.py
                              │
                              ▼
                      train_sage/wavs/ + train.list
                              │
                              ▼
                      GPT-SoVITS v2 finetuning
                              │
                              ▼
                      /opt/gpt-sovits/custom_weights/
```

### Key Technical Details

- **Two separate Python venvs** isolate dataset tooling (Whisper, audio-separator, numpy) from finetuning tooling (PyTorch, GPT-SoVITS internals). This prevents dependency conflicts.
- **All audio processing** uses `ffmpeg` as a subprocess — no Python audio libraries for the final encoding step, ensuring consistent codec behavior.
- **GPU usage** is pinned to device `0` via `_CUDA_VISIBLE_DEVICES` in the finetuning environment.
- **The 8 anchor clips** are hardcoded in `run_sage_finetune.py` with their exact Great Sage dialogue text, ensuring the training list always has ground-truth transcripts even

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 06:06 AM EST.*
