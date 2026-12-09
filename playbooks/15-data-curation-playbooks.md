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
3. **Runs MDX vocal isolation** (`UVR-MDX-NET-Inst_HQ_3.onnx`) on each shortlisted clip to extract the clean vocal stem.
4. **Transcribes** each isolated clip via the local STT service at `127.0.0.1:8001` using a multipart POST to `/v1/audio/transcriptions`.
5. **Copies** the best vocal stems into `/opt/raphael-tts-dataset/curated/` for downstream use.

### `filter_pure_sage.py` — Great Sage Character Filter

1. **Scans** all raw `.wav` files (2.2–12 s duration window).
2. **Transcribes locally** using `faster-whisper` (`small.en` model, CPU int8) with word-level timestamps and VAD filtering.
3. **Matches** transcripts against `SAGE_START_RE` — a regex requiring clips to begin with Great Sage catchphrases (e.g., *"Notice"*, *"Answer"*, *"Confirmed"*, *"Analysis"*).
4. **Excludes** clips containing Rimuru casual-speech noise words (*"gonna"*, *"dude"*, *"slime"*, etc.) via `RIMURU_NOISE_RE`.
5. **Isolates vocals** via MDX separation, then applies ffmpeg cleanup: highpass at 85 Hz, FFT denoise, loudness normalization to −16 LUFS, resampled to 32 kHz mono PCM.
6. **Writes** a `pure_sage_manifest.json` with clip metadata and transcripts.

### `run_sage_finetune.py` — GPT-SoVITS Fine-Tuning Driver

1. **Copies** 8 hand-picked isolated vocal stems into `train_sage/wavs/`, applying highpass at 80 Hz and resampling to 32 kHz mono.
2. **Generates** `train.list` mapping each clip to its ground-truth transcript text.
3. **Runs a 5-step GPT-SoVITS v2 pipeline** using pretrained models (`s2G2333k.pth`, `s2D2333k.pth`, `s1bert25hz` checkpoint, Chinese RoBERTa BERT, HuBERT):
   - Phoneme & BERT feature extraction
   - S2 acoustic model training
   - S2D duration predictor training
   - S1 text-to-semantic model training
   - Weight export to `/opt/gpt-sovits/custom_weights/`

### `mine_and_align_sage.py` — Autonomous Dataset Miner

Deployed and executed via the `mine-sage-dataset.yml` Ansible playbook. Mines additional Great Sage clips from source audio and performs strict transcript alignment.

---

## 3. How It Is Deployed & Wired Together

### Ansible Playbooks

| Playbook | Target Host | Function |
|----------|-------------|----------|
| `mine-sage-dataset.yml` | `orin-nano` | Copies & runs `mine_and_align_sage.py` |
| `deploy_raphael_harvester.yml` | `orin-nano` | Deploys `harvest_dataset.py` + `sources.txt` |

### Data Flow

```
Raw .wav files (/raw/)
        │
        ▼
  Pre-screen (duration + SNR)
        │
        ▼
  MDX Vocal Isolation (/isolated/)
        │
        ▼
  STT Transcription (127.0.0.1:8001)
        │
        ▼
  Curated Output (/curated/)
        │
        ▼
  train_sage/ (train.list + wavs/)
        │
        ▼
  GPT-SoVITS Fine-Tune
        │
        ▼
  Custom Weights (/opt/gpt-sovits/custom_weights/)
```

### Key Ports & Services

- **STT API** listens on `127.0.0.1:8001` — scripts POST multipart audio to `/v1/audio/transcriptions` with a 30-second timeout.
- **GPT-SoVITS training** runs on GPU 0 (`_CUDA_VISIBLE_DEVICES=0`) using the dedicated venv at `/opt/gpt-sovits/venv/bin/python3`.
- **`sources.txt`** in the dataset directory maps source URLs/IDs to timestamp ranges for the incremental batch harvester (`harvest_dataset.py`), which uses ffmpeg silence-slicing to extract candidate clips automatically.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 02:59 PM EST.*
