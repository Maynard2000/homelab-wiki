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

## 2. Pipeline Stages — What Each Component Does

### Stage A: Dataset Mining (`mine-sage-dataset.yml`)

An Ansible playbook targeting `orin-nano` deploys `mine_and_align_sage.py` into `/opt/raphael-tts-dataset/` and executes it using the dataset venv. This script harvests source audio from episode URLs and time-range manifests defined in `sources.txt`, then performs strict transcript alignment to identify Great Sage dialogue segments.

### Stage B: Filtering (`filter_pure_sage.py`)

This script processes every `.wav` in `/opt/raphael-tts-dataset/raw/` through a multi-gate filter:

1. **Duration gate** — clips shorter than 2.2 s or longer than 12.0 s are discarded.
2. **Transcription** — uses `faster-whisper` (`small.en` model, CPU int8) with word-level timestamps and VAD filtering.
3. **SAGE keyword match** — a regex (`SAGE_START_RE`) requires the transcript to begin with a Great Sage signature phrase (e.g., *"notice"*, *"confirmed"*, *"analysis"*, *"unique skill"*).
4. **Noise rejection** — a second regex (`RIMURU_NOISE_RE`) rejects clips containing Rimuru-era casual language (*"gonna"*, *"dude"*, *"awesome"*, etc.).

Clips passing all gates are sent to **vocal separation** via `audio_separator` using the `UVR-MDX-NET-Inst_HQ_3.onnx` model. The isolated vocal stem is then cleaned with ffmpeg:

```
highpass=f=85, afftdn=nf=-25, loudnorm=I=-16:TP=-1.5:LRA=7
```

Output is resampled to **32 kHz mono PCM s16le** and written to `/opt/raphael-tts-dataset/pure_sage/` with a `pure_sage_manifest.json` recording each clip's source, duration, and transcript.

### Stage C: Finetuning (`run_sage_finetune.py`)

This script drives the full GPT-SoVITS v2 finetuning loop:

1. **Prepare training wavs** — selected clips from the isolated stems directory are re-processed (highpass at 80 Hz, 32 kHz mono) into `/opt/raphael-tts-dataset/train_sage/wavs/`.
2. **Build `train.list`** — a pipe-delimited manifest mapping each wav to the experiment name `raphael_sage`, language `en`, and its ground-truth transcript.
3. **Run GPT-SoVITS pipeline** — five sequential steps executed via subprocess inside the GPT-SoVITS repo:
   - Phoneme & BERT feature extraction
   - S2 generator finetuning
   - S2 discriminator training
   - S1 BERT finetuning
   - Weight export to `/opt/gpt-sovits/custom_weights/`

All steps run with `PYTHONPATH` set to include both the repo root and `GPT_SoVITS/` directory, on CUDA device 0, in full precision (`is_half=False`).

---

## 3. How It's Wired Together

### Deployment Flow

```
Ansible Playbook (mine-sage-dataset.yml)
  └─► copies mine_and_align_sage.py → /opt/raphael-tts-dataset/
  └─► executes via dataset venv
        └─► produces isolated stems in /opt/raphael-tts-dataset/isolated/

filter_pure_sage.py (standalone, run from dataset venv)
  └─► reads /opt/raphael-tts-dataset/raw/*.wav
  └─► writes cleaned clips → /opt/raphael-tts-dataset/pure_sage/
  └─► writes manifest → pure_sage_manifest.json

run_sage_finetune.py (standalone, run from GPT-SoVITS venv)
  └─► reads isolated stems
  └─► writes train.list + wavs → /opt/raphael-tts-dataset/train_sage/
  └─► invokes GPT-SoVITS training steps
  └─► exports weights → /opt/gpt-sovits/custom_weights/
```

### Key Data Flows

- **Raw → Isolated**: `filter_pure_sage.py` uses `audio_separator` (UVR-MDX-NET) to split vocals from instrumentals.
- **Isolated → Training**: `run_sage_finetune.py` selects specific clip IDs, applies final ffmpeg normalization, and writes the training manifest.
- **Training → Weights**: GPT-SoVITS exports finetuned checkpoints to `custom_weights/` for inference deployment.

### Environment Isolation

Two separate Python virtualenvs prevent dependency conflicts:

- **Dataset venv** (`/opt/raphael-tts-dataset/venv/`) — hosts `faster-whisper`, `audio_separator`, numpy
- **Finetuning venv** (`/opt/gpt-sovits/venv/`) — hosts PyTorch, GPT-SoVITS dependencies, CUDA runtime

All scripts run as the `raphael` user on the Orin Nano node.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 06:23 AM EST.*
