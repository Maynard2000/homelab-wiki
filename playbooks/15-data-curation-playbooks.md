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

1. **Pre-screens** all raw `.wav` files by duration (4–11 s) and SNR score, ranking them against an ideal ~6.5 s target.
2. **Shortlists** the top 25 clips by combined SNR-minus-duration-penalty score.
3. **Isolates vocals** using the `UVR-MDX-NET-Inst_HQ_3` model via `audio-separator`, writing stems to `/isolated/`.
4. **Transcribes** each isolated vocal stem by POSTing it to the local STT service at `127.0.0.1:8001/v1/audio/transcriptions`.
5. Outputs a ranked manifest of the best reference clips.

### `filter_pure_sage.py` — Great Sage Character Filter

1. Scans all raw `.wav` files (2.2–12 s duration window).
2. Transcribes each clip using a **local `faster-whisper` model** (`small.en`, CPU int8) with word-level timestamps.
3. Applies two regex gates:
   - **SAGE_START_RE** — clip must begin with Great Sage phrasing ("Notice", "Answer", "Confirmed", "Analysis complete", etc.).
   - **RIMURU_NOISE_RE** — clip must *not* contain Rimuru casual speech ("gonna", "dude", "slime", "heck", etc.).
4. Runs MDX vocal isolation on matched clips, then applies **ffmpeg cleanup**: highpass at 85 Hz, FFT denoise, loudness normalization to −16 LUFS, resample to 32 kHz mono PCM.
5. Writes cleaned clips to `/pure_sage/` with a `pure_sage_manifest.json`.

### `mine_and_align_sage.py` — Autonomous Dataset Miner

Deployed and executed via the `mine-sage-dataset.yml` playbook. Mines additional Great Sage clips from source material and performs strict transcript alignment against the curated set.

### `run_sage_finetune.py` — GPT-SoVITS Fine-Tuning Driver

1. Assembles a `train.list` from 8 hardcoded Great Sage clips (IDs 0008–0161), each with its ground-truth transcript.
2. Runs ffmpeg on each isolated stem: highpass 80 Hz → 32 kHz mono PCM → `/train_sage/wavs/`.
3. Executes the full GPT-SoVITS v2 training pipeline in 5 stages:
   - **[1/5]** Extract phonemes & BERT features (Chinese-RoBERTa-wwm-ext-large + HuBERT)
   - **[2/5]** Prepare semantic token features
   - **[3/5]** Train S2 semantic model (from `s2G2333k.pth` pretrained)
   - **[4/5]** Train S2 acoustic model (from `s2D2333k.pth` pretrained)
   - **[5/5]** Export final weights to `/opt/gpt-sovits/custom_weights/`

---

## 3. How It Is Deployed & Wired Together

### Ansible Playbooks

| Playbook | Target Host | Role |
|----------|-------------|------|
| `curate-raphael-refs.yml` | `orin-nano` | Stream wavs, deploy & run `curate_refs.py` |
| `deploy_raphael_harvester.yml` | `orin-nano` | Deploy `harvest_dataset.py` + `sources.txt` |
| `mine-sage-dataset.yml` | `orin-nano` | Deploy & run `mine_and_align_sage.py` |

### Data Flow

1. **Ingest** — Raw `.wav` files live on `worker-01` at `/opt/raphael-tts/dataset/wavs/`. The `curate-raphael-refs.yml` playbook streams them to `orin-nano` via `scp -3` (direct worker→orin transfer through the control node).
2. **Curate** — `curate_refs.py` runs inside the dataset venv on `orin-nano`, producing isolated stems and transcriptions.
3. **Filter** — `filter_pure_sage.py` applies character-specific regex + local Whisper to extract Great Sage-only clips.
4. **Mine** — `mine-sage-dataset.yml` deploys and runs the autonomous miner for additional source material.
5. **Fine-tune** — `run_sage_finetune.py` assembles the final training set and drives GPT-SoVITS training, exporting weights to `/opt/gpt-sovits/custom_weights/`.

### Key Ports & Services

- **STT API** — `127.0.0.1:8001` on `orin-nano` (local speech-to-text, used by `curate_refs.py` via multipart HTTP POST).
- **GPT-SoVITS** — Training runs locally on `orin-nano` GPU (`_CUDA_VISIBLE_DEVICES=0`), no network exposure.
- **SCP transfer** — Uses `BatchMode=yes` and `StrictHostKeyChecking=no` for unattended automation between `worker-01` and `orin-nano`.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 08:34 PM EST.*
