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

1. **Pre-screening** — Every raw WAV is analyzed for duration (must be 4–11 s) and signal-to-noise ratio (SNR). A composite score (`snr_db − duration_penalty`) ranks clips; only the **top 25** advance.
2. **Vocal stem isolation** — The shortlisted clips are fed through **UVR-MDX-NET-Inst_HQ_3** (via `audio-separator`) to strip instrumental/background audio and extract clean vocal stems.
3. **Denoising & normalization** — Each isolated vocal stem is processed with `ffmpeg`: highpass filter at 85 Hz, FFT denoise (`afftdn`), loudness normalization to −16 LUFS, resampled to **32 kHz mono PCM S16LE**.
4. **Transcription** — Cleaned clips are sent to the local **STT service** at `127.0.0.1:8001` via a multipart HTTP POST to `/v1/audio/transcriptions`. The returned text is stored alongside the clip.
5. **Output** — Final clips land in `/opt/raphael-tts-dataset/curated/` with a JSON manifest.

### `filter_pure_sage.py` — Character-Specific Clip Miner

This script targets clips where the speaker delivers lines in the **Great Sage** persona (formal, robotic speech patterns). It uses two regex filters:

- **`SAGE_START_RE`** — Matches lines beginning with Great Sage signature phrases ("Notice", "Answer", "Confirmed", "Analysis", etc.).
- **`RIMURU_NOISE_RE`** — Rejects clips containing casual/modern slang ("gonna", "dude", "awesome", etc.) that would contaminate the character dataset.

It transcribes each raw clip using **faster-whisper** (`small.en` model, CPU int8) with word-level timestamps and VAD filtering, then applies both regex filters. Matching clips undergo the same MDX isolation + ffmpeg cleanup as `curate_refs.py` and are saved to `/opt/raphael-tts-dataset/pure_sage/` with a `pure_sage_manifest.json`.

### `run_sage_finetune.py` — GPT-SoVITS Fine-Tuning

This script assembles the final training set and runs the full GPT-SoVITS v2 fine-tuning pipeline in **5 stages**:

1. **Clip preparation** — Copies 8 specific isolated vocal stems into `train_sage/wavs/`, applies highpass at 80 Hz, resamples to 32 kHz mono, and writes a `train.list` file mapping each clip to its transcript.
2. **Phoneme & BERT feature extraction** — Runs GPT-SoVITS's data preparation using Chinese-RoBERTa and Chinese-HuBERT pretrained models.
3. **S1 (text-to-semantic) training** — Fine-tunes the BERT-based text encoder.
4. **S2 (semantic-to-mel) training** — Fine-tunes the VITS-based acoustic model.
5. **Weight export** — Copies final checkpoints to `/opt/gpt-sovits/custom_weights/`.

### STT Service (`127.0.0.1:8001`)

A local speech-to-text API running on orin-nano. It exposes an OpenAI-compatible `/v1/audio/transcriptions` endpoint. Both `curate_refs.py` and the curation pipeline use it to generate ground-truth transcripts for each audio clip.

---

## 3. How It's Deployed & Wired Together

### Deployment Flow

All playbooks target **orin-nano** via Ansible over SSH:

- **`curate-raphael-refs.yml`** creates the venv at `/opt/raphael-tts-dataset/venv/`, installs `numpy<2`, `onnxruntime`, and `audio-separator[cpu]`, copies `curate_refs.py` from the repo's `files/` directory, and executes it.
- **`mine-sage-dataset.yml`** copies `mine_and_align_sage.py` from `playbooks/scripts/` to the dataset root and runs it with the dataset venv's Python.
- **`inspect-tts-env.yml`** uses `ansible.builtin.fetch` to pull `curate_refs.py` and `filter_pure_sage.py` from orin-nano to `/tmp/orin-tts-inspect/` on the control node for offline review.

### Data Flow Diagram

```
raw/*.wav
  │
  ├─► curate_refs.py ──► pre-screen (SNR + duration)
  │                         │
  │                    top 25 clips
  │                         │
  │                    MDX vocal isolation ──► isolated/*(Vocals)*.wav
  │                         │
  │                    ffmpeg denoise + 32kHz norm
  │                         │
  │                    STT @ 127.0.0.1:8001 ──► transcript
  │                         │
  │                    curated/ + manifest.json
  │
  ├─► filter_pure_sage.py ──► faster-whisper transcription
  │                         │
  │                    regex filter (SAGE vs RIMURU)
  │                         │
  │                    MDX isolation + ffmpeg cleanup
  │                         │
  │                    pure_sage/ + pure_sage_manifest.json
  │
  └─► run_sage_finetune.py ──► assemble train_sage/

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 07:54 AM EST.*
