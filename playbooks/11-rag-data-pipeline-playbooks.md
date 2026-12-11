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

This playbook creates the directory tree under `/opt/raphael-tts/dataset/` with subdirectories `raw/` and `wavs/`. It then populates a `sources.txt` file containing base64-encoded YouTube URLs paired with comma-separated timestamp ranges (e.g., `00:03:25-00:04:45`). These ranges pinpoint Great Sage dialogue segments across multiple anime episodes and Season 1 full episodes.

The playbook deploys `harvest_dataset.py` inline via `ansible.builtin.copy`. This script:

- Parses `sources.txt` for URL + timestamp pairs
- Uses `yt-dlp` to download audio segments
- Runs `ffmpeg` silence-slicing to split long recordings into individual clips
- Names clips sequentially as `raphael_NNN.wav`
- Tracks progress via a `.sliced_raw.log` file to enable incremental re-runs

### 2. Curation & Scoring (`curate_refs.py`)

**Target:** `orin-nano`, dataset root at `/opt/raphael-tts-dataset/`.

This script performs a three-pass quality funnel:

1. **Pre-screening** — Analyzes all raw WAVs in `/opt/raphael-tts-dataset/raw/` for duration (4–11s window) and SNR (signal-to-noise ratio). Clips are scored using RMS energy percentiles and a duration penalty favoring ~6.5s clips. Only the top 25 shortlisted clips advance.

2. **Vocal stem isolation** — Uses the `audio-separator` library with the `UVR-MDX-NET-Inst_HQ_3.onnx` model to strip instrumental/background audio, leaving clean vocal stems in `/opt/raphael-tts-dataset/isolated/`.

3. **Transcription** — Sends isolated clips to a local STT (Speech-to-Text) service at `127.0.0.1:8001` via the `/v1/audio/transcriptions` endpoint (Whisper-compatible API). Transcribed text is paired with clip IDs for training label generation.

The `curate-raphael-refs.yml` playbook sets up a Python virtual environment (`curator_venv`) on `orin-nano`, installing `numpy<2`, `onnxruntime`, and `audio-separator[cpu]`, then copies and runs `curate_refs.py`.

### 3. Model Fine-Tuning (`run_sage_finetune.py`)

**Target:** `orin-nano`, GPT-SoVITS v2 at `/opt/gpt-sovits/repo/`.

This script orchestrates a 5-step fine-tuning pipeline:

- **Clip preparation** — Selects 8 curated clips by ID, applies `ffmpeg` highpass filtering (80 Hz), resamples to 32 kHz mono PCM, and writes a `train.list` manifest
- **Feature extraction** — Extracts phonemes and BERT features using Chinese-RoBERTa and HuBERT pretrained models
- **S2 model training** — Fine-tunes the semantic-to-mel (S2) model from pretrained weights (`s2G2333k.pth`, `s2D2333k.pth`)
- **S1 model training** — Fine-tunes the BERT-to-phoneme (S1) model from `s1bert25hz-5kh-longer` checkpoint
- **Weight export** — Copies final weights to `/opt/gpt-sovits/custom_weights/`

All steps run on CUDA device 0 with `PYTHONPATH` set to the GPT-SoVITS repo root.

### 4. Inspection Playbook (`inspect-tts-env.yml`)

A lightweight diagnostic playbook that fetches `curate_refs.py` and `filter_pure_sage.py` from `orin-nano` to the control node's `/tmp/orin-tts-inspect/` for offline review.

---

## Data Flow Summary

```
worker-01 (Alpine)          orin-nano (GPU)
──────────────────          ──────────────────
sources.txt → yt-dlp →      raw/ → curate_refs.py →
ffmpeg slicing →             isolated/ → run_sage_finetune.py →
raw/*.wav ──────────────►   custom_weights/ (deployable TTS model)
```

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| TTS | Text-to-Speech | The end goal — a custom voice model for Raphael |
| STT | Speech-to-Text | Used in curation to transcribe clips for training labels |
| SNR | Signal-to-Noise Ratio | Quality metric for pre-screening raw audio clips |
| RMS | Root Mean Square | Energy measurement used in SNR calculation |
| BERT | Bidirectional Encoder Representations from Transformers | Feature extractor in GPT-SoVITS pipeline |
| GPT-SoVITS | GPT + SoftVC VITS | The voice cloning/fine-tuning framework used |
| MDX | Music Demixing | Architecture of the vocal isolation model (UVR-MDX-NET) |
| ONNX | Open Neural Network Exchange | Portable model format for audio-separator |
| IaC | Infrastructure as Code | Ansible playbooks make the pipeline reproducible |
| PCM | Pulse Code Modulation | Raw audio format (pcm_s16le) used for training clips |
| CUDA | Compute Unified Device Architecture | NVIDIA GPU platform required for fine-tuning |
| HuBERT | Hidden-Unit BERT | Self-supervised speech representation model |
| S1 / S2 | Stage 1 / Stage 2 (GPT-SoVITS) | Two-stage model: S1 maps text→phonemes, S2 maps phonemes→mel spectrograms |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 04:23 PM EST.*
