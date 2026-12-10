# Data Curation & Dataset Playbooks

## Overview

This page documents the automated pipeline for building and maintaining the **Raphael TTS voice dataset** — a collection of audio clips curated, cleaned, and prepared for fine-tuning a GPT-SoVITS voice model. The pipeline runs on the **orin-nano** host and is orchestrated via Ansible playbooks from the `homelab-iac` repository. Raw audio is streamed from **worker-01** and processed through a multi-stage pipeline: pre-screening, vocal stem isolation, denoising, transcription, and final training-set assembly.

---

## 1. What Is Installed & Configured

| Component | Path / Endpoint | Purpose |
|-----------|----------------|---------|
| Dataset root | `/opt/raphael-tts-dataset/` | Top-level directory for all artifacts |
| Python venv | `/opt/raphael-tts-dataset/venv/` | Dedicated virtualenv for curation scripts |
| Raw audio | `/opt/raphael-tts-dataset/raw/` | Source `.wav` files before processing |
| Isolated stems | `/opt/raphael-tts-dataset/isolated/` | Vocal stems from MDX separation |
| Curated output | `/opt/raphael-tts-dataset/curated/` | Final cleaned clips for training |
| Pure Sage output | `/opt/raphael-tts-dataset/pure_sage/` | Character-specific "Great Sage" clips |
| Training set | `/opt/raphael-tts-dataset/train_sage/` | Prepared clips + `train.list` |
| STT service | `127.0.0.1:8001` | Local speech-to-text API |
| GPT-SoVITS repo | `/opt/gpt-sovits/repo/` | Voice cloning / TTS framework |
| GPT-SoVITS venv | `/opt/gpt-sovits/venv/bin/python3` | Python env for training |
| Custom weights | `/opt/gpt-sovits/custom_weights/` | Exported fine-tuned checkpoints |

---

## 2. What Each Script Does (Plain English)

### `curate_refs.py` — General Reference Clip Curator

1. **Pre-screens** all raw `.wav` files by duration (4–11 s) and SNR score. Clips shorter than 3.5 s are discarded immediately. SNR is computed by comparing the 85th-percentile frame RMS against the 15th-percentile noise floor.
2. **Shortlists** the top 25 scoring clips for further processing.
3. **Vocal stem isolation** via `audio-separator` using the `UVR-MDX-NET-Inst_HQ_3.onnx` model — strips instrumental/background audio, keeping only the voice.
4. **Denoising & normalization** — applies `ffmpeg` highpass, FFT denoise, and loudness normalization to 32 kHz mono PCM.
5. **Transcription** — sends each cleaned clip to the local STT service at `127.0.0.1:8001` via a multipart POST to `/v1/audio/transcriptions`.
6. **Outputs** final candidates to `/opt/raphael-tts-dataset/curated/`.

### `filter_pure_sage.py` — Great Sage Character Filter

1. **Transcribes** every raw clip using a local `faster-whisper` model (`small.en`, CPU int8) with word-level timestamps.
2. **Regex matching** — keeps clips whose transcript starts with Great Sage phrasing (e.g., "Notice", "Confirmed", "Answer", "Analysis complete") and **rejects** clips containing Rimuru casual speech patterns ("gonna", "dude", "awesome", "slime").
3. **Vocal isolation** — same MDX model as above, applied to matched clips.
4. **Cleans** via `ffmpeg` (highpass 85 Hz, FFT denoise, loudnorm to −16 LUFS, 32 kHz mono).
5. **Outputs** to `/opt/raphael-tts-dataset/pure_sage/` with a `pure_sage_manifest.json` index.

### `run_sage_finetune.py` — GPT-SoVITS Fine-Tuning Driver

1. **Assembles training set** — copies 8 hand-picked isolated clips into `train_sage/wavs/`, applies highpass + 32 kHz normalization, and writes a `train.list` manifest mapping each file to its transcript.
2. **Runs 5-stage pipeline** inside the GPT-SoVITS repo:
   - Extract phonemes & BERT features
   - Prepare HuBERT content features
   - Train S2 (semantic-to-mel) model
   - Train S1 (text-to-semantic) model
   - Export final weights to `/opt/gpt-sovits/custom_weights/`

### `mine_and_align_sage.py` — Autonomous Dataset Miner

Deployed by `mine-sage-dataset.yml`. Scans source media for additional Great Sage dialogue, aligns transcripts to audio segments, and appends new clips to the dataset automatically.

### `harvest_dataset.py` — Incremental Batch Harvester

Deployed by `deploy_raphael_harvester.yml`. Uses a `sources.txt` manifest of URLs and timestamp ranges to slice specific segments from source video/audio via `ffmpeg`, feeding new raw clips into the pipeline.

---

## 3. How It Is Deployed & Wired Together

### Ansible Playbooks

| Playbook | Target Host | What It Does |
|----------|-------------|--------------|
| `curate-raphael-refs.yml` | `orin-nano` | Streams WAVs from worker-01, deploys & runs `curate_refs.py` |
| `mine-sage-dataset.yml` | `orin-nano` | Deploys & runs `mine_and_align_sage.py` |
| `deploy_raphael_harvester.yml` | `orin-nano` | Deploys `harvest_dataset.py` + `sources.txt` manifest |

### Data Flow

1. **Ingestion** — `worker-01` stores raw `.wav` files at `/opt/raphael-tts/dataset/wavs/`. The `curate-raphael-refs.yml` playbook uses `scp -3` (direct host-to-host transfer via the control node) to stream them to `orin-nano`.
2. **Processing** — All curation scripts run on `orin-nano` under the `maynard` user, using the dedicated venv at `/opt/raphael-tts-dataset/venv/`.
3. **STT** — The local speech-to-text service listens on `127.0.0.1:8001` and exposes a Whisper-compatible `/v1/audio/transcriptions` endpoint.
4. **Training** — `run_sage_finetune.py` invokes GPT-SoVITS training steps using pretrained models from `/opt/gpt-sovits/repo/GPT_SoVITS/pretrained_models/` (v2 final pretrained checkpoints, Chinese RoBERTa BERT, HuBERT base).
5. **Output** — Fine-tuned weights land in `/opt/gpt-sovits/custom_weights/`, ready for inference deployment.

### Key Dependencies

- **`audio-separator`** with `UVR-MDX-NET-Inst_HQ_3.onnx` — vocal/instrumental separation
- **`faster-whisper`** (`small.en`) — local transcription with word timestamps
- **`ffmpeg`** — denoising, resampling, loudness normalization, audio slicing
- **GPT-SoVITS v2** — full pretrained stack for voice cloning fine-tuning

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 02:22 PM EST.*
