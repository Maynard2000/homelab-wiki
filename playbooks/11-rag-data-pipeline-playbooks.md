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

The inline `harvest_dataset.py` script parses `sources.txt`, downloads each source via `yt-dlp`, and uses `ffmpeg` to silence-slice the audio into individual clips. It maintains an incremental `.sliced_raw.log` to avoid re-processing already-harvested segments. Clips are numbered sequentially (`raphael_0001.wav`, `raphael_0002.wav`, …) by scanning existing filenames and picking the next index.

**Key paths on `pi4-worker-01`:**

- `/opt/raphael-tts/dataset/` — root dataset directory
- `/opt/raphael-tts/dataset/raw/` — raw sliced audio
- `/opt/raphael-tts/dataset/wavs/` — final numbered clips
- `/opt/raphael-tts/dataset/sources.txt` — URL + timestamp manifest
- `/opt/raphael-tts/scripts/harvest_dataset.py` — harvester script

---

### 2. Curation & Scoring (`curate_refs.py`)

**Target:** `orin-nano` (GPU node)

This script processes raw WAV clips through a multi-stage quality funnel:

1. **Pre-screening** — Analyzes each WAV for duration (4–11 s window) and SNR (signal-to-noise ratio computed via frame-level RMS percentiles). Clips are scored as `snr_db − duration_penalty` and the top 25 are shortlisted.
2. **Vocal stem isolation** — Uses `audio_separator` with the `UVR-MDX-NET-Inst_HQ_3.onnx` model to strip instrumental bleed, outputting vocal-only WAVs to `/opt/raphael-tts-dataset/isolated/`.
3. **Transcription** — Sends each isolated clip to a local Whisper STT endpoint at `127.0.0.1:8001` via multipart POST to `/v1/audio/transcriptions`. Transcribed text is paired with the clip for training label generation.

**Key paths on `orin-nano`:**

- `/opt/raphael-tts-dataset/raw/` — input raw clips
- `/opt/raphael-tts-dataset/isolated/` — vocal-isolated stems
- `/opt/raphael-tts-dataset/curated/` — final curated clips with metadata

---

### 3. Fine-Tuning (`run_sage_finetune.py`)

**Target:** `orin-nano` (GPU node), uses GPT-SoVITS v2

This script drives the full fine-tune pipeline for the custom Raphael voice model:

1. **Audio preparation** — Takes 8 curated vocal clips (hardcoded clip IDs like `0008`, `0009`, etc.), applies a highpass filter at 80 Hz, resamples to 32 kHz mono PCM, and copies them into `/opt/raphael-tts-dataset/train_sage/wavs/`.
2. **Training list generation** — Writes a `train.list` file mapping each WAV to its transcript text in GPT-SoVITS format.
3. **5-stage training** — Executes GPT-SoVITS v2 training steps (phoneme extraction, BERT features, S2 model training, etc.) using pretrained weights from `/opt/gpt-sovits/repo/GPT_SoVITS/pretrained_models/`.

**Key paths on `orin-nano`:**

- `/opt/gpt-sovits/repo/` — GPT-SoVITS repository root
- `/opt/gpt-sovits/venv/bin/python3` — dedicated Python venv
- `/opt/gpt-sovits/custom_weights/` — output model weights
- `/opt/raphael-tts-dataset/train_sage/` — training data & logs

---

## Data Flow Summary

```
pi4-worker-01                    orin-nano
┌─────────────────┐             ┌──────────────────────┐
│ yt-dlp download │             │ curate_refs.py       │
│ ffmpeg slicing  │──raw WAVs──▶│  • SNR scoring       │
│ harvest_dataset │             │  • MDX isolation     │
└─────────────────┘             │  • Whisper STT :8001 │
                                └──────────┬───────────┘
                                           │ isolated vocals
                                ┌──────────▼───────────┐
                                │ run_sage_finetune.py │
                                │  • GPT-SoVITS v2     │
                                │  • Custom weights out│
                                └──────────────────────┘
```

The pipeline is fully Ansible-driven: `deploy_raphael_harvester.yml` bootstraps the harvester on `pi4-worker-01`, while the curation and training scripts run manually or via separate orchestration on `orin-nano`. All audio artifacts flow left-to-right from raw harvest through isolation to final model weights.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 02:43 PM EST.*
