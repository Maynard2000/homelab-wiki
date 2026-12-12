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

This playbook creates the directory tree under `/opt/raphael-tts/dataset/` with subdirectories `raw/` and `wavs/`. It then populates a `sources.txt` file containing base64-encoded YouTube URLs paired with comma-separated timestamp ranges (e.g., `00:03:25-00:04:45`). These ranges pinpoint Great Sage dialogue clips across multiple anime episodes and Season 1/2 specials. The base64 encoding keeps raw URLs out of plaintext in version control.

The playbook also deploys `harvest_dataset.py` inline — a Python script that:

- Parses `sources.txt` for URL + timestamp pairs
- Uses `yt-dlp` (or equivalent) to download each source
- Runs `ffmpeg` silence-detection to slice audio into individual clips
- Names clips sequentially as `raphael_0001.wav`, `raphael_0002.wav`, etc.
- Maintains a `.sliced_raw.log` for incremental runs (skips already-processed sources)

### 2. Curation & Scoring (`curate_refs.py`)

**Target:** `orin-nano`, dataset root at `/opt/raphael-tts-dataset/`.

This script performs a three-pass quality funnel:

1. **Pre-screening** — Reads all `.wav` files from `raw/`, computes duration, RMS energy, and SNR (signal-to-noise ratio) using numpy frame analysis. Clips must be 4–11 seconds long. A composite score (`SNR − duration_penalty`) ranks them; the top 25 are shortlisted.

2. **Vocal stem isolation** — Uses the `audio-separator` library with the `UVR-MDX-NET-Inst_HQ_3` ONNX model to strip instrumental background from each shortlisted clip. Output goes to `isolated/`.

3. **Transcription** — Sends each isolated vocal WAV to a local STT (speech-to-text) service at `127.0.0.1:8001` via the `/v1/audio/transcriptions` endpoint (Whisper-compatible API). Transcribed text is stored alongside the clip for downstream alignment.

Final curated clips land in `curated/` with associated metadata.

### 3. Model Fine-Tuning (`run_sage_finetune.py`)

**Target:** `orin-nano`, using GPT-SoVITS v2 at `/opt/gpt-sovits/repo`.

This script orchestrates a 5-step fine-tuning pipeline:

- **Preparation** — Copies curated vocal WAVs into `train_sage/wavs/`, applies `ffmpeg` highpass filtering (80 Hz) and resamples to 32 kHz mono PCM. Builds a `train.list` manifest with clip paths, speaker name, language, and reference text.
- **Feature extraction** — Runs BERT phoneme extraction and HuBERT feature computation using pretrained models (`chinese-roberta-wwm-ext-large`, `chinese-hubert-base`).
- **S2 training** — Fine-tunes the semantic-to-mel decoder using pretrained weights `s2G2333k.pth` and `s2D2333k.pth`.
- **S1 training** — Fine-tunes the BERT-based duration predictor using `s1bert25hz-5kh-longer-epoch=12-step=369668.ckpt`.
- **Weight export** — Copies final checkpoints to `/opt/gpt-sovits/custom_weights/` for inference deployment.

The script hardcodes 8 reference clips with their exact dialogue text, ensuring precise phoneme alignment for the target voice.

### 4. Environment Inspection (`inspect-tts-env.yml`)

A lightweight playbook targeting `orin-nano` that fetches `curate_refs.py` and `filter_pure_sage.py` from `/opt/raphael-tts-dataset/` to `/tmp/orin-tts-inspect/` on the control node. Useful for debugging curation logic without SSH-ing into the worker.

---

## Data Flow Summary

```
worker-01                          orin-nano
─────────                          ─────────
sources.txt → harvest_dataset.py  →  raw/*.wav
                                         ↓
                                    curate_refs.py
                                    (pre-screen → isolate → transcribe)
                                         ↓
                                    isolated/*.wav → curated/
                                         ↓
                                    run_sage_finetune.py
                                         ↓
                                    custom_weights/raphael_sage/
```

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **TTS** | Text-to-Speech | The end goal — training a custom voice model that speaks like Raphael |
| **STT** | Speech-to-Text | Used in curation to transcribe isolated vocals and verify clip content |
| **SNR** | Signal-to-Noise Ratio | Quality metric; higher SNR = cleaner audio for training |
| **RMS** | Root Mean Square | Measures audio energy; helps filter silent/low-quality clips |
| **ONNX** | Open Neural Network Exchange | Portable model format used by `audio-separator` for vocal isolation |
| **BERT** | Bidirectional Encoder Representations from Transformers | Extracts phoneme/linguistic features for GPT-SoVITS training |
| **HuBERT** | Hidden-Unit BERT | Self-supervised speech representation model used for mel-spectrogram features |
| **PCM** | Pulse-Code Modulation | Raw digital audio format; clips are converted to `pcm_s16le` for training |
| **IaC** | Infrastructure as Code | The entire pipeline is declarative Ansible — reproducible, version-controlled |
| **RAG** | Retrieval-Augmented Generation | This page lives in the homelab's RAG knowledge base for contextual retrieval |
| **MDX** | Music Demixing (UVR) | The specific model family (`UVR-MDX-NET`) used to separate vocals from instruments |
| **GPT-SoVITS** | GPT + SoftVC VITS | The voice cloning/fine-tuning framework used to train the Raphael TTS model |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 03:08 PM EST.*
