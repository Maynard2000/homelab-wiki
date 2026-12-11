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

This playbook creates the directory tree under `/opt/raphael-tts/dataset/` with subdirectories `raw/` and `wavs/`. It then populates a `sources.txt` file containing base64-encoded YouTube URLs paired with comma-separated timestamp ranges (e.g., `00:03:25-00:04:45`). These ranges pinpoint Great Sage dialogue segments across multiple episodes — Episode 1, Episode 2, Season 1 full episodes, and a Season 2 clip.

The playbook also deploys `harvest_dataset.py` inline via `ansible.builtin.copy`. This script:

- Parses `sources.txt` for URL + timestamp pairs
- Uses `yt-dlp` (or similar) to download each source
- Runs `ffmpeg` silence-slicing to cut individual clips at the specified ranges
- Writes numbered WAV files (`raphael_0001.wav`, `raphael_0002.wav`, …) into `wavs/`
- Maintains a `.sliced_raw.log` for incremental re-runs (idempotent harvesting)

### 2. Curation & Scoring (`curate_refs.py`)

**Target:** `orin-nano`, dataset root at `/opt/raphael-tts-dataset/`.

This script performs a multi-pass quality filter:

- **Pre-screening:** Analyzes every raw WAV in `/opt/raphael-tts-dataset/raw/` for duration (4–11 s window), RMS energy, and SNR (signal-to-noise ratio in dB). Clips are scored as `snr_db − duration_penalty` and the top 25 are shortlisted.
- **Vocal stem isolation:** Uses `audio-separator` with the `UVR-MDX-NET-Inst_HQ_3.onnx` model to strip instrumental noise, outputting vocal-only WAVs to `/opt/raphael-tts-dataset/isolated/`.
- **STT transcription:** Sends each isolated clip to a local Whisper-compatible STT endpoint at `127.0.0.1:8001` (`/v1/audio/transcriptions`) to produce ground-truth text labels.
- **Final curation:** Writes passing clips to `/opt/raphael-tts-dataset/curated/` with metadata.

The companion playbook `curate-raphael-refs.yml` sets up a Python virtualenv (`curator_venv`), installs `numpy<2`, `onnxruntime`, and `audio-separator[cpu]`, then copies and executes `curate_refs.py`.

### 3. Model Fine-Tuning (`run_sage_finetune.py`)

**Target:** `orin-nano`, using GPT-SoVITS v2 at `/opt/gpt-sovits/repo`.

This script orchestrates a 5-step fine-tuning pipeline:

1. **Audio prep:** Copies curated isolated clips into `train_sage/wavs/`, resampling to 32 kHz mono PCM via `ffmpeg` with an 80 Hz highpass filter.
2. **Phoneme & BERT extraction:** Runs GPT-SoVITS's data preparation using `chinese-roberta-wwm-ext-large` for BERT features and `chinese-hubert-base` for HuBERT features.
3. **S2 GPT training:** Fine-tunes the semantic token (S2) GPT model starting from `s2G2333k.pth` pretrained weights.
4. **S2 Discriminator training:** Fine-tunes the discriminator from `s2D2333k.pth`.
5. **Weight export:** Copies final checkpoints to `/opt/gpt-sovits/custom_weights/`.

A hardcoded `CLIPS` list maps clip IDs (e.g., `0008`) to their expected transcription text, which feeds the training manifest (`train.list`).

### 4. Environment Inspection (`inspect-tts-env.yml`)

A lightweight diagnostic playbook that fetches `curate_refs.py` and `filter_pure_sage.py` from `orin-nano` back to the control node for review — useful for debugging without SSH-ing into the worker.

---

## Data Flow Summary

```
worker-01 (Alpine)                    orin-nano (GPU)
┌─────────────────────┐              ┌──────────────────────────────┐
│ sources.txt (URLs)  │              │ /opt/raphael-tts-dataset/    │
│        ↓            │   rsync/     │   raw/ → isolated/ → curated │
│ harvest_dataset.py  │───copy───▶  │        ↓                     │
│   raw/ + wavs/      │              │ curate_refs.py (STT :8001)   │
└─────────────────────┘              │        ↓                     │
                                     │ run_sage_finetune.py         │
                                     │   → custom_weights/          │
                                     └──────────────────────────────┘
```

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **TTS** | Text-to-Speech | The end goal — a custom voice model for Raphael |
| **STT** | Speech-to-Text | Used to transcribe isolated clips for ground-truth labels |
| **SNR** | Signal-to-Noise Ratio | Quality metric; clips below threshold are discarded |
| **RMS** | Root Mean Square | Measures audio energy; helps filter silent/quiet clips |
| **RAG** | Retrieval-Augmented Generation | The broader knowledge pipeline this dataset feeds into |
| **IaC** | Infrastructure as Code | Ansible playbooks make the entire pipeline reproducible |
| **WAV** | Waveform Audio File | Lossless audio format used throughout the pipeline |
| **PCM** | Pulse-Code Modulation | Raw digital audio encoding (s16le = 16-bit signed LE) |
| **BERT** | Bidirectional Encoder Representations from Transformers | Extracts linguistic features for GPT-SoVITS conditioning |
| **HuBERT** | Hidden-Unit BERT | Self-supervised speech representation model for phoneme features |
| **GPT** | Generative Pre-trained Transformer | The semantic

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 01:20 AM EST.*
