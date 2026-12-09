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
3. **Runs MDX vocal isolation** (`UVR-MDX-NET-Inst_HQ_3.onnx`) on each shortlisted clip to extract the vocal stem.
4. **Transcribes** each isolated vocal via the local STT API at `127.0.0.1:8001/v1/audio/transcriptions`.
5. **Outputs** cleaned clips to `/opt/raphael-tts-dataset/curated/`.

### `filter_pure_sage.py` — Great Sage Character Filter

1. **Scans** all raw `.wav` files (2.2–12 s duration window).
2. **Transcribes** each clip locally using `faster-whisper` (`small.en`, CPU int8) with word-level timestamps.
3. **Matches** transcripts against a regex of Great Sage catchphrases (e.g., *"Confirmed"*, *"Analysis complete"*, *"Answer."*) while **rejecting** clips containing Rimuru casual speech (*"gonna"*, *"dude"*, *"slime"*).
4. **Isolates vocals** via the same MDX model, then applies ffmpeg cleanup: highpass at 85 Hz, FFT denoise, loudness normalization to −16 LUFS, resampled to 32 kHz mono PCM.
5. **Writes** cleaned clips to `/opt/raphael-tts-dataset/pure_sage/` with a `pure_sage_manifest.json` index.

### `run_sage_finetune.py` — GPT-SoVITS Fine-Tuning Orchestrator

1. **Copies** 8 hand-picked isolated vocal clips into `train_sage/wavs/`, applying highpass + 32 kHz resample.
2. **Builds** `train.list` mapping each clip to its ground-truth transcript.
3. **Runs** the full GPT-SoVITS v2 pipeline in 5 stages:
   - Phoneme & BERT feature extraction
   - S2G (semantic-to-mel) pre-training
   - S2D (mel-to-waveform) training
   - S1 (text-to-semantic) training
   - Weight export to `/opt/gpt-sovits/custom_weights/`

### `mine_and_align_sage.py` — Autonomous Dataset Miner

Deployed and executed via the `mine-sage-dataset.yml` Ansible playbook. Mines additional Great Sage clips from source material and performs strict transcript alignment.

---

## 3. How It Is Deployed & Wired Together

### Ansible Playbooks

| Playbook | Target Host | Role |
|----------|-------------|------|
| `mine-sage-dataset.yml` | `orin-nano` | Deploys & runs the Sage miner |
| `deploy_raphael_harvester.yml` | `orin-nano` | Deploys incremental batch harvester |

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
  │         └─► faster-whisper (local, CPU)
  │
  └─► run_sage_finetune.py ──► train_sage/ ──► custom_weights/
            │
            └─► GPT-SoVITS v2 (5-stage pipeline)
```

### Key Ports & Services

- **STT API** — `127.0.0.1:8001` on orin-nano; accepts multipart WAV uploads at `/v1/audio/transcriptions` (OpenAI-compatible endpoint).
- **MDX Separator** — loaded in-process via `audio_separator` Python library; no network port.
- **GPT-SoVITS** — runs on GPU 0 (`_CUDA_VISIBLE_DEVICES=0`); uses pretrained models from `/opt/gpt-sovits/repo/GPT_SoVITS/pretrained_models/`.

### Dependencies

- Python venv at `/opt/raphael-tts-dataset/venv/` provides `numpy`, `audio_separator`, `faster-whisper`, and standard library modules.
- ffmpeg must be available on PATH for audio cleanup and resampling steps.
- All scripts are owned by the `raphael_user` account and deployed with mode `0755`.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 11:53 AM EST.*
