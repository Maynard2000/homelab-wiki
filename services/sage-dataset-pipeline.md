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
2. **Whisper transcription** — uses `faster-whisper` (`small.en` model, CPU int8) with word-level timestamps and VAD filtering to get a text transcript.
3. **Regex persona matching** — two compiled regexes do the classification:
   - `SAGE_START_RE` — matches canonical Great Sage opening phrases: *"notice"*, *"answer"*, *"confirmed"*, *"analysis"*, *"unique skill"*, *"it appears"*, etc.
   - `RIMURU_NOISE_RE` — rejects clips containing casual/human filler: *"gonna"*, *"dude"*, *"heck"*, *"awesome"*, etc.
   - A clip must **match SAGE and not match RIMURU** to pass.
4. **Vocal separation** — passing clips are run through `audio-separator` with the `UVR-MDX-NET-Inst_HQ_3.onnx` model to isolate the vocal stem from any background music/noise.
5. **Audio cleaning via ffmpeg** — each isolated vocal is processed with:
   - `highpass=f=85` — removes low-frequency rumble
   - `afftdn=nf=-25` — FFT-based denoise
   - `loudnorm=I=-16:TP=-1.5:LRA=7` — EBU R128 loudness normalization
   - Output: 32 kHz, mono, 16-bit PCM WAV
6. **Manifest** — results are written to `pure_sage_manifest.json` with file paths, durations, and transcripts.

### Stage B: Dataset Mining & Alignment (`mine_and_align_sage.py`)

Deployed and executed via the **`mine-sage-dataset.yml`** Ansible playbook. This script performs strict transcript alignment against a set of known **anchor clip IDs** (`0008`, `0009`, `0021`, `0026`, `0038`, `0113`, `0134`, `0161`). It produces:

- `verified_sage_dataset.json` — a JSON manifest of verified clips with aligned transcripts
- `sage_train.list` — the training list file consumed by GPT-SoVITS

The playbook copies the script to the Orin Nano, runs it with the dataset venv, and prints the mining summary.

### Stage C: Finetuning (`run_sage_finetune.py`)

This is the final training orchestrator. It runs a **5-step pipeline** inside the GPT-SoVITS repo:

1. **Prepare training list** — takes the 8 anchor clips from `isolated/`, applies ffmpeg highpass + resampling to 32 kHz mono, and writes `train.list` in GPT-SoVITS format (`path|speaker|language|transcript`).
2. **Extract phonemes & BERT features** — runs GPT-SoVITS's feature extraction using the Chinese RoBERTa text encoder and Chinese HuBERT audio encoder.
3. **Finetune S1 (semantic/BERT stage)** — trains the S1 BERT model on the extracted features.
4. **Finetune S2 (acoustic/generator stage)** — trains the S2 generator and discriminator using the pretrained `s2G2333k.pth` and `s2D2333k.pth` checkpoints.
5. **Export weights** — saves the finetuned checkpoints to `/opt/gpt-sovits/custom_weights/`.

All steps run with `PYTHONPATH` set to include both the repo root and `GPT_SoVITS/`, on CUDA device 0, in full precision (`is_half=False`).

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
  ▼
filter_pure_sage.py ──► isolated/ (vocal stems)
  │                      │
  │                      ▼
  │               pure_sage/ (cleaned wavs + manifest)
  │                      │
  ▼                      ▼
mine_and_align_sage.py ──► train_sage/
                             ├── verified_sage_dataset.json
                             ├── sage_train.list
                             └── wavs/
                                   │
                                   ▼
                          run_sage_finetune.py
                                   │
                                   ▼
                          train_sage/logs/raphael_sage/
                                   │
                                   ▼
                          custom_weights/ (exported .pth)
```

### Key Technical Details

- **Two separate Python venvs** isolate dataset tooling (Whisper, audio-separator) from the finetuning environment (PyTorch, GPT-SoVITS internals).
- **ffmpeg** is the workhorse for all audio format conversions — every stage normalizes to 32 kHz mono 16-bit PCM before feeding into the next step.
- **No systemd units** — the pipeline is manually triggered or invoked via Ansible; it is not a persistent service.
- **

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 01:04 AM EST.*
