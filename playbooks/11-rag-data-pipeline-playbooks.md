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

This playbook creates the directory tree under `/opt/raphael-tts/dataset/` with subdirectories `raw/` and `wavs/`. It then populates a `sources.txt` file containing base64-encoded YouTube URLs paired with comma-separated timestamp ranges (e.g., `00:03:25-00:04:45`). These ranges pinpoint Great Sage dialogue clips across multiple anime episodes and Season 1/2 specials.

The playbook also deploys `harvest_dataset.py` — an incremental batch harvester that:

- Reads `sources.txt` and downloads each YouTube segment via `yt-dlp`
- Slices audio at silence boundaries using `ffmpeg`
- Writes numbered clips (`raphael_0001.wav`, `raphael_0002.wav`, …) into `wavs/`
- Tracks progress in `.sliced_raw.log` to avoid re-downloading

### 2. Curation & Vocal Isolation (`curate_refs.py`)

**Target:** `orin-nano`, dataset root `/opt/raphael-tts-dataset/`.

This script runs a multi-pass quality funnel:

1. **Pre-screening** — Analyzes every raw WAV in `/opt/raphael-tts-dataset/raw/` for duration (4–11 s) and SNR (signal-to-noise ratio computed from frame-level RMS percentiles). Clips are scored and the top 25 are shortlisted.
2. **Vocal stem isolation** — Uses `audio-separator` with the `UVR-MDX-NET-Inst_HQ_3.onnx` model to strip background music/ambient noise, outputting vocal-only WAVs to `/opt/raphael-tts-dataset/isolated/`.
3. **STT transcription** — Sends each isolated clip to a local Whisper-compatible STT endpoint at `127.0.0.1:8001` (`/v1/audio/transcriptions`) to obtain ground-truth text.
4. **Final curation** — Writes passing clips and their transcripts into `/opt/raphael-tts-dataset/curated/`.

The companion playbook `curate-raphael-refs.yml` sets up a Python virtualenv on `orin-nano`, installs `numpy<2`, `onnxruntime`, and `audio-separator[cpu]`, then copies and executes `curate_refs.py`.

### 3. Fine-Tuning (`run_sage_finetune.py`)

**Target:** `orin-nano`, GPT-SoVITS v2 repo at `/opt/gpt-sovits/repo`.

This script drives a 5-step training pipeline:

1. **Audio preparation** — Takes curated isolated clips, applies an 80 Hz highpass filter, resamples to 32 kHz mono PCM, and writes a `train.list` manifest.
2. **Phoneme & BERT feature extraction** — Runs GPT-SoVITS's data preparation stage using Chinese-RoBERTa-wwm-ext-large and Chinese-HuBERT-base pretrained models.
3. **S2 model training** — Fine-tunes the semantic-to-mel decoder (`s2G2333k.pth` / `s2D2333k.pth` pretrained weights).
4. **S1 model training** — Fine-tunes the duration predictor (`s1bert25hz` checkpoint).
5. **Weight export** — Copies final checkpoints to `/opt/gpt-sovits/custom_weights/`.

A hardcoded `CLIPS` list maps clip IDs to expected dialogue text (e.g., `"0008"` → *"Attainment of both heat resistance and cold resistance…"*), ensuring alignment between audio and transcript during training.

### 4. Inspection Playbook (`inspect-tts-env.yml`)

A lightweight diagnostic playbook that uses `ansible.builtin.fetch` to pull `curate_refs.py` and `filter_pure_sage.py` from `orin-nano`'s `/opt/raphael-tts-dataset/` to the control node's `/tmp/orin-tts-inspect/` for offline review.

---

## Data Flow Summary

```
worker-01                          orin-nano
─────────                          ─────────
sources.txt (YouTube URLs)
    │
    ▼
harvest_dataset.py ──raw WAVs──►  /opt/raphael-tts-dataset/raw/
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
| **STT** | Speech-to-Text | Used to transcribe isolated clips for training alignment |
| **SNR** | Signal-to-Noise Ratio | Quality metric; clips below threshold are rejected |
| **RMS** | Root Mean Square | Audio loudness measure used in SNR calculation |
| **WAV** | Waveform Audio File | Uncompressed audio format used throughout the pipeline |
| **PCM** | Pulse-Code Modulation | Raw digital audio encoding (s16le = 16-bit signed LE) |
| **BERT** | Bidirectional Encoder Representations from Transformers | Feature extractor feeding phoneme context to GPT-SoVITS |
| **IaC** | Infrastructure as Code | Ansible playbooks make the entire pipeline reproducible |
| **ONNX** | Open Neural Network Exchange | Portable model format for the UVR isolation model |
| **UVR** | Universal Voice Remover | MDX-NET model family for vocal/instrument separation |
| **GPU** | Graphics Processing Unit | Accelerates neural inference and model training on `orin-nano` |
| **MoE** | Mixture of Experts | Not directly used here, but relevant to GPT-SoVITS architecture variants |
| **

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 07:37 AM EST.*
