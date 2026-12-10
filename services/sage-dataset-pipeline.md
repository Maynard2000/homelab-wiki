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

### Stage 0 — Harvesting (`deploy_raphael_harvester.yml`)

An Ansible playbook deploys `harvest_dataset.py` to the Orin Nano. This script reads a `sources.txt` file containing episode URLs and precise timestamp ranges (e.g., `00:03:25-00:04:45`). It uses `ffmpeg` to slice those segments out of source video/audio, producing raw `.wav` clips in the dataset directory. The timestamp ranges are hand-curated to capture only Great Sage dialogue moments.

### Stage 1 — Filtering (`filter_pure_sage.py`)

This script scans every `.wav` in `/opt/raphael-tts-dataset/raw/` and applies a two-regex gate:

- **`SAGE_START_RE`** — matches transcripts that begin with Great Sage's signature vocabulary: *"notice," "answer," "confirmed," "understood," "report," "warning," "affirmative,"* etc.
- **`RIMURU_NOISE_RE`** — rejects clips containing casual/human-sounding filler: *"gonna," "wanna," "dude," "heck," "slime,"* etc.

Only clips that **match the first regex and fail the second** pass through. Duration is also constrained to 2.2–12.0 seconds. Transcription uses `faster-whisper` (`small.en` model, CPU int8) with word-level timestamps and VAD filtering.

### Stage 2 — Vocal Separation & Cleaning

Passing clips are fed into `audio_separator` using the **UVR-MDX-NET-Inst_HQ_3** ONNX model. This isolates the vocal stem from any background music or noise. The resulting vocal-only file is then cleaned via `ffmpeg`:

- **Highpass filter** at 85 Hz (removes rumble)
- **FFT denoise** (`afftdn=nf=-25`)
- **Loudness normalization** to −16 LUFS, true-peak −1.5 dB
- **Resampled** to 32 kHz mono, PCM s16le

Output lands in `/opt/raphael-tts-dataset/pure_sage/` with a `pure_sage_manifest.json` recording each clip's source, duration, and transcript.

### Stage 3 — Curation (`curate-raphael-refs.yml`)

An Ansible playbook deploys `curate_refs.py` and runs it in the dataset venv. It performs vocal stem isolation, denoising, 32 kHz normalization, and STT transcription. It also streams WAV files from **worker-01** to the Orin Nano via `scp -3` (direct host-to-host transfer through the control node), pulling from `/opt/raphael-tts/dataset/wavs/`.

### Stage 4 — Dataset Mining (`mine-sage-dataset.yml`)

A dedicated Ansible playbook deploys `mine_and_align_sage.py` to the Orin Nano and executes it. This script performs autonomous dataset mining with strict transcript alignment, ensuring audio-text pairs are tightly synchronized before training.

### Stage 5 — Finetuning (`run_sage_finetune.py`)

The final script assembles the training set and runs GPT-SoVITS v2 finetuning in five steps:

1. **Phoneme & BERT feature extraction** — processes each clip through the Chinese RoBERTa text encoder and HuBERT audio encoder
2. **S2 generator training** — fine-tunes the S2 generator from `s2G2333k.pth`
3. **S2 discriminator training** — fine-tunes the S2 discriminator from `s2D2333k.pth`
4. **S1 BERT model training** — fine-tunes the duration predictor
5. **Checkpoint export** — saves final weights to `/opt/gpt-sovits/custom_weights/`

The experiment name is `raphael_sage`. Training logs go to `/opt/raphael-tts-dataset/train_sage/logs/raphael_sage/`.

---

## 3. How It's Wired Together

### Data Flow

```
Raw .wav files (harvested via ffmpeg from episode timestamps)
  → filter_pure_sage.py (regex gate + Whisper STT)
    → audio_separator (UVR-MDX-NET vocal isolation)
      → ffmpeg cleaning (highpass, denoise, normalize, 32kHz)
        → pure_sage/ + manifest.json
          → run_sage_finetune.py (GPT-SoVITS v2 5-step finetune)
            → custom_weights/
```

### Ansible Orchestration

| Playbook | Target Host | Role |
|----------|-------------|------|
| `deploy_raphael_harvester.yml` | `orin-nano` | Deploy harvester script + sources.txt |
| `curate-raphael-refs.yml` | `orin-nano` | Deploy curator, stream WAVs from worker-01 |
| `mine-sage-dataset.yml` | `orin-nano` | Deploy & run autonomous miner/aligner |

All playbooks target **orin-nano** and use the `maynard` user. The dataset venv (`/opt/raphael-tts-dataset/venv/bin/python`) handles dataset scripts; the GPT-SoVITS venv (`/opt/gpt-sovits/venv/bin/python3`) handles model training. The finetuning script sets `PYTHONPATH` to include both the repo root and `GPT_SoVITS/` directory, and forces `_CUDA_VISIBLE_DEVICES=0` for single-GPU execution on the Orin Nano's integrated GPU.

### Key Design Decisions

-

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 03:50 AM EST.*
