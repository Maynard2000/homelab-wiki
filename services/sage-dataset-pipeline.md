# SAGE Dataset Filtering & Finetuning Pipeline

## Overview

This pipeline builds a custom voice model for **Great Sage** (Raphael's persona from *So I'm a Spider, So What?*) using GPT-SoVITS v2. It takes raw audio recordings, filters them to isolate only Great Sage–style dialogue, cleans the audio, and then finetunes a pretrained GPT-SoVITS v2 model on the curated dataset. The entire workflow runs on the **Orin Nano** and is orchestrated via Ansible playbooks and standalone Python scripts.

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

## 2. Pipeline Stages in Plain English

### Stage A — Dataset Mining (`mine-sage-dataset.yml`)

An Ansible playbook copies `mine_and_align_sage.py` to the Orin Nano and executes it inside the dataset venv. This script autonomously harvests candidate clips from source media, aligns transcripts to audio segments, and populates the raw dataset directory.

### Stage B — Filtering & Cleaning (`filter_pure_sage.py`)

This script is the quality gate. It processes every `.wav` in `/opt/raphael-tts-dataset/raw/`:

1. **Duration filter** — discards clips shorter than 2.2 s or longer than 12 s.
2. **Transcription** — runs `faster-whisper` (`small.en`, CPU int8) with word-level timestamps and VAD filtering.
3. **SAGE regex gate** — keeps only clips whose transcript starts with a Great Sage keyword (`notice`, `answer`, `confirmed`, `understood`, `report`, `warning`, `affirmative`, `analysis`, `unique skill`, etc.).
4. **Rimuru noise rejection** — drops any clip containing casual/human phrases (`gonna`, `dude`, `heck`, `slime`, `baldi`, etc.) that would contaminate the synthetic voice.
5. **Vocal separation** — passes matched clips through `audio-separator` using the `UVR-MDX-NET-Inst_HQ_3.onnx` model to isolate vocals from background music/SFX.
6. **Audio normalization** — applies `ffmpeg` with a highpass at 85 Hz, FFT denoise (`afftdn=nf=-25`), and loudness normalization (`loudnorm=I=-16:TP=-1.5:LRA=7`), resampled to 32 kHz mono PCM S16LE.
7. **Manifest output** — writes `pure_sage_manifest.json` with file paths, durations, and transcripts.

### Stage C — Finetuning (`run_sage_finetune.py`)

This script drives the full GPT-SoVITS v2 finetuning loop:

1. **Clip preparation** — selects a curated set of known SAGE clips from the isolated stems directory, re-normalizes them (highpass 80 Hz, 32 kHz mono), and copies them into `train_sage/wavs/`.
2. **Training list generation** — writes `train.list` in pipe-delimited format: `path|experiment_name|language|transcript`.
3. **5-step finetune** — invokes GPT-SoVITS internal scripts sequentially:
   - **[1/5]** Extract phonemes & BERT features
   - **[2/5]** Prepare S2 data
   - **[3/5]** Train S2 generator
   - **[4/5]** Train S2 discriminator
   - **[5/5]** Export final weights to `/opt/gpt-sovits/custom_weights/`

All steps run with `CUDA_VISIBLE_DEVICES=0`, `is_half=False` (full precision), and version `v2`.

---

## 3. How It's Wired Together

### Deployment Flow

```
Ansible Playbook (mine-sage-dataset.yml)
  └─► copies mine_and_align_sage.py → /opt/raphael-tts-dataset/
  └─► runs via dataset venv → populates raw/ directory

filter_pure_sage.py (standalone)
  raw/ → transcribe → filter → separate → clean → pure_sage/ + manifest

run_sage_finetune.py (standalone)
  isolated/ → normalize → train_sage/wavs/ + train.list
  → GPT-SoVITS 5-step finetune → custom_weights/
```

### Key Data Flows

- **Input**: Raw `.wav` files in `/opt/raphael-tts-dataset/raw/`
- **Intermediate**: Isolated vocal stems in `/opt/raphael-tts-dataset/isolated/` (named `raphael_{id}_(Vocals)_UVR-MDX-NET-Inst_HQ_3.wav`)
- **Final training set**: `/opt/raphael-tts-dataset/train_sage/wavs/` with `train.list`
- **Output**: Finetuned checkpoints in `/opt/gpt-sovits/custom_weights/`

### Toolchain Dependencies

- **faster-whisper** — CPU-based transcription with word timestamps
- **audio-separator** — UVR model for vocal/instrumental separation
- **ffmpeg** — audio normalization, resampling, format conversion
- **GPT-SoVITS v2** — pretrained model + finetuning framework (Python, CUDA)

### Ansible Orchestration

The `mine-sage-dataset.yml` playbook targets `hosts: orin-nano`, uses `gather_facts: false`, and defines variables for `dataset_root` and `dataset_venv`. It copies the mining script, executes it, and prints the summary output. The filtering and finetuning scripts are standalone Python invocations run manually or via cron after the mining stage completes.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 06:50 PM EST.*
