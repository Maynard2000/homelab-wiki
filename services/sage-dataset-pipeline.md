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

## 2. What Each Service / Script Does

### `filter_pure_sage.py` — Content Filtering & Audio Cleaning

This script is the **gatekeeper** of the pipeline. It processes every `.wav` file in `/opt/raphael-tts-dataset/raw/` through three stages:

1. **Duration gate** — Discards clips shorter than 2.2 s or longer than 12.0 s (too short to be useful training data, too long for single-utterance finetuning).
2. **Transcription & regex filtering** — Uses `faster-whisper` (`small.en` model, CPU int8) to transcribe each clip with word-level timestamps. Two regex patterns then decide keep/discard:
   - **`SAGE_START_RE`** — Matches clips that *begin* with Great Sage signature phrases: `notice`, `answer`, `confirmed`, `understood`, `report`, `warning`, `affirmative`, `analysis`, `unique skill`, `extra skill`, `deletion of data`, `receiving thought`, etc.
   - **`RIMURU_NOISE_RE`** — Rejects clips containing Rimuru's casual speech patterns: `gonna`, `wanna`, `dude`, `yeah`, `awesome`, `slime`, `heck`, `crap`, and similar colloquialisms. A clip must match SAGE patterns **and** contain zero Rimuru noise words.
3. **Vocal separation & audio normalization** — Passing clips are run through `audio_separator` using the `UVR-MDX-NET-Inst_HQ_3.onnx` model to isolate vocals. The vocal stem is then cleaned via `ffmpeg`:
   - Highpass filter at 85 Hz (removes rumble)
   - FFT denoise (`afftdn=nf=-25`)
   - Loudness normalization to −16 LUFS, true peak −1.5 dBTP, LRA 7
   - Resampled to 32 kHz mono, 16-bit PCM

Output: cleaned clips land in `/opt/raphael-tts-dataset/pure_sage/` with a `pure_sage_manifest.json` recording each clip's source path, duration, and transcript.

### `run_sage_finetune.py` — GPT-SoVITS v2 Finetuning

This script drives the full finetuning workflow in five steps:

1. **Prepare training wavs** — Copies selected isolated vocal stems from `/opt/raphael-tts-dataset/isolated/` into `/opt/raphael-tts-dataset/train_sage/wavs/`, applying an 80 Hz highpass and resampling to 32 kHz mono.
2. **Build `train.list`** — Writes a pipe-delimited manifest (`wav_path|exp_name|language|transcript`) that GPT-SoVITS uses for alignment.
3. **Extract phonemes & BERT features** — Runs GPT-SoVITS's data preparation pipeline with the Chinese RoBERTa text encoder and HuBERT audio encoder to produce feature tensors.
4. **Finetune S2 (generator + discriminator)** — Trains the S2 acoustic model starting from the pretrained `s2G2333k.pth` and `s2D2333k.pth` checkpoints, using `configs/s2.json` as the base config.
5. **Export custom weights** — Saves the finetuned checkpoints to `/opt/gpt-sovits/custom_weights/`.

The script hardcodes a curated `CLIPS` list of eight specific utterances (e.g., *"Attainment of both heat resistance and cold resistance has resulted in a new skill, thermal fluctuation resistance."*) with their source clip IDs, ensuring only verified Great Sage dialogue enters training.

### `mine-sage-dataset.yml` — Ansible Orchestrator

An Ansible playbook targeting `orin-nano` that:

- Copies `mine_and_align_sage.py` to `/opt/raphael-tts-dataset/`
- Executes it using the dataset venv (`/opt/raphael-tts-dataset/venv/bin/python`)
- Prints the mining summary to stdout for verification

This automates the initial dataset discovery and transcript alignment step before manual filtering begins.

---

## 3. How It's Wired Together

### Data Flow

```
raw/*.wav
  │
  ▼  filter_pure_sage.py (whisper → regex → UVR → ffmpeg)
pure_sage/sage_*.wav + pure_sage_manifest.json
  │
  ▼  run_sage_finetune.py (select clips → ffmpeg → train.list)
train_sage/wavs/sage_*.wav + train_sage/train.list
  │
  ▼  GPT-SoVITS v2 finetune (phonemes → S2 train → export)
custom_weights/ (finetuned .pth checkpoints)
```

### Key Technical Details

- **All processing runs on the Orin Nano** — no GPU offload for Whisper (CPU int8), but GPT-SoVITS finetuning uses `_CUDA_VISIBLE_DEVICES=0` for the S2 training stage.
- **Python environments are isolated**: dataset scripts use `/opt/raphael-tts-dataset/venv/`, while finetuning uses `/opt/gpt-sovits/venv/bin/python3` with `PYTHONPATH` set to include both the repo root and `GPT_SoVITS/` directory.
- **No systemd units or network ports** — this is a batch pipeline, not a persistent service. It's invoked manually or via Ansible playbooks (`mine-sage-dataset.yml`, `deploy_raphael_harvester.yml`).
- **The `deploy_raphael_harvester.yml` playbook** additionally deploys a `harvest_dataset.py` script and

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 09:30 AM EST.*
