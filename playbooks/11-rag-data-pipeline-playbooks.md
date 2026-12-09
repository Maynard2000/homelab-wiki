# RAG Data Pipeline Playbooks

## Overview

The RAG Data Pipeline is a multi-stage, Ansible-orchestrated system for harvesting, curating, and fine-tuning voice data to produce a custom TTS model of the Great Sage / Raphael character. It spans two worker nodes — an Alpine-based `pi4-worker-01` for raw audio harvesting and an `orin-nano` for GPU-accelerated vocal isolation, scoring, and model training. The entire pipeline is driven by Ansible playbooks stored in `homelab-iac/playbooks/` and supporting Python scripts in `homelab-iac/files/`.

---

## What Is Installed & Configured

| Component | Node | Purpose |
|---|---|---|
| `deploy_raphael_harvester.yml` | `pi4-worker-01` | Deploys harvester scripts |
| `harvest_dataset.py` | `pi4-worker-01` | Downloads & silence-slices audio |
| `curate_refs.py` | `orin-nano` | Scores, isolates, transcribes clips |
| `run_sage_finetune.py` | `orin-nano` | Fine-tunes GPT-SoVITS v2 |
| `inspect-tts-env.yml` | `orin-nano` | Fetches curation scripts for review |

---

## Stage-by-Stage Breakdown

### 1. Harvester Deployment (`deploy_raphael_harvester.yml`)

**Target:** `pi4-worker-01` (Alpine Linux), runs as `maynard` with `become: true`.

This playbook creates the directory tree under `/opt/raphael-tts/dataset/` with subdirectories `raw/` and `wavs/`. It then populates a `sources.txt` file containing base64-encoded YouTube URLs paired with comma-separated timestamp ranges (e.g., `00:03:25-00:04:45`). These ranges pinpoint Great Sage dialogue segments across multiple episodes.

The inline `harvest_dataset.py` script parses `sources.txt`, downloads each source via `yt-dlp`, and uses `ffmpeg` to silence-slice the audio into individual clips. It maintains an incremental `.sliced_raw.log` to avoid re-processing already-harvested segments. Clips are written as `raphael_NNNN.wav` into the `wavs/` directory with sequential numbering.

### 2. Curation & Vocal Isolation (`curate_refs.py`)

**Target:** `orin-nano` (GPU node)

This script operates on `/opt/raphael-tts-dataset/raw/` and performs three phases:

- **Pre-screening:** Analyzes each WAV for duration (4–11s window), RMS energy, and SNR (signal-to-noise ratio in dB). Clips are scored using a formula that penalizes durations far from the 6.5s sweet spot. The top 25 clips are shortlisted.
- **Vocal stem isolation:** Uses `audio-separator` with the `UVR-MDX-NET-Inst_HQ_3.onnx` model to strip instrumental/background audio, outputting clean vocal stems to `/opt/raphael-tts-dataset/isolated/`.
- **Transcription:** Sends each isolated clip to a local STT service at `127.0.0.1:8001` via the `/v1/audio/transcriptions` endpoint (multipart form upload). Transcribed text is used for downstream quality filtering.

Final curated clips land in `/opt/raphael-tts-dataset/curated/`.

### 3. Fine-Tuning (`run_sage_finetune.py`)

**Target:** `orin-nano` (GPU node, CUDA device 0)

This script fine-tunes **GPT-SoVITS v2** on a hand-picked set of 8 Great Sage clips (IDs: 0008, 0009, 0021, 0026, 0038, 0113, 0134, 0161). The pipeline:

- **Prepares training data:** Copies isolated vocals from `/opt/raphael-tts-dataset/isolated/`, applies a highpass filter at 80 Hz, resamples to 32 kHz mono PCM, and writes a `train.list` manifest.
- **Runs 5-stage training:** Extracts phonemes & BERT features → trains S2 (singing/vocal model) → trains S1 (duration/pitch predictor) → generates G2PW alignment → exports final weights.
- **Uses pretrained bases:** `s2G2333k.pth`, `s2D2333k.pth`, `s1bert25hz-5kh-longer` checkpoint, plus `chinese-roberta-wwm-ext-large` and `chinese-hubert-base` for feature extraction.
- **Outputs:** Custom weights saved to `/opt/gpt-sovits/custom_weights/`, experiment logs in `/opt/raphael-tts-dataset/train_sage/logs/raphael_sage/`.

---

## Data Flow Summary

```
pi4-worker-01                    orin-nano
─────────────                    ─────────
sources.txt → harvest_dataset.py
  → raw/*.wav ──────────────────→ curate_refs.py
                                    → pre-screen (SNR/duration)
                                    → UVR-MDX-NET isolation
                                    → STT @ 127.0.0.1:8001
                                    → curated/*.wav
                                    → run_sage_finetune.py
                                      → GPT-SoVITS v2 training
                                      → custom_weights/
```

---

## Key Ports & Services

- **STT Service** on `orin-nano` at `127.0.0.1:8001` — accepts multipart WAV uploads, returns JSON transcription. Used only during curation.
- **GPU (CUDA 0)** on `orin-nano` — dedicated to GPT-SoVITS training via `_CUDA_VISIBLE_DEVICES=0`.
- **yt-dlp + ffmpeg** on `pi4-worker-01` — no network ports exposed; outbound HTTPS only.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 02:19 AM EST.*
