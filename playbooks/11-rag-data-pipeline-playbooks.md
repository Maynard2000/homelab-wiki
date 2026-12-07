# RAG Data Pipeline Playbooks

## Overview

The RAG Data Pipeline is a multi-stage, Ansible-orchestrated system for harvesting, curating, and fine-tuning voice data to produce a custom TTS model of the Great Sage / Raphael character. It spans two worker nodes — an Alpine-based `pi4-worker-01` for raw audio harvesting and an `orin-nano` for GPU-accelerated vocal isolation, scoring, and model training. The entire pipeline is driven by Ansible playbooks stored in `homelab-iac/playbooks/` and supporting Python scripts in `homelab-iac/files/`.

---

## What Is Installed & Configured

| Component | Location | Purpose |
|---|---|---|
| `deploy_raphael_harvester.yml` | `playbooks/` | Deploys harvester scripts to `pi4-worker-01` |
| `harvest_dataset.py` | `/opt/raphael-tts/scripts/` | Downloads & silence-slices source audio |
| `curate_refs.py` | `/opt/raphael-tts-dataset/` | Scores, isolates vocals, transcribes clips |
| `filter_pure_sage.py` | `/opt/raphael-tts-dataset/` | Filters clips to Great Sage speech only |
| `run_sage_finetune.py` | `/opt/gpt-sovits/repo/` | Fine-tunes GPT-SoVITS v2 on curated clips |
| `inspect-tts-env.yml` | `playbooks/` | Fetches curation scripts from `orin-nano` for review |

---

## Stage-by-Stage Breakdown

### 1. Harvester Deployment (`deploy_raphael_harvester.yml`)

**Target:** `pi4-worker-01` (Alpine Linux), runs as `maynard` with `become: true`.

This playbook creates the directory tree under `/opt/raphael-tts/dataset/` with subdirectories `raw/` and `wavs/`. It then populates a `sources.txt` file containing base64-encoded YouTube URLs paired with comma-separated timestamp ranges (e.g., `00:03:25-00:04:45`). These ranges pinpoint Great Sage dialogue segments across multiple episodes.

The inline `harvest_dataset.py` script parses `sources.txt`, downloads audio via yt-dlp, and uses ffmpeg to silence-slice the raw audio into individual clips. Key parameters:

- **`--noise-db`**: default `-26.0` dB threshold for silence detection
- **`--min-silence`**: `0.30` seconds of silence required to trigger a cut
- **`--min-len`** / **`--max-len`**: clips must be between 1.8 and 11.0 seconds

An incremental log (`.sliced_raw.log`) tracks which clips have already been processed, making the harvester idempotent across re-runs. Output lands in `/opt/raphael-tts/dataset/wavs/` as `raphael_NNNN.wav` files.

### 2. Curation & Vocal Isolation (`curate_refs.py`)

**Target:** `orin-nano`, deployed via `curate-raphael-refs.yml`.

The playbook copies `curate_refs.py` to `{{ dataset_root }}/curate_refs.py` (owned by `maynard`, mode `0755`) and executes it using a dedicated virtualenv at `{{ curator_venv }}/bin/python3`. The script runs in three phases:

**Phase A — Pre-screening:** All `.wav` files in `/opt/raphael-tts-dataset/raw/` are analyzed for duration and signal-to-noise ratio (SNR). Clips must be between 4.0 and 11.0 seconds. The SNR is computed by comparing the 85th-percentile frame RMS (speech level) against the 15th-percentile frame RMS (noise floor) over 50ms windows. A duration penalty is applied — clips closest to 6.5 seconds score highest. The top 25 candidates are shortlisted.

**Phase B — MDX Vocal Stem Isolation:** Using the `audio_separator` library with the `UVR-MDX-NET-Inst_HQ_3.onnx` model, each shortlisted clip is run through vocal stem separation. Only the vocal stem is kept, written to `/opt/raphael-tts-dataset/isolated/`.

