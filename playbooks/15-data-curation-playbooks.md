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
3. **Runs MDX vocal isolation** using the `UVR-MDX-NET-Inst_HQ_3.onnx` model via `audio_separator` to extract clean vocal stems.
4. **Transcribes** each isolated stem by POSTing to the local STT service at `127.0.0.1:8001/v1/audio/transcriptions` (OpenAI-compatible multipart form upload).
5. Outputs curated clips and a manifest to `/opt/raphael-tts-dataset/curated/`.

### `filter_pure_sage.py` — Great Sage Character Filter

1. **Scans** all raw `.wav` files (2.2–12 s duration window).
2. **Transcribes locally** using `faster_whisper` (`small.en` model, CPU int8) with word-level timestamps and VAD filtering.
3. **Matches** transcripts against a regex of Great Sage catchphrases (e.g., "Confirmed," "Analysis complete," "Notice") while **rejecting** clips containing Rimuru-era casual language ("gonna," "dude," "slime").
4. **Isolates vocals** via MDX separation, then **normalizes** with ffmpeg: highpass at 85 Hz, FFT denoise, loudness normalization to −16 LUFS, resampled to 32 kHz mono PCM.
5. Writes `pure_sage_manifest.json` with transcripts and file paths.

### `run_sage_finetune.py` — GPT-SoVITS Fine-Tuning Pipeline

1. **Copies** 8 hand-picked isolated vocal clips into `train_sage/wavs/`, applying highpass at 80 Hz and resampling to 32 kHz mono.
2. **Generates** `train.list` mapping each clip to its ground-truth transcript in GPT-SoVITS format (`path|exp_name|lang|text`).
3. **Runs a 5-step training pipeline** using GPT-SoVITS v2 pretrained models:
   - Phoneme & BERT feature extraction
   - Semantic token prediction (S2) training
   - VITS acoustic model training
   - Export of final weights to `/opt/gpt-sovits/custom_weights/`
4. All steps execute from `/opt/gpt-sovits/repo/GPT_SoVITS/` with `PYTHONPATH` set to include both the repo root and the GPT_SoVITS subdirectory.

### `mine_and_align_sage.py` — Autonomous Dataset Miner

Deployed and executed via the `mine-sage-dataset.yml` Ansible playbook. This script handles end-to-end mining and strict transcript alignment on orin-nano, producing aligned training pairs automatically.

---

## 3. How It Is Deployed & Wired Together

### Ansible Playbooks

| Playbook | Target Host | Role |
|----------|-------------|------|
| `mine-sage-dataset.yml` | `orin-nano` | Copies & runs `mine_and_align_sage.py` |
| `deploy_raphael_harvester.yml` | `orin-nano` | Deploys `harvest_dataset.py` + `sources.txt` |

### Data Flow

```
raw/*.wav
  │
  ├─► curate_refs.py ──► isolated/ ──► curated/
  │         │
  │         └─► STT API (127.0.0.1:8001)
  │
  ├─► filter_pure_sage.py ──► pure_sage/
  │         │
  │         └─► faster_whisper (local, CPU)
  │
  └─► run_sage_finetune.py
            │
            ├─► reads from isolated/
            ├─► writes train_sage/train.list
            └─► exports to custom_weights/
```

### Key Ports & Services

- **STT API** — `127.0.0.1:8001` on orin-nano. OpenAI-compatible `/v1/audio/transcriptions` endpoint. Used by `curate_refs.py` for remote transcription.
- **faster_whisper** — Runs in-process (no network port). Used by `filter_pure_sage.py` for local word-level transcription with VAD.

### Audio Processing Chain

All scripts share a common ffmpeg normalization pattern:

- **Highpass filter** (80–85 Hz) to remove rumble
- **FFT denoise** (`afftdn=nf=-25`) for spectral cleanup
- **Loudness normalization** (`loudnorm=I=-16:TP=-1.5:LRA=7`)
- **Output format**: 32 kHz, mono, 16-bit PCM WAV

### Vocal Separation Model

All scripts use the same MDX model: `UVR-MDX-NET-Inst_HQ_3.onnx` loaded via the `audio_separator` Python package. Isolated stems land in `/opt/raphael-tts-dataset/isolated/` with filenames like `raphael_0008_(Vocals)_UVR-MDX-NET-Inst_HQ_3.wav`.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 02:35 AM EST.*
