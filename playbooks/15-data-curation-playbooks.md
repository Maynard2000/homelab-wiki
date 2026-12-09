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
3. **Runs MDX vocal isolation** (`UVR-MDX-NET-Inst_HQ_3.onnx`) on each shortlisted clip to extract the clean vocal stem.
4. **Transcribes** each isolated vocal via the local STT API at `127.0.0.1:8001/v1/audio/transcriptions`.
5. **Outputs** cleaned clips to `/opt/raphael-tts-dataset/curated/` with a manifest.

### `filter_pure_sage.py` — Great Sage Character Filter

1. **Scans** all raw `.wav` files (2.2–12 s duration window).
2. **Transcribes** each clip locally using `faster_whisper` (`small.en` model, CPU int8).
3. **Matches** transcripts against a regex of Great Sage catchphrases (e.g., "Confirmed", "Analysis complete", "Answer.") while **rejecting** clips containing Rimuru casual speech patterns ("gonna", "dude", "slime").
4. **Isolates vocals** via MDX separation, then applies ffmpeg cleanup: highpass at 85 Hz, FFT denoise, loudness normalization to −16 LUFS, resampled to 32 kHz mono PCM.
5. **Writes** cleaned clips to `/opt/raphael-tts-dataset/pure_sage/` with a `pure_sage_manifest.json`.

### `run_sage_finetune.py` — GPT-SoVITS Fine-Tuning Pipeline

1. **Prepares** a `train.list` file mapping isolated vocal stems to their exact transcript text.
2. **Applies** ffmpeg highpass (80 Hz) and resamples to 32 kHz mono.
3. **Runs** the full GPT-SoVITS v2 fine-tuning sequence:
   - Phoneme & BERT feature extraction
   - S2G (semantic-to-mel) training
   - S2D (duration predictor) training
   - S1 (text-to-semantic) training
4. **Exports** final checkpoints to `/opt/gpt-sovits/custom_weights/`.

Uses pretrained models from `/opt/gpt-sovits/repo/GPT_SoVITS/pretrained_models/` (v2final-pretrained S2G/S2D/S1 weights, chinese-roberta-wwm-ext-large BERT, chinese-hubert-base).

### `mine_and_align_sage.py` — Autonomous Dataset Miner

Deployed via the `mine-sage-dataset.yml` Ansible playbook. Copies the script to orin-nano and runs it inside the dataset venv to mine additional Great Sage clips from source audio and align transcripts.

---

## 3. How It's Deployed & Wired Together

### Ansible Playbooks

| Playbook | Target Host | Action |
|----------|-------------|--------|
| `mine-sage-dataset.yml` | `orin-nano` | Copies & runs `mine_and_align_sage.py` |
| `deploy_raphael_harvester.yml` | `orin-nano` | Deploys `harvest_dataset.py` + `sources.txt` |

### Data Flow

```
Raw .wav files (/raw/)
    │
    ├─► curate_refs.py ──► MDX isolation ──► STT (127.0.0.1:8001)
    │                                        ──► /curated/
    │
    ├─► filter_pure_sage.py ──► faster_whisper local STT
    │                          ──► MDX isolation ──► ffmpeg cleanup
    │                          ──► /pure_sage/
    │
    └─► mine_and_align_sage.py ──► /isolated/
                                        │
                                        ▼
                              run_sage_finetune.py
                              (GPT-SoVITS v2 pipeline)
                                        │
                                        ▼
                        /opt/gpt-sovits/custom_weights/
```

### Key Ports & Services

- **STT API** — `127.0.0.1:8001` on orin-nano (used by `curate_refs.py` for transcription)
- **GPT-SoVITS** — runs locally on orin-nano GPU (CUDA device 0), no network port exposed during training

### Dependencies

- **Python packages**: `numpy`, `audio-separator` (MDX), `faster-whisper`, `urllib3`
- **System tools**: `ffmpeg` (audio cleanup/resampling)
- **Models**: `UVR-MDX-NET-Inst_HQ_3.onnx` (vocal isolation), `small.en` Whisper (local STT), GPT-SoVITS v2final pretrained checkpoints

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 08:47 AM EST.*
