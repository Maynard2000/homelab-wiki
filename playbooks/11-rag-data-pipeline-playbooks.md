# RAG Data Pipeline Playbooks

## Overview

The RAG Data Pipeline is a multi-stage, Ansible-orchestrated system for harvesting, curating, and fine-tuning voice data to produce a custom TTS model of the Great Sage / Raphael character. It spans two worker nodes — an Alpine-based `worker-01` for raw audio harvesting and `orin-nano` for GPU-accelerated vocal isolation, scoring, and model training. The entire pipeline is driven by Ansible playbooks stored in `homelab-iac/playbooks/` and supporting Python scripts in `homelab-iac/files/`.

> **Note:** The node formerly named `pi4-worker-01` was renamed to `worker-01`. All references in inventory, telemetry, and playbooks now use `worker-01`. IP addresses for `worker-01` and `orin-nano` are not present in the provided Canonical Git Files — consult `inventory.ini` for exact IPv4 assignments.

---

## What Is Installed & Configured

| Component | Node | Purpose |
|---|---|---|
| `deploy_raphael_harvester.yml` | `worker-01` | Deploys harvester scripts & sources |
| `harvest_dataset.py` | `worker-01` | Downloads & silence-slices audio |
| `curate_refs.py` | `orin-nano` | Scores, isolates, transcribes clips |
| `run_sage_finetune.py` | `orin-nano` | Fine-tunes GPT-SoVITS v2 |
| `inspect-tts-env.yml` | `orin-nano` | Fetches curation scripts for inspection |

---

## Stage-by-Stage Breakdown

### 1. Harvester Deployment (`deploy_raphael_harvester.yml`)

**Target:** `worker-01` (Alpine Linux), runs as `maynard` with `become: true`.

This playbook creates the directory tree under `/opt/raphael-tts/dataset/` with subdirectories `raw/` and `wavs/`. It then populates a `sources.txt` file containing base64-encoded YouTube URLs paired with comma-separated timestamp ranges (e.g., `00:03:25-00:04:45`). These ranges pinpoint Great Sage dialogue segments across four anime episodes and clips. The base64 encoding keeps raw URLs out of plaintext in the playbook.

The playbook also deploys `harvest_dataset.py` — an incremental batch harvester that:

- Parses `sources.txt` for URL + timestamp pairs
- Downloads audio via `yt-dlp` (implied by the subprocess calls)
- Slices each segment using `ffmpeg` silence detection
- Writes numbered clips as `raphael_NNN.wav` into `wavs/`
- Tracks progress via a `.sliced_raw.log` done-log to avoid re-processing

### 2. Curation & Scoring (`curate_refs.py`)

**Target:** `orin-nano`, deployed by `curate-raphael-refs.yml`.

This script is the quality gate of the pipeline. It operates on raw WAVs in `/opt/raphael-tts-dataset/raw/` and performs:

- **Pre-screening:** Analyzes each WAV for duration (4–11 seconds) and SNR (signal-to-noise ratio). Clips are scored using RMS energy percentiles — the 15th percentile serves as the noise floor, the 85th as speech level. A duration penalty penalizes clips far from the ideal ~6.5 seconds.
- **Shortlisting:** The top 25 scored clips advance to the next stage.
- **Vocal stem isolation:** Uses the `audio-separator` library with the `UVR-MDX-NET-Inst_HQ_3.onnx` model to strip instrumental noise, keeping only the vocal track.
- **STT transcription:** Sends isolated vocals to a local Whisper-compatible STT server at `127.0.0.1:8001` via the `/v1/audio/transcriptions` endpoint. Returns text for quality verification.
- **Output:** Final candidates land in `/opt/raphael-tts-dataset/curated/`.

The Ansible playbook (`curate-raphael-refs.yml`) sets up a Python virtual environment at `{{ curator_venv }}`, installs `numpy<2`, `onnxruntime`, and `audio-separator[cpu]`, then copies and runs the script.

### 3. Fine-Tuning (`run_sage_finetune.py`)

**Target:** `orin-nano`, GPU-accelerated.

This script fine-tunes **GPT-SoVITS v2** on curated Raphael voice clips. It:

- Takes 8 hand-picked clip IDs (e.g., `0008`, `0009`, `0021`) with known transcript text
- Pre-processes each clip via `ffmpeg`: highpass filter at 80 Hz, resample to 32 kHz mono, PCM 16-bit
- Builds a `train.list` file mapping WAV paths → speaker name → language → transcript
- Runs a 5-stage training pipeline using GPT-SoVITS pretrained models:
  - **Stage 1:** Phoneme & BERT feature extraction (using `chinese-roberta-wwm-ext-large` and `chinese-hubert-base`)
  - **Stage 2:** S2 model training (semantic token generation)
  - **Stage 3–5:** Additional S1/S2 refinement steps
- Outputs weights to `/opt/gpt-sovits/custom_weights/`

Key paths:
- Repo root: `/opt/gpt-sovits/repo`
- Python venv: `/opt/gpt-sovits/venv/bin/python3`
- Pretrained models: `/opt/gpt-sovits/repo/GPT_SoVITS/pretrained_models/`

### 4. Inspection Playbook (`inspect-tts-env.yml`)

A lightweight diagnostic playbook targeting `orin-nano`. It uses `ansible.builtin.fetch` to pull `curate_refs.py` and `filter_pure_sage.py` from `/opt/raphael-tts-dataset/` on the remote node back to the control node at `/tmp/orin-tts-inspect/`. Useful for reviewing what's actually deployed without SSH-ing in.

---

## Data Flow Summary

```
worker-01 (Alpine)          orin-nano (GPU)
──────────────────          ─────────────────
harvest_dataset.py          
  → raw/*.wav               
  → wavs/*.wav   ──────►   curate_refs.py
                              → isolated/*.wav
                              → curated/*.wav
                                 │
                                 ▼
                            run_sage_finetune.py
                              → custom_weights/
```

Audio moves from `worker-01` to `orin-nano` (likely via `rsync` or manual transfer — not explicitly automated in the provided playbooks). The curation and training stages run entirely on `orin-nano`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **RAG** | Retrieval-Augmented Generation | The pipeline's name; this wiki page documents the data pipeline that feeds RAG knowledge bases |
| **TTS** | Text-to-Speech | The end goal — training a custom voice model for Raphael |
| **STT** | Speech-to-Text | Used in curation to transcribe isolated vocals and verify clip quality |
| **SNR** | Signal-to-Noise Ratio | Key metric for pre-screening audio clips; higher = cleaner voice |
| **RMS** | Root Mean Square | Measures audio energy level; used to compute noise floor vs. speech level |
| **WAV** | Waveform Audio File Format | The audio container format used throughout the pipeline |
| **PCM** | Pulse-Code Modulation | Raw digital audio encoding; fine-tuning requires `pcm_s16le` |
| **BERT** | Bidirectional Encoder Representations from Transformers | GPT-SoVITS uses BERT for phoneme/feature extraction during training |
| **MD

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 11:22 AM EST.*
