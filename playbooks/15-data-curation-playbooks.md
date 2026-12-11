# Data Curation & Dataset Playbooks

## Overview

This page documents the automated pipeline for building and maintaining the **Raphael TTS voice dataset** — a collection of audio clips curated, cleaned, and prepared for fine-tuning a GPT-SoVITS voice model. The pipeline runs on the **orin-nano** host and is orchestrated via Ansible playbooks from the `homelab-iac` repository. Raw audio is streamed from **worker-01** and processed through a multi-stage pipeline: pre-screening, vocal stem isolation, denoising, transcription, and final training-set assembly.

---

## 1. What Is Installed & Configured

| Component | Path / Endpoint | Purpose |
|-----------|----------------|---------|
| Dataset root | `/opt/raphael-tts-dataset/` | Top-level directory for all artifacts |
| Python venv | `/opt/raphael-tts-dataset/venv/` | Dedicated virtualenv for curation scripts |
| Raw audio | `/opt/raphael-tts-dataset/raw/` | Source `.wav` files before processing |
| Isolated stems | `/opt/raphael-tts-dataset/isolated/` | Vocal stems from MDX separation |
| Curated output | `/opt/raphael-tts-dataset/curated/` | Final cleaned clips for training |
| Pure Sage output | `/opt/raphael-tts-dataset/pure_sage/` | Character-specific "Great Sage" clips |
| Training set | `/opt/raphael-tts-dataset/train_sage/` | Prepared clips + `train.list` |
| STT service | `127.0.0.1:8001` | Local speech-to-text API |
| GPT-SoVITS repo | `/opt/gpt-sovits/repo/` | Voice cloning / TTS framework |
| GPT-SoVITS venv | `/opt/gpt-sovits/venv/bin/python3` | Python env for training |
| Custom weights | `/opt/gpt-sovits/custom_weights/` | Exported fine-tuned checkpoints |

---

## 2. What Each Script Does (Plain English)

### `curate_refs.py` — General Reference Clip Curator

1. **Pre-screens** all raw `.wav` files in `/opt/raphael-tts-dataset/raw/` by duration (4–11 s) and SNR score. Clips shorter than 3.5 s are discarded immediately.
2. **Scores** each clip using a formula: `score = SNR_dB − duration_penalty`. The penalty is minimized around 6.5 s (the sweet spot for TTS reference clips).
3. **Shortlists** the top 25 clips by score.
4. **Runs MDX vocal stem isolation** using the `UVR-MDX-NET-Inst_HQ_3.onnx` model via the `audio-separator` library. This strips background music/noise, leaving only the voice.
5. **Transcribes** each isolated vocal stem by POSTing the WAV to the local STT service at `127.0.0.1:8001/v1/audio/transcriptions` (multipart form-data upload).
6. **Outputs** cleaned clips to `/opt/raphael-tts-dataset/curated/` with a JSON manifest containing duration, RMS, SNR, and transcript.

### `filter_pure_sage.py` — Great Sage Character Clip Filter

This script isolates clips where the voice matches the **Great Sage** persona — the formal, declarative speech style Raphael uses for announcements and skill reports.

1. **Transcribes** every raw clip using `faster-whisper` (local `small.en` model, int8 quantized, CPU-only) with word-level timestamps and VAD filtering.
2. **Regex-matches** transcripts against `SAGE_START_RE` — a pattern that catches Great Sage opening words like *"Notice"*, *"Answer"*, *"Confirmed"*, *"Analysis"*, *"Warning"*, *"Affirmative"*, etc.
3. **Rejects** clips containing Rimuru-casual noise words (*"gonna"*, *"dude"*, *"heck"*, *"slime"*, etc.) via `RIMURU_NOISE_RE`.
4. **Runs MDX isolation** on matched clips, then applies an `ffmpeg` cleanup chain:
   - `highpass=f=85` — removes sub-bass rumble
   - `afftdn=nf=-25` — FFT denoiser
   - `loudnorm=I=-16:TP=-1.5:LRA=7` — EBU R128 loudness normalization
   - Resamples to **32 kHz mono PCM s16le**
5. **Writes** cleaned clips to `/opt/raphael-tts-dataset/pure_sage/` with a `pure_sage_manifest.json`.

### `run_sage_finetune.py` — GPT-SoVITS Fine-Tuning Driver

1. **Copies** selected isolated vocal stems into `/opt/raphael-tts-dataset/train_sage/wavs/`, applying a highpass filter and resampling to 32 kHz.
2. **Builds** a `train.list` file mapping each clip path → experiment name → language → transcript text.
3. **Runs the GPT-SoVITS pipeline** in stages:
   - Extracts phonemes and BERT features using `chinese-roberta-wwm-ext-large` and `chinese-hubert-base` pretrained models.
   - Fine-tunes the **s2G** (text-to-mel) and **s2D** (mel-to-waveform) models from pretrained checkpoints (`s2G2333k.pth`, `s2D2333k.pth`).
   - Exports final weights to `/opt/gpt-sovits/custom_weights/`.

### `mine_and_align_sage.py` — Autonomous Dataset Miner

Deployed and executed via the `mine-sage-dataset.yml` Ansible playbook. This script mines additional Great Sage clips from source material and performs strict transcript alignment to ensure text-audio pairs are accurate for training.

---

## 3. How It Is Deployed & Wired Together

### Ansible Playbooks

| Playbook | Target Host | What It Does |
|----------|-------------|--------------|
| `curate-raphael-refs.yml` | `orin-nano` | Sets up venv, installs deps, deploys & runs `curate_refs.py` |
| `mine-sage-dataset.yml` | `orin-nano` | Copies & runs `mine_and_align_sage.py` |
| `inspect-tts-env.yml` | `orin-nano` | Fetches curation scripts to `/tmp/` for inspection |

### Dependency Installation

The `curate-raphael-refs.yml` playbook creates the virtualenv and installs:

- `numpy<2` — pinned to avoid NumPy 2.x breaking changes
- `onnxruntime` — runs the MDX separation model
- `audio-separator[cpu]` — the UVR/audio-separator toolkit

### Data Flow

```
worker-01 (raw audio)
  → orin-nano:/opt/raphael-tts-dataset/raw/
    → curate_refs.py (pre-screen → MDX isolate → STT transcribe)
      → /opt/raphael-tts-dataset/curated/
    → filter_pure_sage.py (regex filter → MDX isolate → ffmpeg cleanup)
      → /opt/raphael-tts-dataset/pure_sage/
    → run_sage_finetune.py (assemble train.list → GPT-SoVITS fine-tune)
      → /opt/gpt-sovits/custom_weights/
```

### Key Ports & Services

- **STT API** at `127.0.0.1:8001` — accepts multipart WAV uploads, returns JSON transcripts. Used by `curate_refs.py` for quality scoring.
- **GPT-SoVITS** runs on GPU (`_CUDA_VISIBLE_DEVICES=0`) during fine-tuning, using the dedicated venv at `/opt/gpt-sovits/venv/bin/python3`.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 01:37 AM EST.*
