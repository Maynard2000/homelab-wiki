# Data Curation & Dataset Playbooks

## Overview

This page documents the automated pipeline for building and maintaining the **Raphael TTS voice dataset** — a collection of audio clips curated, cleaned, and prepared for fine-tuning a GPT-SoVITS voice model. The pipeline runs on the **orin-nano** host and is orchestrated via Ansible playbooks from the `homelab-iac` repository.

---

## 1. What Is Installed & Configured

| Component | Location | Purpose |
|-----------|----------|---------|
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
3. **Runs MDX vocal isolation** (`UVR-MDX-NET-Inst_HQ_3.onnx`) on each shortlisted clip to extract the vocal stem.
4. **Transcribes** each isolated vocal via the local STT API at `127.0.0.1:8001` using a multipart POST to `/v1/audio/transcriptions`.
5. **Outputs** cleaned, transcribed clips into `/opt/raphael-tts-dataset/curated/`.

### `filter_pure_sage.py` — Great Sage Character Filter

1. **Scans** all raw `.wav` files (2.2–12 s duration window).
2. **Transcribes** each clip locally using `faster-whisper` (`small.en` model, CPU int8) with word-level timestamps and VAD filtering.
3. **Matches** transcripts against `SAGE_START_RE` — a regex requiring the clip to begin with Great Sage catchphrases ("Notice", "Answer", "Confirmed", "Analysis complete", etc.).
4. **Rejects** any clip containing Rimuru casual-speech noise words ("gonna", "dude", "slime", etc.) via `RIMURU_NOISE_RE`.
5. **Isolates vocals** via MDX separation, then applies ffmpeg post-processing: highpass at 85 Hz, FFT denoise, loudness normalization to −16 LUFS, resampled to 32 kHz mono PCM.
6. **Writes** cleaned clips to `/opt/raphael-tts-dataset/pure_sage/` with a `pure_sage_manifest.json` index.

### `run_sage_finetune.py` — GPT-SoVITS Fine-Tuning Pipeline

1. **Copies** 8 hand-picked isolated vocal clips into `/opt/raphael-tts-dataset/train_sage/wavs/`, applying highpass at 80 Hz and resampling to 32 kHz mono.
2. **Generates** `train.list` mapping each clip to its exact transcript text.
3. **Runs** the full GPT-SoVITS v2 fine-tuning sequence:
   - Phoneme & BERT feature extraction
   - S2G (semantic-to-mel) model training
   - S2D (duration predictor) training
   - S1 (text-to-semantic) model training
4. **Exports** final checkpoints to `/opt/gpt-sovits/custom_weights/`.

### `mine_and_align_sage.py` — Autonomous Dataset Miner

Deployed and executed via the `mine-sage-dataset.yml` Ansible playbook. Mines additional Great Sage clips from source audio and performs strict transcript alignment.

---

## 3. How It's Deployed & Wired Together

### Ansible Playbooks

| Playbook | Target Host | Function |
|----------|-------------|----------|
| `mine-sage-dataset.yml` | `orin-nano` | Deploys & runs `mine_and_align_sage.py` |
| `deploy_raphael_harvester.yml` | `orin-nano` | Deploys incremental batch harvester + ffmpeg silence-slicer |

### Data Flow

```
Raw .wav files (/raw/)
    │
    ├─► curate_refs.py ──► MDX isolation ──► STT (127.0.0.1:8001) ──► /curated/
    │
    ├─► filter_pure_sage.py ──► faster-whisper ──► regex filter ──► MDX ──► ffmpeg ──► /pure_sage/
    │
    └─► mine_and_align_sage.py ──► /isolated/ (via Ansible playbook)
                                         │
                                         ▼
                              run_sage_finetune.py
                                         │
                                         ▼
                              /opt/gpt-sovits/custom_weights/
```

### Key Ports & Services

- **STT API** — `127.0.0.1:8001` on orin-nano; accepts multipart WAV uploads at `/v1/audio/transcriptions`, returns JSON with `text` field.
- **MDX Separation** — runs in-process via `audio_separator` Python library; no network port required.
- **GPT-SoVITS training** — runs locally on GPU (`_CUDA_VISIBLE_DEVICES=0`); uses pretrained models from `/opt/gpt-sovits/repo/GPT_SoVITS/pretrained_models/`.

### Harvester Playbook Details

The `deploy_raphael_harvester.yml` playbook writes a `sources.txt` file containing episode URLs with precise timestamp ranges for automated audio extraction, then deploys `harvest_dataset.py` — an incremental batch harvester with ffmpeg-based silence slicing — to `{{ raphael_dir }}/scripts/`.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 05:41 AM EST.*
