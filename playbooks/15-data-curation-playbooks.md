# Data Curation & Dataset Playbooks

## Overview

This page documents the automated pipeline for building and maintaining the **Raphael TTS voice dataset** — a collection of audio clips curated, cleaned, and prepared for fine-tuning a GPT-SoVITS voice model. The pipeline runs on the **orin-nano** host and is orchestrated via Ansible playbooks from the `homelab-iac` repository.

---

## 1. What Is Installed & Configured

| Component | Location | Purpose |
|-----------|----------|---------|
| Dataset root | `/opt/raphael-tts-dataset/` | Top-level directory for all dataset artifacts |
| Python venv | `/opt/raphael-tts-dataset/venv/` | Dedicated virtualenv for curation scripts |
| Raw audio | `/opt/raphael-tts-dataset/raw/` | Source `.wav` files before any processing |
| Isolated stems | `/opt/raphael-tts-dataset/isolated/` | Vocal stems extracted by MDX separation |
| Curated output | `/opt/raphael-tts-dataset/curated/` | Final cleaned clips ready for training |
| Pure Sage output | `/opt/raphael-tts-dataset/pure_sage/` | Character-specific "Great Sage" clips |
| Training set | `/opt/raphael-tts-dataset/train_sage/` | Prepared clips + `train.list` for GPT-SoVITS |
| STT service | `127.0.0.1:8001` | Local speech-to-text API (OpenAI-compatible `/v1/audio/transcriptions`) |
| GPT-SoVITS repo | `/opt/gpt-sovits/repo/` | Voice cloning / TTS fine-tuning framework |
| GPT-SoVITS venv | `/opt/gpt-sovits/venv/bin/python3` | Python environment for training |
| Custom weights | `/opt/gpt-sovits/custom_weights/` | Exported fine-tuned model checkpoints |

---

## 2. What Each Script Does (Plain English)

### `curate_refs.py` — General Reference Clip Curator

1. **Pre-screens** all raw `.wav` files by duration (4–11 s) and signal-to-noise ratio (SNR), scoring each clip with a formula that penalizes durations far from 6.5 s (`score = snr_db − dur_penalty`).
2. **Shortlists** the top 25 highest-scoring clips.
3. **Isolates vocals** using the `UVR-MDX-NET-Inst_HQ_3` model via the `audio_separator` library, discarding instrumental stems.
4. **Transcribes** each isolated vocal clip by POSTing it to the local STT service on port **8001** using a hand-built multipart/form-data request.
5. Outputs curated clips to `/opt/raphael-tts-dataset/curated/`.

### `filter_pure_sage.py` — Great Sage Character Clip Filter

1. **Duration gate**: keeps only clips between 2.2–12.0 seconds.
2. **Local transcription** using `faster-whisper` (`small.en` model, CPU int8) with word-level timestamps.
3. **Regex matching**: clips must start with Great Sage–style phrases (matched by `SAGE_START_RE`: "notice", "confirmed", "analysis", "unique skill", etc.) and must **not** contain casual/Rimuru-style filler words (blocked by `RIMURU_NOISE_RE`: "gonna", "dude", "slime", etc.).
4. **Vocal isolation** via the same `UVR-MDX-NET-Inst_HQ_3` model.
5. **Audio cleanup** via `ffmpeg`: highpass at 85 Hz, FFT denoise (`afftdn=nf=-25`), loudness normalization (`loudnorm=I=-16:TP=-1.5:LRA=7`), resampled to 32 kHz mono PCM S16LE.
6. Outputs cleaned clips to `/opt/raphael-tts-dataset/pure_sage/` with a `pure_sage_manifest.json` containing filenames, durations, and transcripts.

### `run_sage_finetune.py` — GPT-SoVITS Fine-Tuning Driver

1. **Prepares training data**: copies 8 hand-picked isolated vocal clips into `train_sage/wavs/`, applies highpass at 80 Hz, resamples to 32 kHz mono, and writes a `train.list` file in GPT-SoVITS format (`path|speaker|language|transcript`).
2. **Runs a 5-step training pipeline** using pretrained GPT-SoVITS v2 models (s2G, s2D, s1bert, Chinese RoBERTa, HuBERT) with `CUDA_VISIBLE_DEVICES=0`.
3. **Exports weights** to `/opt/gpt-sovits/custom_weights/`.

### `mine_and_align_sage.py` — Autonomous Dataset Miner

Deployed via the `mine-sage-dataset.yml` playbook. Runs on orin-nano using the dataset venv to autonomously mine additional Great Sage clips and align transcripts.

---

## 3. How It Is Deployed & Wired Together

### Ansible Playbooks

| Playbook | Target Host | What It Does |
|----------|-------------|--------------|
| `curate-raphael-refs.yml` | `orin-nano` | Copies `curate_refs.py` to the dataset root (owned by `maynard`, mode `0755`), then executes it via the curator venv. Displays top 5 curated clips from stdout. |
| `mine-sage-dataset.yml` | `orin-nano` | Copies `mine_and_align_sage.py` from the playbook's `scripts/` directory, runs it with the dataset venv, and prints the mining summary. |
| `inspect-tts-env.yml` | `orin-nano` | Fetches `curate_refs.py` and `filter_pure_sage.py` from orin-nano to `/tmp/orin-tts-inspect/` for local inspection. |

### Data Flow

```
raw/*.wav
    │
    ├─► curate_refs.py ──► pre-screen (SNR + duration) ──► top 25
    │       │                                                    │
    │       │         MDX vocal isolation ◄─────────────────────┘
    │       │                 │
    │       │    isolated/*(Vocals)*.wav
    │       │                 │
    │       │    STT @ 127.0.0.1:8001 ──► transcript
    │       │                 │
    │       └────────────────► curated/
    │
    └─► filter_pure_sage.py ──► duration gate (2.2–12s)
            │
            faster-whisper transcription
            │
            regex match (SAGE_START_RE ✓, RIMURU_NOISE_RE ✗)
            │
            MDX vocal isolation ──► ffmpeg cleanup
            │
            └──────────────────────► pure_sage/ + manifest.json
                                          │
                                          ▼
                                   run_sage_finetune.py
                                          │
                                   train_sage/train.list
                                          │
                                   GPT-SoVITS 5-step training
                                          │
                                          ▼
                              /opt/gpt-sovits/custom_weights/
```

### Key Ports & Services

- **STT service** listens on `127.0.0.1:8001` exposing an OpenAI-compatible `/v1/audio/transcriptions` endpoint. `curate_refs.py` POSTs WAV files to it; `filter_pure_sage.py` bypasses this and uses `faster-whisper` locally instead.
- **No external network calls** — all processing is local to orin-nano.

### Audio Processing Chain (ffmpeg)

Both scripts use `ffmpeg` for final normalization but with slightly different settings:

| Parameter | `curate_refs.py` | `filter_pure_sage.py` | `run_sage_finetune.py` |
|-----------|-------------------|------------------------|------------------------|
| Highpass | via denoise chain | 85 Hz | 80 Hz |
| Denoise | — | `afftdn=nf=-25` | — |
| Loudness norm | — | `I=-16:TP=-1.5:LRA=7` | — |
| Sample rate | 32 kHz | 32 kHz | 32 kHz |
| Channels | Mono | Mono | Mono |
| Codec | PCM S16LE | PCM S16LE | PCM S16LE |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 07:31 AM EST.*
