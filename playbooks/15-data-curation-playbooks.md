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

This script runs a four-stage process on raw `.wav` files in `/opt/raphael-tts-dataset/raw/`:

1. **Pre-screening by SNR & duration.** Each raw clip is analyzed with NumPy: RMS energy is computed, a noise floor is estimated from the 15th-percentile frame RMS, and speech level from the 85th percentile. A composite score (`SNR_dB − duration_penalty`) ranks clips. Only clips between 4–11 seconds pass; the top 25 are shortlisted.

2. **Vocal stem isolation via MDX.** The `audio-separator` library loads the `UVR-MDX-NET-Inst_HQ_3.onnx` model to split each shortlisted clip into vocal and instrumental stems. Only the vocal stem is kept; instrumental stems are discarded.

3. **STT transcription.** Each isolated vocal clip is sent to the local STT service at `127.0.0.1:8001` via a multipart HTTP POST to `/v1/audio/transcriptions`. The returned transcript text is used for quality validation.

4. **Denoising & normalization.** Clean clips are written to `/opt/raphael-tts-dataset/curated/` ready for downstream use.

### `filter_pure_sage.py` — Character-Specific Clip Mining

This script targets clips where the voice matches the **Great Sage** persona specifically:

- **Transcription with word timestamps.** Uses `faster-whisper` (`small.en` model, CPU, int8) to transcribe each raw clip with VAD filtering and per-word timing.
- **Regex-based persona matching.** A `SAGE_START_RE` pattern matches clips beginning with Great Sage catchphrases ("Notice", "Answer", "Confirmed", "Analysis complete", etc.). A `RIMURU_NOISE_RE` pattern rejects clips containing casual/modern speech ("gonna", "dude", "slime", etc.) that would contaminate the character voice.
- **Isolation & cleanup.** Matching clips go through the same MDX vocal separation, then are processed with `ffmpeg`: highpass at 85 Hz, FFT denoise (`afftdn`), loudness normalization (`loudnorm`), resampled to 32 kHz mono PCM. Output lands in `/opt/raphael-tts-dataset/pure_sage/` with a `pure_sage_manifest.json`.

### `run_sage_finetune.py` — GPT-SoVITS Fine-Tuning

This script assembles the final training set and runs the GPT-SoVITS v2 fine-tuning pipeline in five stages:

1. **Clip assembly.** A hardcoded list of 8 Great Sage clips (by ID and exact transcript text) is pulled from the isolated stems directory, highpass-filtered at 80 Hz, resampled to 32 kHz mono, and written to `train_sage/wavs/`.
2. **`train.list` generation.** Each line maps a WAV path to the experiment name, language (`en`), and ground-truth transcript — the format GPT-SoVITS expects.
3. **Phoneme & BERT feature extraction** (Stage 1/5). Uses Chinese RoBERTa-wwm-ext-large for BERT features and Chinese-HuBERT-base for phoneme extraction.
4. **S2G and S2D training** (Stages 2–4/5). Loads pretrained weights (`s2G2333k.pth`, `s2D2333k.pth`, `s1bert25hz` checkpoint) and fine-tunes the semantic and duration prediction models.
5. **Checkpoint export.** Final weights are saved to `/opt/gpt-sovits/custom_weights/`.

### STT Service (`127.0.0.1:8001`)

A local speech-to-text API exposing an OpenAI-compatible `/v1/audio/transcriptions` endpoint. Used by `curate_refs.py` for transcript validation during curation.

---

## 3. How It Is Deployed & Wired Together

### Deployment Flow

All playbooks target `orin-nano` and are run from the `homelab-iac` repository:

- **`curate-raphael-refs.yml`** creates the Python venv at `/opt/raphael-tts-dataset/venv/`, installs `numpy<2`, `onnxruntime`, and `audio-separator[cpu]`, copies `curate_refs.py` to the dataset root (owned by `maynard`, mode `0755`), then executes it.
- **`mine-sage-dataset.yml`** copies `mine_and_align_sage.py` from the playbook's `scripts/` directory to the dataset root, runs it with the dataset venv, and prints the mining summary.
- **`inspect-tts-env.yml`** uses `ansible.builtin.fetch` to pull `curate_refs.py` and `filter_pure_sage.py` from orin-nano to `/tmp/orin-tts-inspect/` on the control node for offline review.

### Data Flow

```
raw/*.wav
  │
  ├─► curate_refs.py ──► pre-screen (SNR/duration)
  │         │
  │         ▼
  │    MDX vocal isolation ──► isolated/*(Vocals)*.wav
  │         │
  │         ▼
  │    STT @ 127.0.0.1:8001 ──► transcript validation
  │         │
  │         ▼
  │    curated/*.wav (clean, normalized)
  │
  ├─► filter_pure_sage.py ──

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 12:18 AM EST.*
