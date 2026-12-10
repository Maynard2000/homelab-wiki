# RAG Data Pipeline Playbooks

## Overview

The RAG Data Pipeline is a multi-stage, Ansible-orchestrated system for harvesting, curating, and fine-tuning voice data to produce a custom TTS model of the Great Sage / Raphael character. It spans two worker nodes — an Alpine-based `worker-01` for raw audio harvesting and an `orin-nano` for GPU-accelerated vocal isolation, scoring, and model training. The entire pipeline is driven by Ansible playbooks stored in `homelab-iac/playbooks/` and supporting Python scripts in `homelab-iac/files/`.

> **Note:** The node formerly named `pi4-worker-01` was renamed to `worker-01` (commit `da25942`). All references in inventory, telemetry, and playbooks now use `worker-01`. IP addresses for `worker-01` and `orin-nano` are not present in the provided Canonical Git Files — consult `inventory.ini` for exact IPv4 assignments.

---

## What Is Installed & Configured

| Component | Node | Purpose |
|---|---|---|
| `deploy_raphael_harvester.yml` | `worker-01` | Deploys harvester scripts & sources |
| `harvest_dataset.py` | `worker-01` | Downloads & silence-slices audio |
| `curate_refs.py` | `orin-nano` | Scores, isolates, transcribes clips |
| `run_sage_finetune.py` | `orin-nano` | Fine-tunes GPT-SoVITS v2 |

---

## Stage-by-Stage Breakdown

### 1. Harvester Deployment (`deploy_raphael_harvester.yml`)

**Target:** `worker-01` (Alpine Linux), runs as `maynard` with `become: true`.

This playbook creates the directory tree under `/opt/raphael-tts/dataset/` with subdirectories `raw/` and `wavs/`. It then populates a `sources.txt` file containing base64-encoded YouTube URLs paired with comma-separated timestamp ranges (e.g., `00:03:25-00:04:45`). These ranges pinpoint Great Sage dialogue segments across multiple episodes — Episode 1, Episode 2, a Season 2 clip, and a full Season 1 episode.

The inline `harvest_dataset.py` script parses `sources.txt`, downloads each source via `yt-dlp`, and uses `ffmpeg` to silence-slice the audio into individual clips. It maintains an incremental `.sliced_raw.log` to avoid re-processing already-harvested segments, assigning sequential clip indices (`raphael_0001.wav`, `raphael_0002.wav`, etc.).

### 2. Curation & Vocal Isolation (`curate-raphael-refs.yml`)

**Target:** `orin-nano`, runs as `maynard` with `become: true`.

This playbook installs `ffmpeg`, `libsndfile1`, and `python3-venv` on `orin-nano`, then deploys `curate_refs.py` into `/opt/raphael-tts-dataset/`. The script executes inside a dedicated virtualenv at `/opt/raphael-tts-dataset/venv`.

**`curate_refs.py` pipeline:**

- **Pre-screening:** Scans all raw WAVs in `/opt/raphael-tts-dataset/raw/`, computes duration, RMS, and SNR (signal-to-noise ratio in dB) using numpy frame analysis. Clips must be 4–11 seconds long. The top 25 by score are shortlisted.
- **Vocal stem isolation:** Uses `audio-separator` with the `UVR-MDX-NET-Inst_HQ_3.onnx` model to strip instrumental content, outputting vocal-only WAVs to `/opt/raphael-tts-dataset/isolated/`.
- **STT transcription:** Sends each isolated clip to a local Whisper-compatible STT endpoint at `127.0.0.1:8001` via the `/v1/audio/transcriptions` API (multipart form upload, 30s timeout). Transcribed text is used to validate that the clip contains Great Sage dialogue.
- **Final output:** Top 5 curated clips are printed to stdout for review.

### 3. Fine-Tuning (`run_sage_finetune.py`)

**Target:** `orin-nano`, GPU-accelerated (`_CUDA_VISIBLE_DEVICES=0`).

This script fine-tunes **GPT-SoVITS v2** using curated vocal clips. It operates from `/opt/gpt-sovits/repo` with a dedicated venv at `/opt/gpt-sovits/venv/bin/python3`.

**Training flow:**

- **Clip preparation:** Selects 8 specific curated clips (IDs `0008`, `0009`, `0021`, `0026`, `0038`, `0113`, `0134`, `0161`) from the isolated directory. Each is re-processed via `ffmpeg` — highpass at 80 Hz, resampled to 32 kHz mono PCM S16LE — and placed in `/opt/raphael-tts-dataset/train_sage/wavs/`.
- **Train list generation:** Writes a `train.list` file mapping each WAV to the experiment name `raphael_sage`, language `en`, and the known dialogue text.
- **Pretrained model paths:** Uses GPT-SoVITS v2 pretrained weights (`s2G2333k.pth`, `s2D2333k.pth`, `s1bert25hz` checkpoint), Chinese RoBERTa BERT features, and Chinese HuBERT for phoneme extraction.
- **5-step training:** Extracts phonemes & BERT features → trains S2 model → trains S1 model → generates final weights → exports to `/opt/gpt-sovits/custom_weights/`.

---

## Data Flow Summary

```
worker-01                          orin-nano
─────────                         ──────────
yt-dlp download                   
  → ffmpeg silence-slice          
  → /opt/raphael-tts/dataset/raw/ 
        │                         
        └──── rsync/copy ────────→ /opt/raphael-tts-dataset/raw/
                                   → SNR pre-screening (top 25)
                                   → UVR-MDX vocal isolation
                                   → STT @ 127.0.0.1:8001
                                   → /opt/raphael-tts-dataset/curated/
                                   → ffmpeg 32kHz normalize
                                   → GPT-SoVITS v2 fine-tune
                                   → /opt/gpt-sovits/custom_weights/
```

---

## Key Ports & Endpoints

- **STT (Whisper):** `127.0.0.1:8001` on `orin-nano` — local inference, no external exposure.
- **No other network ports** are opened by the pipeline; all processing is local to each node.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 02:06 PM EST.*