**Phase C — STT Transcription:** Each isolated clip is sent via multipart HTTP POST to a local speech-to-text service at `127.0.0.1:8001` (`/v1/audio/transcriptions`). The transcribed text is used downstream for content filtering.

The playbook then displays the top 5 curated clips via `ansible.builtin.debug`.

### 3. Great Sage Content Filtering (`filter_pure_sage.py`)

This script operates on the isolated clips and applies two regex filters:

- **`SAGE_START_RE`** — matches clips that begin with Great Sage's characteristic speech patterns: `"notice"`, `"answer"`, `"confirmed"`, `"understood"`, `"report"`, `"warning"`, `"affirmative"`, `"unique skill"`, `"deletion of data"`, etc.
- **`RIMURU_NOISE_RE`** — rejects clips containing casual/human speech markers: `"gonna"`, `"wanna"`, `"dude"`, `"slime"`, `"heck"`, `"awesome"`, etc.

Clips that pass both filters are moved to `/opt/raphael-tts-dataset/pure_sage/`. This ensures only clips with authentic Great Sage dialogue — not Rimuru's casual narration — make it into the training set.

### 4. Model Fine-Tuning (`run_sage_finetune.py`)

**Target:** `orin-nano`, runs from `/opt/gpt-sovits/repo/` using the venv at `/opt/gpt-sovits/venv/bin/python3`.

This script fine-tunes **GPT-SoVITS v2** on a hand-curated set of 8 Great Sage clips (identified by clip IDs like `0008`, `0009`, `0021`, etc.). The pipeline:

1. **Audio preparation:** Each isolated vocal clip is reprocessed via ffmpeg — high-pass filtered at 80 Hz, resampled to 32 kHz mono, encoded as 16-bit PCM — and written to `/opt/raphael-tts-dataset/train_sage/wavs/sage_NNNN.wav`.
2. **Training list generation:** A `train.list` file is created mapping each WAV to its transcript text in the format `path|experiment_name|language|text`.
3. **GPT-SoVITS v2 training:** The script orchestrates a 5-step training sequence using pretrained models:
   - **S2G** (`s2G2333k.pth`) and **S2D** (`s2D2333k.pth`) for the semantic-to-acoustic model
   - **S1 BERT** (`s1bert25hz-5kh-longer-epoch=12-step=369668.ckpt`) for text encoding
   - **Chinese RoBERTa** and **Chinese HuBERT** for phoneme and feature extraction
   - Experiment name: `raphael_sage`, logs in `/opt/gpt-sovits/custom_weights/`

All steps run on CUDA device 0 with `is_half: False` (full precision).

---

## Data Flow Summary

```
pi4-worker-01                          orin-nano
┌─────────────────────┐               ┌──────────────────────────────────┐
│ sources.txt         │               │                                  │
│   ↓ yt-dlp + ffmpeg │               │  raw/ ──→ curate_refs.py        │
│ harvest_dataset.py  │─── wavs ───→  │    ├─ pre-screen (SNR, duration)│
│   ↓                 │               │    ├─ MDX vocal isolation        │
│ /opt/raphael-tts/   │               │    ├─ STT @ 127.0.0.1:8001      │
│   dataset/wavs/     │               │    └─ curated/                  │
│   raphael_NNNN.wav  │               │         ↓                       │
└─────────────────────┘               │  filter_pure_sage.py            │
                                      │    └─ pure_sage/                │
                                      │         ↓                       │
                                      │  run_sage_finetune.py           │
                                      │    └─ GPT-SoVITS v2 training    │
                                      │         ↓                       │
                                      │  /opt/gpt-sovits/custom_weights/│
                                      └──────────────────────────────────┘
```

## Inspection & Review

The `inspect-tts-env.yml` playbook provides a lightweight audit mechanism. It targets `orin-nano`, fetches `curate_refs.py` and `filter_pure_sage.py` from `/opt/raphael-tts-dataset/` to `/tmp/orin-tts-inspect/` on the control node, enabling offline review of the curation logic without SSH-ing into the worker.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 07:18 AM EST.*
