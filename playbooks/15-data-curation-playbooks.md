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
3. **Runs MDX vocal separation** (`UVR-MDX-NET-Inst_HQ_3.onnx`) on each shortlisted clip to extract the vocal stem.
4. **Transcribes** each vocal stem via the local STT service at `127.0.0.1:8001` using a multipart form POST to `/v1/audio/transcriptions`.
5. Outputs cleaned, transcribed clips into `/opt/raphael-tts-dataset/curated/`.

### `filter_pure_sage.py` — Great Sage Character Filter

1. Scans all raw `.wav` files (2.2–12 s duration window).
2. Transcribes each clip locally using **faster-whisper** (`small.en`, CPU int8) with word-level timestamps.
3. Applies two regex gates:
   - **Sage start match** — clip must begin with a Great Sage phrase (e.g., "Notice", "Answer", "Confirmed", "Analysis").
   - **Rimuru noise exclusion** — rejects clips containing casual/human phrases ("gonna", "dude", "slime", etc.).
4. Runs MDX vocal separation on matched clips.
5. Post-processes with **ffmpeg**: highpass at 85 Hz, FFT denoise, loudness normalization (−16 LUFS, −1.5 dBTP), resampled to 32 kHz mono PCM.
6. Writes results and a `pure_sage_manifest.json` to `/opt/raphael-tts-dataset/pure_sage/`.

### `run_sage_finetune.py` — GPT-SoVITS Fine-Tuning Driver

1. Copies 8 hand-picked isolated vocal stems into `/opt/raphael-tts-dataset/train_sage/wavs/`, applying a highpass at 80 Hz and resampling to 32 kHz mono.
2. Generates a `train.list` file mapping each clip to its transcript text.
3. Runs the full GPT-SoVITS v2 fine-tuning pipeline in 5 stages:
   - **[1/5]** Extract phonemes & BERT features
   - **[2/5]** Extract HuBERT features
   - **[3/5]** Train S2 (semantic) model
   - **[4/5]** Train S2D (duration predictor)
   - **[5/5]** Export final weights to `/opt/gpt-sovits/custom_weights/`
4. Uses pretrained models from `gsv-v2final-pretrained` (s2G, s2D, s1bert checkpoints) plus `chinese-roberta-wwm-ext-large` and `chinese-hubert-base` BERT/HuBERT backbones.

### `mine_and_align_sage.py` — Autonomous Dataset Miner

Deployed and executed via the `mine-sage-dataset.yml` Ansible playbook. Mines additional Great Sage clips from source audio and performs strict transcript alignment.

---

## 3. How It Is Deployed & Wired Together

### Ansible Playbooks

| Playbook | Target Host | Role |
|----------|-------------|------|
| `mine-sage-dataset.yml` | `orin-nano` | Copies and runs `mine_and_align_sage.py` |
| `deploy_raphael_harvester.yml` | `orin-nano` | Deploys `harvest_dataset.py` + `sources.txt` |

### Data Flow

```
Raw .wav files (/raw/)
        │
        ▼
  Pre-screen (duration + SNR)
        │
        ▼
  MDX Vocal Separation (/isolated/)
        │
        ▼
  STT Transcription (127.0.0.1:8001)
        │
        ▼
  Curated clips (/curated/)
  Pure Sage clips (/pure_sage/)
        │
        ▼
  train_sage/ (train.list + wavs/)
        │
        ▼
  GPT-SoVITS Fine-Tune
        │
        ▼
  Custom weights (/opt/gpt-sovits/custom_weights/)
```

### Key Ports & Services

- **STT API** — `127.0.0.1:8001` on orin-nano; accepts multipart audio uploads at `/v1/audio/transcriptions`
- **GPT-SoVITS training** — runs locally on GPU 0 (`_CUDA_VISIBLE_DEVICES=0`), no network exposure
- **Ansible deployment** — scripts are copied via `ansible.builtin.copy` with mode `0755`, owned by `{{ raphael_user }}`

### Dependencies

- **Python packages**: `numpy`, `audio-separator` (MDX), `faster-whisper`, `torch` (via GPT-SoVITS venv)
- **System tools**: `ffmpeg` (audio post-processing), `wave` (stdlib)
- **Pretrained models**: UVR-MDX-NET-Inst_HQ_3 (vocal separation), Whisper small.en (STT), GSV-v2final (TTS backbone)

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 06:08 PM EST.*
