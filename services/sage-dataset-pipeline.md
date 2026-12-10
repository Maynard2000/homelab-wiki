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

An Ansible playbook (`mine-sage-dataset.yml`) targets the `orin-nano` host. It copies `mine_and_align_sage.py` into `/opt/raphael-tts-dataset/` and executes it using the dataset venv. This script harvests candidate audio clips and produces a strict transcript alignment so that every clip is paired with its exact spoken text.

### Stage B — Filtering (`filter_pure_sage.py`)

This script reads every `.wav` from `/opt/raphael-tts-dataset/raw/` and applies a multi-layer filter:

1. **Duration gate** — clips shorter than 2.2 s or longer than 12.0 s are discarded.
2. **Transcription** — uses `faster-whisper` (`small.en` model, CPU int8) with word-level timestamps and VAD filtering.
3. **SAGE keyword match** — a regex (`SAGE_START_RE`) checks whether the transcript begins with canonical Great Sage phrases like *"notice"*, *"answer"*, *"confirmed"*, *"understood"*, *"report"*, *"warning"*, *"unique skill"*, etc.
4. **Rimuru noise exclusion** — a second regex (`RIMURU_NOISE_RE`) rejects clips containing casual/human-sounding words (*"gonna"*, *"dude"*, *"awesome"*, *"heck"*, etc.) that would contaminate the synthetic voice.
5. **Vocal separation** — surviving clips are passed through `audio_separator` using the `UVR-MDX-NET-Inst_HQ_3.onnx` model to isolate the vocal stem.
6. **Audio cleaning** — `ffmpeg` applies a highpass at 85 Hz, FFT denoise (`afftdn=nf=-25`), and loudness normalization (`loudnorm=I=-16:TP=-1.5:LRA=7`), resampling to 32 kHz mono PCM s16le.

Output: cleaned clips land in `/opt/raphael-tts-dataset/pure_sage/` with a `pure_sage_manifest.json` recording each clip's path, duration, and transcript.

### Stage C — Finetuning (`run_sage_finetune.py`)

This script drives the full GPT-SoVITS v2 finetuning loop:

1. **Prepare training wavs** — selected clips from the isolated directory are re-encoded via `ffmpeg` (highpass 80 Hz, 32 kHz mono) into `/opt/raphael-tts-dataset/train_sage/wavs/`.
2. **Build `train.list`** — each line maps a wav path to the experiment name `raphael_sage`, language `en`, and the exact transcript text.
3. **Run GPT-SoVITS steps** — the script invokes the repo's training pipeline in sequence (phoneme extraction, BERT feature extraction, S2 generator/discriminator training, S1 BERT training), passing pretrained checkpoints and config paths via environment variables. All subprocesses run from `/opt/gpt-sovits/repo/GPT_SoVITS/` with `PYTHONPATH` set to include both the repo root and the `GPT_SoVITS` package directory.
4. **Export weights** — final checkpoints are written to `/opt/gpt-sovits/custom_weights/`.

---

## 3. How It's Wired Together

### Ansible Orchestration

The `mine-sage-dataset.yml` playbook handles deployment and execution on the Orin Nano:

- **Host**: `orin-nano`
- **User**: `raphael_user` (set via vars)
- **Key tasks**: copy script → execute with dataset venv → print summary

The `deploy_raphael_harvester.yml` playbook deploys an incremental batch harvester (`harvest_dataset.py`) and an ffmpeg silence-slicer script. It also writes a `sources.txt` file containing episode URLs and timestamp ranges for automated harvesting.

### Data Flow

```
Raw .wav files
  └─ /opt/raphael-tts-dataset/raw/
       │
       ▼  filter_pure_sage.py (whisper + regex + UVR + ffmpeg)
Cleaned clips + manifest
  └─ /opt/raphael-tts-dataset/pure_sage/
       │
       ▼  run_sage_finetune.py (ffmpeg re-encode + train.list)
Training wavs + train.list
  └─ /opt/raphael-tts-dataset/train_sage/
       │
       ▼  GPT-SoVITS v2 training (5-step pipeline)
Finetuned checkpoints
  └─ /opt/gpt-sovits/custom_weights/
```

### Key Dependencies

- **Python packages** (dataset venv): `faster-whisper`, `audio-separator`, `numpy`
- **Python packages** (GPT-SoVITS venv): PyTorch, GPT-SoVITS training code
- **System tools**: `ffmpeg` (audio processing), `wave` (stdlib)
- **Models**: `small.en` Whisper (filtering), `UVR-MDX-NET-Inst_HQ_3.onnx` (separation), GPT-SoVITS v2 pretrained checkpoints (finetuning base)

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 10:38 PM EST.*
