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

## 2. What Each Component Does

### Dataset Mining (`mine_and_align_sage.py`)

Deployed by the `mine-sage-dataset.yml` Ansible playbook to the Orin Nano. This script autonomously harvests source audio, aligns transcripts to clips, and populates the raw dataset directory. It runs inside the dataset venv and outputs a mining summary to stdout.

### Filtering (`filter_pure_sage.py`)

The core quality gate. It processes every `.wav` in `/opt/raphael-tts-dataset/raw/` through a multi-stage filter:

1. **Duration gate** — discards clips shorter than 2.2 s or longer than 12.0 s.
2. **Transcription** — runs `faster-whisper` (`small.en`, CPU int8) with word-level timestamps and VAD filtering.
3. **SAGE dialogue match** — a regex (`SAGE_START_RE`) checks whether the transcript begins with canonical Great Sage phrases: *notice, answer, confirmed, understood, report, warning, affirmative, negative, request confirmed, acquisition, analysis, announcement, unique skill, extra skill, skills, attained, creating, deletion of data, receiving thought, judging from, signs of life, the magic of, the energy has, it appears*.
4. **Rimuru noise rejection** — a second regex (`RIMURU_NOISE_RE`) rejects clips containing casual/human phrasing (*gonna, wanna, dude, heck, crap, slime, baldi*, etc.) that would contaminate the character voice.
5. **Vocal separation** — matched clips pass through `audio-separator` using the `UVR-MDX-NET-Inst_HQ_3.onnx` model to isolate vocals from background music/SFX.
6. **Audio cleaning** — each isolated vocal stem is processed via `ffmpeg`:
   - High-pass filter at 85 Hz (removes rumble)
   - FFT denoise (`afftdn=nf=-25`)
   - Loudness normalization (`loudnorm=I=-16:TP=-1.5:LRA=7`)
   - Resampled to 32 kHz mono 16-bit PCM

Output: cleaned clips in `/opt/raphael-tts-dataset/pure_sage/` plus a `pure_sage_manifest.json` with transcript, duration, and file path for each clip.

### Finetuning (`run_sage_finetune.py`)

Takes curated clips and trains a GPT-SoVITS v2 voice model. The script:

1. **Prepares training wavs** — copies isolated stems from `/opt/raphael-tts-dataset/isolated/`, applies a high-pass filter at 80 Hz, resamples to 32 kHz mono, and writes them to `train_sage/wavs/`.
2. **Builds `train.list`** — a pipe-delimited manifest (`path|exp_name|language|transcript`) consumed by GPT-SoVITS.
3. **Runs the 5-step GPT-SoVITS v2 training pipeline** (phoneme extraction → BERT feature extraction → S2 generator training → S2 discriminator training → export), all executed from the GPT-SoVITS repo directory using the dedicated venv.
4. **Exports custom weights** to `/opt/gpt-sovits/custom_weights/`.

The experiment name is `raphael_sage`; logs land in `train_sage/logs/raphael_sage/`.

---

## 3. How It's Deployed & Wired Together

### Ansible Orchestration

The `mine-sage-dataset.yml` playbook targets `orin-nano`, copies `mine_and_align_sage.py` into the dataset root, and executes it with the dataset venv. The `deploy_raphael_harvester.yml` playbook deploys an incremental batch harvester (`harvest_dataset.py`) and a `sources.txt` file containing episode URLs and timestamp ranges for automated audio extraction.

### Data Flow

```
Raw .wav files
  └─► filter_pure_sage.py
        ├─► faster-whisper transcription
        ├─► SAGE regex match + Rimuru noise rejection
        ├─► UVR-MDX-NET vocal separation → /isolated/
        └─► ffmpeg clean → /pure_sage/ + manifest.json
              └─► run_sage_finetune.py
                    ├─► ffmpeg prep → train_sage/wavs/
                    ├─► train.list generation
                    └─► GPT-SoVITS v2 5-step training
                          └─► /opt/gpt-sovits/custom_weights/
```

### Key Technical Details

- **All processing is CPU-bound** on the Orin Nano (Whisper uses `device="cpu"`, `compute_type="int8"`; finetuning sets `_CUDA_VISIBLE_DEVICES=0` for GPU if available).
- **No systemd services** — the pipeline is run manually or via Ansible `command` tasks, not as a persistent daemon.
- **PYTHONPATH** is set to both the repo root and `GPT_SoVITS/` subdirectory during finetuning to resolve internal imports.
- **Two separate Python venvs** isolate dataset tooling (faster-whisper, audio-separator) from finetuning dependencies (GPT-SoVITS, PyTorch), preventing version conflicts.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 12:36 PM EST.*
