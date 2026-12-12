# Data Curation & Dataset Playbooks

## Overview

This page documents the automated pipeline for building and maintaining the **Raphael TTS voice dataset** — a collection of audio clips curated, cleaned, and prepared for fine-tuning a GPT-SoVITS voice model. The pipeline runs on **orin-nano** and is orchestrated via Ansible playbooks from the `homelab-iac` repository. Raw audio is processed through a multi-stage pipeline: pre-screening, vocal stem isolation, denoising, transcription, and final training-set assembly.

---

## 1. What Is Installed & Configured

| Component | Path / Endpoint | Purpose |
|-----------|----------------|---------|
| `orin-nano` | `/opt/raphael-tts-dataset/` | Dataset root on orin-nano |
| Python venv | `/opt/raphael-tts-dataset/venv/` | Dedicated virtualenv |
| Raw audio | `/opt/raphael-tts-dataset/raw/` | Source `.wav` files |
| Isolated stems | `/opt/raphael-tts-dataset/isolated/` | Vocal stems from MDX |
| Curated output | `/opt/raphael-tts-dataset/curated/` | Cleaned clips for training |
| Pure Sage output | `/opt/raphael-tts-dataset/pure_sage/` | Character-specific clips |
| Training set | `/opt/raphael-tts-dataset/train_sage/` | Prepared clips + `train.list` |
| STT service | `127.0.0.1:8001` | Local speech-to-text API |
| GPT-SoVITS repo | `/opt/gpt-sovits/repo/` | Voice cloning framework |
| GPT-SoVITS venv | `/opt/gpt-sovits/venv/bin/python3` | Training Python env |
| Custom weights | `/opt/gpt-sovits/custom_weights/` | Fine-tuned checkpoints |

### Ansible Playbooks

| Playbook | Role |
|----------|------|
| `curate-raphael-refs.yml` | Deploys venv, installs deps, runs `curate_refs.py` |
| `mine-sage-dataset.yml` | Deploys & runs `mine_and_align_sage.py` |
| `inspect-tts-env.yml` | Fetches curation scripts from orin-nano for review |

---

## 2. What Each Script & Service Does

### `curate_refs.py` — General Curation Pipeline

This is the main curation script. It processes raw `.wav` files through a quality-gated pipeline:

1. **Pre-screening** — Every raw WAV is analyzed for duration (4–11 s window) and SNR (signal-to-noise ratio in dB). A composite score (`snr_db − duration_penalty`) ranks clips; only the **top 25** are shortlisted.
2. **Vocal stem isolation** — Shortlisted clips are fed through the **UVR-MDX-NET-Inst_HQ_3** model via `audio-separator`, which splits each clip into vocal and instrumental stems. Only the vocal stem is kept.
3. **STT transcription** — Each isolated vocal is sent to the local STT service at `127.0.0.1:8001` via a multipart HTTP POST to `/v1/audio/transcriptions`. The returned text is used for quality validation.
4. **Output** — Cleaned, normalized clips land in `/opt/raphael-tts-dataset/curated/`.

### `filter_pure_sage.py` — Character-Specific Mining

This script isolates clips where the speaker is delivering **Great Sage** dialogue (the Raphael persona's in-character voice). It works differently from general curation:

- **Transcription first** — Uses `faster-whisper` (small.en model, CPU int8) locally to transcribe every raw WAV with word-level timestamps and VAD filtering.
- **Regex gating** — Two regex patterns filter clips:
  - `SAGE_START_RE` — matches known Great Sage opening phrases ("Notice", "Answer", "Confirmed", "Analysis", etc.)
  - `RIMURU_NOISE_RE` — rejects clips containing out-of-character filler ("dude", "gonna", "slime", etc.)
- **Stem isolation + cleanup** — Matching clips go through the same MDX vocal separation, then `ffmpeg` applies highpass at 85 Hz, FFT denoise, loudness normalization (−16 LUFS), and resamples to 32 kHz mono PCM.
- **Output** — Clean clips go to `/opt/raphael-tts-dataset/pure_sage/` with a `pure_sage_manifest.json` containing transcripts and metadata.

### `run_sage_finetune.py` — GPT-SoVITS Training

This script drives the actual voice model fine-tuning in a 5-step pipeline:

1. **Prepare training list** — Copies isolated vocal stems for 8 hardcoded Great Sage clips, normalizes them (highpass 80 Hz, 32 kHz mono), and writes a `train.list` file mapping each WAV to its transcript.
2. **Extract phonemes & BERT features** — Runs GPT-SoVITS `pretrained` stage using Chinese-RoBERTa and HuBERT pretrained models.
3. **Stage 2 G training** — Fine-tunes the semantic token predictor (s2G) from the `gsv-v2final-pretrained` checkpoint.
4. **Stage 2 D training** — Fine-tunes the duration predictor (s2D).
5. **Export weights** — Copies final checkpoints to `/opt/gpt-sovits/custom_weights/`.

### STT Service (`127.0.0.1:8001`)

A local speech-to-text API running on orin-nano. It exposes an OpenAI-compatible `/v1/audio/transcriptions` endpoint. Both `curate_refs.py` and the STT-dependent pipeline stages call this service to get text transcripts from audio clips.

---

## 3. How It's Deployed & Wired Together

### Deployment Flow

All playbooks target `orin-nano` and are run from the `homelab-iac` repository:

- **`curate-raphael-refs.yml`** creates the Python venv at `/opt/raphael-tts-dataset/venv/`, installs `numpy<2`, `onnxruntime`, and `audio-separator[cpu]`, then copies `curate_refs.py` to the dataset root and executes it.
- **`mine-sage-dataset.yml`** copies `mine_and_align_sage.py` to the dataset root and runs it with the dataset venv's Python interpreter.
- **`inspect-tts-env.yml`** uses `ansible.builtin.fetch` to pull `curate_refs.py` and `filter_pure_sage.py` from orin-nano to `/tmp/orin-tts-inspect/` on the control node for offline review.

### Data Flow

```
raw/*.wav
  │
  ├─► curate_refs.py ──► pre-screen (SNR + duration)
  │       │                    │
  │       │              top 25 shortlist
  │       │                    │
  │       ▼                    ▼
  │   MDX vocal isolation ──► isolated/*(Vocals)*.wav
  │       │
  │       ▼
  │   STT @ 127.0.0.1:8001 ──► transcript validation
  │       │
  │       ▼
  │   curated/ (clean clips)
  │
  ├─► filter_pure_sage.py ──► faster-whisper transcription
  │       │
  │       ▼
  │   regex gate (SAGE_START_RE / RIMURU_NOISE_RE)
  │       │
  │       ▼
  │   MDX isolation ──► ffmpeg cleanup ──► pure_sage/
  │
  └─► run_sage_finetune.py ──► train_sage/
          │

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 03:25 PM EST.*
