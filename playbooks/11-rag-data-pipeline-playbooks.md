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
- `/opt/raphael-tts/dataset/.sliced_raw.log` — incremental progress log
- `/opt/raphael-tts/scripts/harvest_dataset.py` — harvester script

---

### 2. Curation & Vocal Isolation (`curate_refs.py`)

**Target:** `orin-nano` (GPU node). Reads from `/opt/raphael-tts-dataset/raw/`.

This script performs three passes over raw WAV clips:

1. **Pre-screening** — Each clip is analyzed for duration (must be 4–11 s) and SNR (signal-to-noise ratio computed via frame-level RMS percentiles). Clips are scored as `snr_db − duration_penalty` and the top 25 are shortlisted.
2. **MDX Vocal Isolation** — The shortlisted clips are run through `audio_separator` using the `UVR-MDX-NET-Inst_HQ_3.onnx` model to extract clean vocal stems. Output lands in `/opt/raphael-tts-dataset/isolated/`.
3. **Transcription** — Isolated vocals are sent to a local Whisper STT endpoint at `127.0.0.1:8001` via the `/v1/audio/transcriptions` API. Transcribed text is paired with clip metadata and written to `/opt/raphael-tts-dataset/curated/`.

**Key paths on `orin-nano`:**

- `/opt/raphael-tts-dataset/raw/` — input clips from harvester
- `/opt/raphael-tts-dataset/isolated/` — vocal stem outputs
- `/opt/raphael-tts-dataset/curated/` — final scored + transcribed clips

---

### 3. Model Fine-Tuning (`run_sage_finetune.py`)

**Target:** `orin-nano`. Uses GPT-SoVITS v2 pretrained weights at `/opt/gpt-sovits/repo/GPT_SoVITS/`.

This script takes the curated vocal stems (specific clip IDs hardcoded in a `CLIPS` list with their reference text), resamples them via `ffmpeg` to 32 kHz mono PCM, and writes a `train.list` manifest. It then orchestrates a five-step GPT-SoVITS v2 fine-tune:

1. **Phoneme & BERT feature extraction** — Uses `chinese-roberta-wwm-ext-large` and `chinese-hubert-base` pretrained models.
2. **S1 (text-to-semantic) training** — Initializes from `s1bert25hz-5kh-longer-epoch=12-step=369668.ckpt`.
3. **S2 (semantic-to-mel) training** — Initializes from `s2G2333k.pth` / `s2D2333k.pth`.
4. **VITS inference export** — Exports final weights.
5. **Weight packaging** — Copies final model to `/opt/gpt-sovits/custom_weights/`.

**Key paths on `orin-nano`:**

- `/opt/gpt-sovits/repo/` — GPT-SoVITS source tree
- `/opt/gpt-sovits/venv/bin/python3` — dedicated Python venv
- `/opt/raphael-tts-dataset/train_sage/` — training manifest & logs
- `/opt/gpt-sovits/custom_weights/` — final exported model

---

## Data Flow Summary

```
pi4-worker-01                    orin-nano
┌──────────────────┐            ┌───────────────────────────┐
│ yt-dlp download  │            │ curate_refs.py            │
│ ffmpeg slicing   │──raw WAVs──▶  pre-screen (SNR/duration)│
│ harvest_dataset  │            │  MDX vocal isolation      │
└──────────────────┘            │  Whisper STT (:8001)      │
                                │         │                 │
                                │         ▼                 │
                                │ run_sage_finetune.py      │
                                │  GPT-SoVITS v2 (5 steps)  │
                                │         │                 │
                                │         ▼                 │
                                │ custom_weights/           │
                                └───────────────────────────┘
```

The pipeline is fully Ansible-driven: `deploy_raphael_harvester.yml` bootstraps the harvester on `pi4-worker-01`, while the curation and fine-tuning scripts on `orin-nano` are invoked manually or via subsequent playbooks once raw data is available.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 08:31 AM EST.*
