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

1. **Pre-screens** all raw `.wav` files by duration (4–11 s) and signal-to-noise ratio (SNR), scoring each clip with a formula that penalizes durations far from 6.5 s.
2. **Shortlists** the top 25 highest-scoring clips.
3. **Runs MDX vocal stem isolation** using the `UVR-MDX-NET-Inst_HQ_3.onnx` model via `audio-separator`, extracting clean vocals from each shortlisted clip.
4. **Transcribes** each isolated vocal stem by POSTing it to the local STT service at `127.0.0.1:8001/v1/audio/transcriptions`.
5. Outputs curated clips to `/opt/raphael-tts-dataset/curated/`.

### `filter_pure_sage.py` — Great Sage Character Filter

1. Scans all raw `.wav` files (2.2–12 s duration window).
2. Transcribes each clip using a **local Faster-Whisper** model (`small.en`, CPU int8) with word-level timestamps.
3. Applies two regex gates:
   - **SAGE_START_RE** — clip must begin with a Great Sage phrase (e.g., "notice", "confirmed", "analysis", "unique skill").
   - **RIMURU_NOISE_RE** — clip must NOT contain Rimuru-era casual language ("gonna", "dude", "slime", etc.).
4. Matching clips undergo MDX vocal isolation, then are cleaned with `ffmpeg` (highpass 85 Hz, FFT denoise, loudness normalization to −16 LUFS, 32 kHz mono).
5. Writes results + `pure_sage_manifest.json` to `/opt/raphael-tts-dataset/pure_sage/`.

### `run_sage_finetune.py` — GPT-SoVITS Fine-Tuning Driver

1. Assembles a hard-coded set of 8 Great Sage clips into `train.list` with transcript text.
2. Runs a **5-stage GPT-SoVITS v2 pipeline**: phoneme/BERT extraction → S2 fine-tune → S1 fine-tune → GPT training → export.
3. Outputs checkpoints to `/opt/gpt-sovits/custom_weights/`.

### `mine_and_align_sage.py` — Autonomous Dataset Miner

Deployed via the `mine-sage-dataset.yml` playbook. Runs on orin-nano to autonomously mine additional Great Sage clips and align transcripts for training readiness.

---

## 3. How It's Deployed & Wired Together

### Ansible Playbooks

| Playbook | Target Host | Role |
|----------|-------------|------|
| `curate-raphael-refs.yml` | `orin-nano` | Stream wavs from worker-01, run curation |
| `deploy_raphael_harvester.yml` | orin-nano | Deploy harvester + silence-slicer |
| `mine-sage-dataset.yml` | `orin-nano` | Deploy & run autonomous miner |

### Data Flow

1. **Harvesting**: `deploy_raphael_harvester.yml` deploys `harvest_dataset.py` which pulls audio from source URLs using time-range definitions in `sources.txt`, slicing with ffmpeg.
2. **Transfer**: `curate-raphael-refs.yml` uses `scp -3` to stream `.wav` files from **worker-01** (`/opt/raphael-tts/dataset/wavs/`) to **orin-nano** (`/opt/raphael-tts-dataset/raw/`).
3. **Curation**: Scripts run under the dedicated venv (`/opt/raphael-tts-dataset/venv/bin/python3`) as user `maynard`.
4. **Training**: `run_sage_finetune.py` uses `/opt/gpt-sovits/venv/bin/python3` with `PYTHONPATH` set to the GPT-SoVITS repo root.

### Key Ports & Services

- **STT API** on `127.0.0.1:8001` — Whisper-compatible transcription endpoint used by `curate_refs.py`.
- **Faster-Whisper** (local, in-process) — used by `filter_pure_sage.py` for word-level timestamped transcription without network dependency.

### Recent Changes (from commits)

- `worker-01` renamed from `pi4-worker-01` in telemetry and inventory references.
- `reset_sandbox` tool added to mutating_tools confirmation gate for safe sandbox resets via `homelab-iac` inventory.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 03:08 AM EST.*
