# RAG Data Pipeline Playbooks

## Overview

The RAG Data Pipeline is a multi-stage, Ansible-orchestrated system for harvesting, curating, and fine-tuning voice data to produce a custom TTS model of the Great Sage / Raphael character. It spans two worker nodes — an Alpine-based `pi4-worker-01` for raw audio harvesting and an `orin-nano` for GPU-accelerated vocal isolation, scoring, and model training. The entire pipeline is driven by Ansible playbooks stored in `homelab-iac/playbooks/` and supporting Python scripts in `homelab-iac/files/`.

---

## What Is Installed & Configured

| Component | Node (`hostname` / IP) | Purpose |
|---|---|---|
| `deploy_raphael_harvester.yml` | `pi4-worker-01` | Deploys harvester scripts & sources |
| `harvest_dataset.py` | `pi4-worker-01` | Downloads & silence-slices audio |
| `curate_refs.py` | `orin-nano` | Scores, isolates, transcribes clips |
| `run_sage_finetune.py` | `orin-nano` | Fine-tunes GPT-SoVITS v2 |

> **Note:** IP addresses for `pi4-worker-01` and `orin-nano` are not present in the provided Canonical Git Files. Consult the inventory file (`hosts.yml` or equivalent) for exact IPv4 assignments.

---

## Stage-by-Stage Breakdown

### 1. Harvester Deployment (`deploy_raphael_harvester.yml`)

**Target:** `pi4-worker-01` (Alpine Linux), runs as `maynard` with `become: true`.

This playbook creates the directory tree under `/opt/raphael-tts/dataset/` with subdirectories `raw/` and `wavs/`. It then populates a `sources.txt` file containing base64-encoded YouTube URLs paired with comma-separated timestamp ranges (e.g., `00:03:25-00:04:45`). These ranges pinpoint Great Sage dialogue segments across multiple episodes.

The inline `harvest_dataset.py` script parses `sources.txt`, downloads each source via `yt-dlp`, and uses `ffmpeg` to silence-slice the audio into individual clips. It maintains an incremental `.sliced_raw.log` to avoid re-processing already-harvested segments. Clips are numbered sequentially (`raphael_0001.wav`, `raphael_0002.wav`, …) by scanning existing files and picking the next index.

**Key paths on `pi4-worker-01`:**

- `/opt/raphael-tts/dataset/` — root dataset directory
- `/opt/raphael-tts/dataset/raw/` — raw sliced audio
- `/opt/raphael-tts/dataset/wavs/` — final numbered clips
- `/opt/raphael-tts/dataset/sources.txt` — URL + timestamp manifest
- `/opt/raphael-tts/dataset/.sliced_raw.log` — incremental progress log
- `/opt/raphael-tts/scripts/harvest_dataset.py` — harvester script

---

### 2. Curation & Vocal Isolation (`curate_refs.py`)

**Target:** `orin-nano` (GPU node)

This script operates on raw WAVs from `/opt/raphael-tts-dataset/raw/` and performs three phases:

- **Pre-screening:** Analyzes each WAV for duration (4–11 s window) and SNR (signal-to-noise ratio computed via frame-level RMS percentiles). Clips are scored as `snr_db − duration_penalty` and the top 25 are shortlisted.
- **Vocal stem isolation:** Runs `audio_separator` with the `UVR-MDX-NET-Inst_HQ_3.onnx` model to extract clean vocal stems, writing results to `/opt/raphael-tts-dataset/isolated/`.
- **Transcription:** Sends each isolated clip to a local STT service at `127.0.0.1:8001` via the `/v1/audio/transcriptions` endpoint (multipart form upload). Transcribed text is stored alongside the curated set in `/opt/raphael-tts-dataset/curated/`.

**Key paths on `orin-nano`:**

- `/opt/raphael-tts-dataset/raw/` — input raw clips
- `/opt/raphael-tts-dataset/isolated/` — vocal-isolated stems
- `/opt/raphael-tts-dataset/curated/` — final curated + transcribed set

---

### 3. Fine-Tuning (`run_sage_finetune.py`)

**Target:** `orin-nano` (GPU node)

This script drives a full GPT-SoVITS v2 fine-tuning run using a hand-picked set of 8 clips (IDs `0008`, `0009`, `0021`, `0026`, `0038`, `0113`, `0134`, `0161`). For each clip it:

1. Copies the isolated vocal WAV from `/opt/raphael-tts-dataset/isolated/`
2. Re-encodes via `ffmpeg` (highpass 80 Hz, 32 kHz mono, PCM S16LE) into `/opt/raphael-tts-dataset/train_sage/wavs/`
3. Builds a `train.list` manifest mapping each WAV to its transcript

It then executes a 5-step GPT-SoVITS pipeline:

- **Step 1:** Extract phonemes & BERT features (using `chinese-roberta-wwm-ext-large` and `chinese-hubert-base`)
- **Steps 2–5:** S2 model training, S1 training, inference, and export

Pretrained weights are sourced from `/opt/gpt-sovits/repo/GPT_SoVITS/pretrained_models/`. Final custom weights land in `/opt/gpt-sovits/custom_weights/`.

**Key paths on `orin-nano`:**

- `/opt/gpt-sovits/repo/` — GPT-SoVITS repository root
- `/opt/gpt-sovits/venv/bin/python3` — dedicated Python venv
- `/opt/raphael-tts-dataset/train_sage/` — training data & logs
- `/opt/gpt-sovits/custom_weights/` — exported fine-tuned model

---

## Data Flow Summary

```
pi4-worker-01                    orin-nano
┌─────────────────┐             ┌──────────────────────────┐
│ sources.txt     │             │ curate_refs.py           │
│   ↓ yt-dlp      │  raw WAVs   │   ↓ pre-screen (SNR)     │
│ harvest_dataset │ ──────────► │   ↓ UVR-MDX isolation    │
│   ↓ ffmpeg      │             │   ↓ STT @ 127.0.0.1:8001│
│ slice → wavs/   │             │   ↓ run_sage_finetune.py │
└─────────────────┘             │   ↓ GPT-SoVITS v2 train  │
                                └──────────────────────────┘
```

Raw audio is harvested on the Pi 4, transferred to the Orin Nano, curated and isolated, then fed into the GPT-SoVITS fine-tuning pipeline to produce a custom Raphael voice model.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 09:37 PM EST.*
