# Data Curation & Dataset Playbooks

## Overview

This page documents the automated pipeline for building and maintaining the **Raphael TTS voice dataset** — a collection of audio clips curated, cleaned, and prepared for fine-tuning a GPT-SoVITS voice model. The pipeline runs on the **orin-nano** host and is orchestrated via Ansible playbooks from the `homelab-iac` repository.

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

1. **Pre-screens** all raw `.wav` files by duration (4–11 s) and signal-to-noise ratio (SNR), scoring each clip with a formula that penalizes durations far from 6.5 s.
2. **Shortlists** the top 25 highest-scoring clips.
3. **Runs MDX vocal isolation** (`UVR-MDX-NET-Inst_HQ_3.onnx` via `audio_separator`) on each shortlisted clip to extract the vocal stem.
4. **Transcribes** each isolated vocal via the local STT service at `127.0.0.1:8001` using a multipart POST to `/v1/audio/transcriptions`.
5. **Outputs** cleaned, transcribed clips into `/opt/raphael-tts-dataset/curated/` with a manifest.

### `filter_pure_sage.py` — Great Sage Character Filter

1. **Scans** all raw `.wav` files (2.2–12 s duration window).
2. **Transcribes** each clip locally using `faster_whisper` (`small.en` model, CPU int8) with word-level timestamps.
3. **Matches** transcripts against a regex of Great Sage catchphrases (e.g., "Confirmed," "Answer," "Analysis complete") while **rejecting** clips containing Rimuru casual speech patterns ("gonna," "dude," "awesome").
4. **Isolates vocals** via MDX separation, then applies ffmpeg audio cleanup: highpass at 85 Hz, FFT denoise, loudness normalization to −16 LUFS, resampled to 32 kHz mono.
5. **Writes** cleaned clips to `/opt/raphael-tts-dataset/pure_sage/` with a `pure_sage_manifest.json`.

### `run_sage_finetune.py` — GPT-SoVITS Fine-Tuning Pipeline

1. **Prepares** a `train.list` file mapping clip IDs to exact Great Sage transcript lines.
2. **Copies** isolated vocal stems into the training wav directory with highpass filtering at 80 Hz, 32 kHz mono output.
3. **Runs a 5-step GPT-SoVITS v2 training sequence**:
   - Extract phonemes & BERT features
   - Fine-tune S2 (semantic-to-mel) model
   - Fine-tune S2D (duration predictor)
   - Fine-tune S1 (text-to-semantic) model
   - Export final weights
4. **Exports** checkpoints to `/opt/gpt-sovits/custom_weights/`.

### `mine_and_align_sage.py` — Autonomous Dataset Miner

Deployed and executed via the `mine-sage-dataset.yml` Ansible playbook. Mines additional source material and performs strict transcript alignment against the training set.

---

## 3. How It Is Deployed & Wired Together

### Ansible Playbooks

| Playbook | Target Host | Function |
|----------|-------------|----------|
| `mine-sage-dataset.yml` | `orin-nano` | Deploys & runs the miner script |
| `deploy_raphael_harvester.yml` | `orin-nano` | Deploys incremental batch harvester |

### Data Flow

1. **Source ingestion** — `deploy_raphael_harvester.yml` writes a `sources.txt` file with episode URLs and timestamp ranges, then deploys `harvest_dataset.py` (an ffmpeg silence-slicer) to `/opt/raphael-tts-dataset/scripts/`.
2. **Raw clips** land in `/opt/raphael-tts-dataset/raw/`.
3. **Curation scripts** (`curate_refs.py`, `filter_pure_sage.py`) process raw audio → isolated stems → cleaned output.
4. **Fine-tuning** (`run_sage_finetune.py`) consumes isolated stems, produces `train.list`, and drives GPT-SoVITS training end-to-end.
5. **Exported weights** in `/opt/gpt-sovits/custom_weights/` are ready for inference deployment.

### Key Dependencies

- **MDX model:** `UVR-MDX-NET-Inst_HQ_3.onnx` (vocal separation)
- **STT:** Local Whisper-compatible API on port `8001`
- **GPT-SoVITS pretrained models:** v2final-pretrained S1/S2 checkpoints, Chinese RoBERTa BERT, and HuBERT base
- **ffmpeg:** Audio slicing, filtering, resampling throughout the pipeline

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 09:53 PM EST.*
