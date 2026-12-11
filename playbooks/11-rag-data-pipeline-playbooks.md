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

This playbook creates the directory tree under `/opt/raphael-tts/dataset/` with subdirectories `raw/` and `wavs/`. It then populates a `sources.txt` file containing base64-encoded YouTube URLs paired with comma-separated timestamp ranges (e.g., `00:03:25-00:04:45`). These ranges pinpoint Great Sage dialogue segments across four source videos:

- **EP1** — five dialogue ranges
- **S2 clip** — one continuous segment
- **EP2** — one extended range
- **S1 full** — five ranges spanning the full episode

The playbook then deploys `harvest_dataset.py` inline. This script:

1. Parses `sources.txt` for URL + timestamp pairs.
2. Uses `yt-dlp` (or equivalent) to download each source.
3. Runs `ffmpeg` silence-slicing to cut clips at the specified ranges.
4. Outputs numbered WAV files (`raphael_0001.wav`, `raphael_0002.wav`, …) into `wavs/`.
5. Maintains a `.sliced_raw.log` for incremental re-runs — already-processed clips are skipped.

### 2. Curation & Scoring (`curate_refs.py`)

**Target:** `orin-nano`, deployed via `curate-raphael-refs.yml`.

This is the quality gate. The script operates on `/opt/raphael-tts-dataset/raw/` and produces two output directories:

- `isolated/` — vocal-stem-separated audio
- `curated/` — final training-ready clips

**Pipeline stages inside `curate_refs.py`:**

- **Pre-screening:** Every raw WAV is analyzed for duration (must be 4–11 s) and SNR (signal-to-noise ratio in dB). A composite score penalizes clips far from the ideal 6.5 s target. The top 25 clips are shortlisted.
- **Vocal stem isolation:** Uses `audio-separator` with the `UVR-MDX-NET-Inst_HQ_3.onnx` model to strip instrumental noise, keeping only the vocal track.
- **STT transcription:** Each isolated clip is sent to a local Whisper-compatible STT server at `127.0.0.1:8001` via the `/v1/audio/transcriptions` endpoint. The returned text is used for quality validation and later paired with audio for training.

The Ansible playbook `curate-raphael-refs.yml` sets up a Python virtual environment (`curator_venv`) with `numpy<2`, `onnxruntime`, and `audio-separator[cpu]`, then copies `curate_refs.py` into place.

### 3. Fine-Tuning (`run_sage_finetune.py`)

**Target:** `orin-nano`, GPU-accelerated.

This script fine-tunes **GPT-SoVITS v2** on curated Raphael voice clips. It:

1. Takes isolated vocal WAVs from `isolated/`, applies `ffmpeg` highpass filtering (80 Hz), resamples to 32 kHz mono PCM, and copies them into `train_sage/wavs/`.
2. Generates a `train.list` file mapping each clip to its transcript text.
3. Runs a 5-step GPT-SoVITS training pipeline:
   - **[1/5]** Extract phonemes & BERT features (using `chinese-roberta-wwm-ext-large` and `chinese-hubert-base` pretrained models)
   - **[2/5]–[5/5]** S2 model training, evaluation, and weight export

Pretrained weights are loaded from `/opt/gpt-sovits/repo/GPT_SoVITS/pretrained_models/`. Final weights are exported to `/opt/gpt-sovits/custom_weights/`.

### 4. Inspection Playbook (`inspect-tts-env.yml`)

A lightweight diagnostic playbook targeting `orin-nano`. It uses `ansible.builtin.fetch` to pull `curate_refs.py` and `filter_pure_sage.py` from `/opt/raphael-tts-dataset/` back to the control node at `/tmp/orin-tts-inspect/` for manual review.

---

## Data Flow Summary

```
worker-01                          orin-nano
─────────                          ─────────
sources.txt (URLs+timestamps)
    │
    ▼
harvest_dataset.py ──WAVs──►  /opt/raphael-tts-dataset/raw/
                                     │
                                     ▼
                               curate_refs.py
                               (pre-screen → isolate → STT)
                                     │
                                     ▼
                               /opt/raphael-tts-dataset/curated/
                                     │
                                     ▼
                               run_sage_finetune.py
                               (GPT-SoVITS v2 training)
                                     │
                                     ▼
                               /opt/gpt-sovits/custom_weights/
```

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **TTS** | Text-to-Speech | The end goal — a custom voice model that speaks like Raphael |
| **STT** | Speech-to-Text | Used during curation to transcribe clips and validate quality |
| **SNR** | Signal-to-Noise Ratio | Key metric for pre-screening raw audio; higher = cleaner clip |
| **RMS** | Root Mean Square | Measures audio amplitude; used in SNR calculation |
| **WAV** | Waveform Audio File | Uncompressed audio format used throughout the pipeline |
| **PCM** | Pulse-Code Modulation | Raw digital audio encoding; final training format is `pcm_s16le` |
| **BERT** | Bidirectional Encoder Representations from Transformers | GPT-SoVITS uses BERT for phoneme/feature extraction |
| **GPU** | Graphics Processing Unit | Required for GPT-SoVITS training on `orin-nano` |
| **IaC** | Infrastructure as Code | Ansible playbooks make the entire pipeline reproducible |
| **RAG** | Retrieval-Augmented Generation | The broader knowledge system this TTS pipeline feeds into |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 08:49 AM EST.*
