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

---

## Stage-by-Stage Breakdown

### 1. Harvester Deployment (`deploy_raphael_harvester.yml`)

**Target:** `pi4-worker-01` (Alpine Linux), runs as `maynard` with `become: true`.

This playbook creates the directory tree under `/opt/raphael-tts/dataset/` with subdirectories `raw/` and `wavs/`. It then populates a `sources.txt` file containing base64-encoded YouTube URLs paired with comma-separated timestamp ranges (e.g., `00:03:25-00:04:45`). These ranges pinpoint Great Sage dialogue segments across multiple episodes.

The inline `harvest_dataset.py` script parses `sources.txt`, downloads each source via `yt-dlp`, and uses `ffmpeg` to silence-slice the audio into individual clips. It maintains an incremental `.sliced_raw.log` to avoid re-processing already-harvested segments. Clips are numbered sequentially (`raphael_0001.wav`, `raphael_0002.wav`, …) by scanning existing files in `wavs/`.

### 2. Curation & Scoring (`curate_refs.py`)

**Target:** `orin-nano` (GPU node)

This script operates on three directories:

- **Input:** `/opt/raphael-tts-dataset/raw/` — raw WAV clips from the harvester
- **Isolated:** `/opt/raphael-tts-dataset/isolated/` — vocal stems post-separation
- **Curated:** `/opt/raphael-tts-dataset/curated/` — final training-ready clips

**Pipeline logic:**

1. **Pre-screening** — Each raw WAV is analyzed for duration (must be 4–11 s) and SNR (signal-to-noise ratio computed from 50 ms frame RMS percentiles). Clips are scored as `snr_db − duration_penalty` and the top 25 are shortlisted.
2. **Vocal stem isolation** — The shortlisted clips are passed through `audio_separator` using the `UVR-MDX-NET-Inst_HQ_3.onnx` model to extract clean vocal stems.
3. **Transcription** — Each isolated vocal is sent to a local STT service at `127.0.0.1:8001` via a multipart HTTP POST to `/v1/audio/transcriptions`. The returned text is stored alongside the clip metadata.

### 3. Fine-Tuning (`run_sage_finetune.py`)

**Target:** `orin-nano` (GPU node)

This script drives a full GPT-SoVITS v2 fine-tune using a curated set of 8 clips (IDs `0008` through `0161`), each paired with its ground-truth transcript.

**Steps executed:**

1. **Audio prep** — Each isolated vocal WAV is resampled to 32 kHz mono PCM via `ffmpeg` with an 80 Hz highpass filter.
2. **Training list generation** — A `train.list` file is written mapping each WAV to the experiment name `raphael_sage` with its transcript.
3. **5-stage training** — Phoneme/BERT extraction → S2 model training → S1 model training → inference export → weight packaging into `/opt/gpt-sovits/custom_weights/`.

Pretrained weights are sourced from `/opt/gpt-sovits/repo/GPT_SoVITS/pretrained_models/` (v2final-pretrained checkpoints, Chinese RoBERTa, and HuBERT).

---

## Data Flow Summary

```
pi4-worker-01                    orin-nano
─────────────                    ─────────
yt-dlp download                  
  → ffmpeg silence-slice         
  → /opt/raphael-tts/dataset/    
         │                       
         ▼                       
  raw WAVs ──────────────────►  curate_refs.py
                                  → SNR scoring (top 25)
                                  → UVR-MDX vocal isolation
                                  → STT @ 127.0.0.1:8001
                                  → /opt/raphael-tts-dataset/curated/
                                       │
                                       ▼
                                  run_sage_finetune.py
                                  → ffmpeg resample (32kHz mono)
                                  → GPT-SoVITS v2 5-stage train
                                  → /opt/gpt-sovits/custom_weights/
```

---

## Key Paths & Ports

| Item | Detail |
|---|---|
| Harvester scripts | `/opt/raphael-tts/scripts/` on `pi4-worker-01` |
| Dataset staging | `/opt/raphael-tts/dataset/` on `pi4-worker-01` |
| Curation dataset | `/opt/raphael-tts-dataset/` on `orin-nano` |
| STT endpoint | `127.0.0.1:8001` on `orin-nano` |
| GPT-SoVITS repo | `/opt/gpt-sovits/repo` on `orin-nano` |
| Custom weights output | `/opt/gpt-sovits/custom_weights/` on `orin-nano` |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 05:25 AM EST.*
