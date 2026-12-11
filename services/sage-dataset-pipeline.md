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

### `filter_pure_sage.py`

The core filtering script. It:

1. **Scans** all `.wav` files in `/opt/raphael-tts-dataset/raw/`.
2. **Duration gate** — discards clips shorter than 2.2 s or longer than 12 s.
3. **Transcription** — runs `faster-whisper` (`small.en`, CPU int8) with word-level timestamps and VAD filtering.
4. **Regex classification** — keeps only clips whose transcript starts with a Great Sage keyword (`notice`, `answer`, `confirmed`, `understood`, `report`, `warning`, etc.) **and** contains no "Rimuru noise" words (`gonna`, `dude`, `heck`, `slime`, etc.).
5. **Vocal stem isolation** — uses `audio-separator` with the `UVR-MDX-NET-Inst_HQ_3` model to extract vocals from matched clips into `/opt/raphael-tts-dataset/isolated/`.
6. **Audio cleaning** — pipes each isolated vocal through `ffmpeg`:
   - Highpass at 85 Hz (rumble removal)
   - FFT denoise (`afftdn=nf=-25`)
   - Loudness normalization (`loudnorm=I=-16:TP=-1.5:LRA=7`)
   - Resample to 32 kHz mono PCM S16LE
7. **Manifest** — writes `pure_sage_manifest.json` with clip metadata, transcripts, and clean file paths.

### `run_sage_finetune.py`

The finetuning orchestrator. It:

1. **Prepares training wavs** — copies selected clips from `isolated/` into `train_sage/wavs/`, applying a highpass at 80 Hz and resampling to 32 kHz mono.
2. **Builds `train.list`** — a pipe-delimited manifest (`wav_path|exp_name|language|transcript`) consumed by GPT-SoVITS.
3. **Runs the 5-stage GPT-SoVITS v2 finetune pipeline** via subprocess calls inside the GPT-SoVITS repo:
   - **[1/5]** Extract phonemes & BERT features
   - **[2/5]** Train S2 acoustic model (generator + discriminator)
   - **[3/5]** Train S1 BERT/text alignment
   - **[4/5]** Extract GPT features
   - **[5/5]** Train GPT model
4. **Exports weights** — copies final checkpoints to `/opt/gpt-sovits/custom_weights/`.

All steps run on CUDA device 0, single-part (`i_part=0`, `all_parts=1`), full precision (`is_half=False`).

### `mine_and_align_sage.py`

An autonomous dataset miner deployed via the `mine-sage-dataset.yml` playbook. It discovers additional Great Sage clips from source media, aligns transcripts strictly to audio boundaries, and appends new entries to the dataset.

### `curate_refs.py`

Deployed via `curate-raphael-refs.yml`. Performs vocal stem isolation, denoising, 32 kHz normalization, and STT transcription on reference clips, outputting curated Great Sage references.

---

## 3. How It Is Deployed & Wired Together

### Ansible Playbooks

| Playbook | Target Host | Key Action |
|----------|-------------|------------|
| `deploy_raphael_harvester.yml` | `orin-nano` | Deploys `harvest_dataset.py` + `sources.txt` with episode URLs and timestamp ranges |
| `mine-sage-dataset.yml` | `orin-nano` | Copies and runs `mine_and_align_sage.py` |
| `curate-raphael-refs.yml` | `orin-nano` | Deploys `curate_refs.py`, streams wavs from `worker-01` via `scp -3`, runs curation |

### Data Flow

```
Raw .wav files (harvested via sources.txt timestamps)
  → /opt/raphael-tts-dataset/raw/
    → filter_pure_sage.py (whisper + regex + UVR separation + ffmpeg)
      → /opt/raphael-tts-dataset/isolated/ (vocal stems)
      → /opt/raphael-tts-dataset/pure_sage/ (cleaned + manifest)
        → run_sage_finetune.py (ffmpeg prep + train.list)
          → /opt/raphael-tts-dataset/train_sage/
            → GPT-SoVITS v2 finetune (5-stage pipeline)
              → /opt/gpt-sovits/custom_weights/
```

### Cross-Node Transfer

The `curate-raphael-refs.yml` playbook uses `scp -3` (three-way copy through the control node) to stream WAV files from `worker-01` to `orin-nano`, ensuring the Orin Nano has all source audio locally for GPU-accelerated processing.

### Execution Model

All scripts run as the `maynard` user. Python dependencies are isolated in two virtual environments:

- **Dataset venv** (`/opt/raphael-tts-dataset/venv/`) — houses `faster-whisper`, `audio-separator`, `numpy`
- **GPT-SoVITS venv** (`/opt/gpt-sovits/venv/`) — houses PyTorch, GPT-SoVITS dependencies

The finetuning script sets `PYTHONPATH` to include both the repo root and `GPT_SoVITS/` directory, ensuring all internal imports resolve correctly during the multi-stage training process

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 09:20 PM EST.*
