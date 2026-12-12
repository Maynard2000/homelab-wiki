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

This playbook creates the directory tree under `/opt/raphael-tts/dataset/` with subdirectories `raw/` and `wavs/`. It then populates a `sources.txt` file containing base64-encoded YouTube URLs paired with comma-separated timestamp ranges (e.g., `00:03:25-00:04:45`). These ranges pinpoint Great Sage dialogue segments across multiple anime episodes and Season 1 full-episode sources.

The playbook also deploys `harvest_dataset.py` — an incremental batch harvester that:

- Reads `sources.txt` and downloads each YouTube segment via `yt-dlp`
- Uses `ffmpeg` to silence-slice the downloaded audio into individual clips
- Names clips sequentially as `raphael_0001.wav`, `raphael_0002.wav`, etc.
- Tracks progress via a `.sliced_raw.log` file to avoid re-processing

### 2. Curation & Scoring (`curate_refs.py`)

**Target:** `orin-nano`, dataset root at `/opt/raphael-tts-dataset/`.

This script performs a multi-pass quality funnel:

- **Pre-screening:** Analyzes every raw WAV for duration (4–11s window) and SNR (signal-to-noise ratio). Clips are scored using RMS energy percentiles — the 15th percentile becomes the noise floor, the 85th percentile the speech level. A duration penalty is applied if clips deviate from the ideal ~6.5s target.
- **Shortlisting:** The top 25 scored clips advance to vocal stem isolation.
- **MDX Vocal Separation:** Uses the `UVR-MDX-NET-Inst_HQ_3` ONNX model via `audio-separator` to strip instrumental noise, keeping only the vocal stem.
- **STT Transcription:** Sends isolated clips to a local Whisper-compatible STT endpoint at `127.0.0.1:8001` (`/v1/audio/transcriptions`) for text transcription.
- **Output:** Final candidates land in `/opt/raphael-tts-dataset/curated/`.

The companion playbook `curate-raphael-refs.yml` sets up a Python virtual environment on `orin-nano`, installs `numpy<2`, `onnxruntime`, and `audio-separator[cpu]`, then deploys and runs `curate_refs.py`.

### 3. Fine-Tuning (`run_sage_finetune.py`)

**Target:** `orin-nano`, using GPT-SoVITS v2 at `/opt/gpt-sovits/repo`.

This script takes curated vocal clips and produces a fine-tuned TTS model through a 5-stage process:

1. **Audio Preparation:** Each isolated clip is resampled to 32kHz mono PCM via `ffmpeg` with an 80Hz highpass filter.
2. **Training List Generation:** A `train.list` file maps each WAV to its transcript text in GPT-SoVITS format.
3. **Phoneme & BERT Feature Extraction:** Runs GPT-SoVITS's data preparation pipeline using Chinese-RoBERTa and HuBERT pretrained models.
4. **S2 Model Training:** Fine-tunes the semantic-to-mel decoder using pretrained weights (`s2G2333k.pth`, `s2D2333k.pth`).
5. **Weight Export:** Final weights are saved to `/opt/gpt-sovits/custom_weights/`.

The script hardcodes 8 specific clip IDs with their expected transcripts — these are the highest-confidence Raphael dialogue lines selected during curation.

### 4. Environment Inspection (`inspect-tts-env.yml`)

A lightweight diagnostic playbook that fetches `curate_refs.py` and `filter_pure_sage.py` from `orin-nano`'s `/opt/raphael-tts-dataset/` to the control node's `/tmp/orin-tts-inspect/` for offline review.

---

## Data Flow Summary

```
worker-01                          orin-nano
─────────                          ─────────
YouTube sources.txt
    │ harvest_dataset.py
    ▼
/opt/raphael-tts/dataset/raw/  ──►  /opt/raphael-tts-dataset/raw/
                                    curate_refs.py (score → isolate → STT)
                                        │
                                        ▼
                                    /opt/raphael-tts-dataset/curated/
                                        │ run_sage_finetune.py
                                        ▼
                                    /opt/gpt-sovits/custom_weights/
```

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **RAG** | Retrieval-Augmented Generation | The pipeline feeds curated voice data into RAG-driven TTS responses |
| **TTS** | Text-to-Speech | The end goal — a custom voice model for Raphael |
| **STT** | Speech-to-Text | Used in curation to transcribe isolated clips for training labels |
| **SNR** | Signal-to-Noise Ratio | Primary quality metric for pre-screening raw audio clips |
| **RMS** | Root Mean Square | Energy measurement used to calculate SNR and detect silence |
| **MDX** | Music Demixing (UVR) | The ONNX model family used for vocal/instrumental stem separation |
| **ONNX** | Open Neural Network Exchange | Portable model format for running MDX inference on CPU/GPU |
| **BERT** | Bidirectional Encoder Representations from Transformers | Feature extractor in GPT-SoVITS for phoneme alignment |
| **PCM** | Pulse-Code Modulation | Raw audio format; clips are converted to `pcm_s16le` for training |
| **IaC** | Infrastructure as Code | Ansible playbooks make the entire pipeline reproducible |
| **WAV** | Waveform Audio File | Container format for all audio throughout the pipeline |
| **GPU** | Graphics Processing Unit | `orin-nano` uses CUDA for accelerated model training |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's GPU compute platform; `_CUDA_VISIBLE_DEVICES` controls device assignment |
| **Venv** | Virtual Environment | Isolated Python environments prevent dependency conflicts on shared

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 06:53 PM EST.*
