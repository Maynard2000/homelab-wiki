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

## 2. What Each Service / Script Does

### Dataset Harvesting & Curation

- **`deploy_raphael_harvester.yml`** — Deploys `harvest_dataset.py` and a `sources.txt` manifest containing episode URLs and precise timestamp ranges (e.g., `00:03:25–00:04:45`). The harvester uses `ffmpeg` to slice audio segments from source media into individual `.wav` files in the dataset directory.

- **`curate-raphael-refs.yml`** — Deploys `curate_refs.py` to the Orin Nano, then runs it under the dataset venv. This script performs **vocal stem isolation**, **denoising**, **32 kHz normalization**, and **STT transcription** on the raw clips. It also streams curated `.wav` files from `worker-01` to the Orin Nano via `scp -3` (direct peer-to-peer, no intermediate jump host).

- **`mine-sage-dataset.yml`** — Deploys and runs `mine_and_align_sage.py`, an autonomous dataset miner that performs strict transcript alignment against known Great Sage dialogue lines.

### Filtering (`filter_pure_sage.py`)

This script is the core quality gate. It processes every `.wav` in `/opt/raphael-tts-dataset/raw/`:

1. **Duration filter** — Discards clips shorter than 2.2 s or longer than 12.0 s.
2. **Transcription** — Uses `faster-whisper` (`small.en` model, CPU, int8) with word-level timestamps and VAD filtering.
3. **Regex gate** — A clip is kept only if:
   - It **starts with** a Great Sage keyword (`notice`, `answer`, `confirmed`, `understood`, `report`, `warning`, `affirmative`, `analysis`, `unique skill`, `attained`, etc.) via `SAGE_START_RE`.
   - It **does not contain** Rimuru-style casual language (`gonna`, `wanna`, `dude`, `awesome`, `heck`, etc.) via `RIMURU_NOISE_RE`.
4. **Vocal separation** — Matched clips are run through `audio_separator` with the `UVR-MDX-NET-Inst_HQ_3` model to extract clean vocals.
5. **Audio cleaning** — `ffmpeg` applies a highpass at 85 Hz, FFT denoise (`afftdn=nf=-25`), and loudness normalization (`loudnorm=I=-16:TP=-1.5:LRA=7`), resampled to **32 kHz mono PCM S16LE**.
6. **Manifest** — All curated clips are logged to `pure_sage_manifest.json` with source path, duration, and transcript.

### Finetuning (`run_sage_finetune.py`)

This script drives the full GPT-SoVITS v2 finetuning workflow in five steps:

1. **Prepare training list** — Takes isolated vocal stems from `/opt/raphael-tts-dataset/isolated/`, applies a highpass at 80 Hz, resamples to 32 kHz mono, and writes a `train.list` file mapping each clip to its exact Great Sage dialogue text.
2. **Extract phonemes & BERT features** — Runs GPT-SoVITS's data preparation pipeline using the Chinese RoBERTa text encoder and HuBERT audio encoder.
3. **S2 generator finetuning** — Trains the S2 generator from the `s2G2333k.pth` pretrained checkpoint using `configs/s2.json`.
4. **S2 discriminator finetuning** — Trains the S2 discriminator from `s2D2333k.pth`.
5. **Export weights** — Copies final checkpoints to `/opt/gpt-sovits/custom_weights/`.

All subprocesses run with `PYTHONPATH` set to include both the repo root and `GPT_SoVITS/` directory, on CUDA device 0, in full precision (`is_half=False`).

---

## 3. How It Is Wired Together

### Ansible Playbook Flow

```
deploy_raphael_harvester.yml   →  harvest raw .wav clips
curate-raphael-refs.yml        →  scp from worker-01, isolate stems, transcribe
mine-sage-dataset.yml          →  align transcripts to known SAGE lines
filter_pure_sage.py            →  regex gate + vocal separation + cleaning
run_sage_finetune.py           →  5-step GPT-SoVITS v2 finetune
```

### Data Flow

| Stage | Input | Output |
|-------|-------|--------|
| Harvest | Source media URLs | Raw `.wav` in `dataset/` |
| Curate | Raw `.wav` | Isolated stems in `isolated/` |
| Filter | `raw/*.wav` | Clean clips in `pure_sage/` |
| Finetune | `isolated/*.wav` | Checkpoints in `custom_weights/` |

### Key Details

- **Host**: All dataset and training work runs on the **Orin Nano** (`orin-nano` in inventory).
- **Cross-node transfer**: `curate-raphael-refs.yml` uses `scp -3` to stream WAVs directly from `worker-01` to the Orin Nano, bypassing the control node.
- **Python environments**: Two separate venvs — one for dataset scripts (`/opt/raphael-tts-dataset/venv/`) and one for GPT-SoVITS finetuning (`/opt/gpt-sovits/venv/`) — preventing dependency conflicts.
- **Audio format**: All intermediate and training audio is

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 03:07 PM EST.*
