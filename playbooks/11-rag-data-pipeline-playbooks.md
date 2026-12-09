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

The inline `harvest_dataset.py` script parses `sources.txt`, downloads each source via `yt-dlp`, and uses `ffmpeg` to silence-slice the audio into individual clips. It maintains an incremental `.sliced_raw.log` to avoid re-processing already-harvested segments. Clips are numbered sequentially (`raphael_0001.wav`, `raphael_0002.wav`, …) by scanning existing filenames for the highest index.

**Key paths on `pi4-worker-01`:**

- `/opt/raphael-tts/dataset/` — root dataset directory
- `/opt/raphael-tts/dataset/raw/` — raw sliced audio
- `/opt/raphael-tts/dataset/wavs/` — final numbered clips
- `/opt/raphael-tts/dataset/sources.txt` — URL + timestamp manifest
- `/opt/raphael-tts/dataset/.sliced_raw.log` — incremental progress log
- `/opt/raphael-tts/scripts/harvest_dataset.py` — harvester script

---

### 2. Curation & Vocal Isolation (`curate_refs.py`)

**Target:** `orin-nano` (GPU node).

This script reads raw WAVs from `/opt/raphael-tts-dataset/raw/` and performs a three-pass quality funnel:

1. **Pre-screening** — Each clip is analyzed for duration (must be 4–11 s) and SNR (signal-to-noise ratio computed from 50 ms frame RMS percentiles). Clips are scored as `snr_db − duration_penalty` and the top 25 are shortlisted.
2. **MDX Vocal Isolation** — The shortlisted clips are run through `UVR-MDX-NET-Inst_HQ_3.onnx` via the `audio-separator` library, producing clean vocal stems written to `/opt/raphael-tts-dataset/isolated/`.
3. **Transcription** — Each isolated vocal is POSTed as multipart form-data to a local speech-to-text service at `127.0.0.1:8001` (`/v1/audio/transcriptions`). The resulting text is paired with the clip metadata and written to `/opt/raphael-tts-dataset/curated/`.

**Key paths on `orin-nano`:**

- `/opt/raphael-tts-dataset/raw/` — input raw clips
- `/opt/raphael-tts-dataset/isolated/` — vocal stems
- `/opt/raphael-tts-dataset/curated/` — final scored + transcribed clips

---

### 3. Fine-Tuning (`run_sage_finetune.py`)

**Target:** `orin-nano` (GPU node).

This script drives a full GPT-SoVITS v2 fine-tuning run using a curated set of 8 clips (hardcoded IDs `0008`, `0009`, `0021`, `0026`, `0038`, `0113`, `0134`, `0161`). Each clip is:

- Copied from `/opt/raphael-tts-dataset/isolated/` into `/opt/raphael-tts-dataset/train_sage/wavs/`
- Re-encoded via `ffmpeg` (highpass 80 Hz, 32 kHz mono, PCM S16LE)
- Registered in a `train.list` manifest with the format `path|experiment|language|text`

The script then executes five sequential GPT-SoVITS training stages using pretrained weights from `/opt/gpt-sovits/repo/GPT_SoVITS/pretrained_models/`:

- **Stage 1:** Phoneme & BERT feature extraction (using `chinese-roberta-wwm-ext-large` and `chinese-hubert-base`)
- **Stages 2–5:** S2G/S2D model training, S1 BERT training, and final synthesis model assembly

Output experiment logs land in `/opt/raphael-tts-dataset/train_sage/logs/raphael_sage/`. Final weights are exported to `/opt/gpt-sovits/custom_weights/`.

**Key paths on `orin-nano`:**

- `/opt/gpt-sovits/repo/` — GPT-SoVITS source tree
- `/opt/gpt-sovits/venv/bin/python3` — dedicated Python venv
- `/opt/gpt-sovits/custom_weights/` — exported model weights
- `/opt/raphael-tts-dataset/train_sage/` — training data & logs

---

## Data Flow Summary

```
pi4-worker-01                    orin-nano
┌─────────────────┐             ┌──────────────────────┐
│ yt-dlp download │             │                      │
│ ffmpeg slicing  │──raw WAVs──▶│ curate_refs.py       │
│ (harvest_dataset│             │  • SNR scoring       │
│  .py)           │             │  • MDX isolation     │
└─────────────────┘             │  • STT @ :8001       │
                                │         │            │
                                │         ▼            │
                                │ run_sage_finetune.py │
                                │  • GPT-SoVITS v2     │
                                │  • 5-stage training  │
                                └──────────────────────┘
```

The pipeline is fully Ansible-deployed: `deploy_raphael_harvester.yml` handles the Alpine worker, while the curation and fine-tuning scripts are invoked manually or via separate orchestration on the Orin Nano.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 05:51 PM EST.*
