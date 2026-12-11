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

This is the main curation script. It runs a four-stage process:

1. **Pre-screening** — Scans all `.wav` files in `raw/`, computes duration, RMS energy, and SNR (signal-to-noise ratio) using frame-level analysis. Clips must be 4–11 seconds long. A scoring formula penalizes durations far from the 6.5-second sweet spot. The top 25 clips by score are shortlisted.
2. **Vocal stem isolation** — Uses the `UVR-MDX-NET-Inst_HQ_3` ONNX model via `audio-separator` to split each shortlisted clip into vocal and instrumental stems. Only the vocal stem is kept.
3. **Denoising & normalization** — Applies `ffmpeg` filters: highpass at 85 Hz, FFT denoise (`afftdn`), loudness normalization to −16 LUFS, resampled to 32 kHz mono PCM.
4. **Transcription** — Sends each cleaned clip to the local STT service at `127.0.0.1:8001` via a multipart HTTP POST to `/v1/audio/transcriptions`. The transcript is stored alongside the clip metadata.

Output lands in `curated/` with a JSON manifest.

### `filter_pure_sage.py` — Character-Specific Mining

This script isolates clips where the speaker is delivering **Great Sage** dialogue (the Raphael persona's in-character voice). It uses two regex filters:

- **`SAGE_START_RE`** — Matches lines beginning with Great Sage catchphrases ("Notice", "Answer", "Confirmed", "Analysis complete", etc.)
- **`RIMURU_NOISE_RE`** — Rejects clips containing casual/modern speech patterns ("gonna", "dude", "slime", etc.)

It transcribes each raw clip locally using `faster-whisper` (`small.en` model, CPU int8), applies both filters, then runs the same MDX isolation + ffmpeg cleanup pipeline. Output goes to `pure_sage/` with a manifest.

### `run_sage_finetune.py` — GPT-SoVITS Fine-Tuning

This script assembles the final training set and drives the GPT-SoVITS v2 training pipeline in five stages:

1. **Clip assembly** — Copies 8 hand-picked isolated vocal stems into `train_sage/wavs/`, applies highpass + 32 kHz resampling, and writes a `train.list` file mapping each clip to its transcript.
2. **Phoneme & BERT feature extraction** — Runs GPT-SoVITS preprocessing using Chinese-RoBERTa and Chinese-HuBERT pretrained models.
3. **S1 (text-to-semantic) training** — Fine-tunes the BERT-based text encoder.
4. **S2 (semantic-to-mel) training** — Fine-tunes the VITS-based acoustic model.
5. **Weight export** — Copies final checkpoints to `/opt/gpt-sovits/custom_weights/`.

### STT Service (`127.0.0.1:8001`)

A local speech-to-text API running on orin-nano. `curate_refs.py` calls it via HTTP for transcription. The service exposes an OpenAI-compatible `/v1/audio/transcriptions` endpoint.

---

## 3. How It's Deployed & Wired Together

### Deployment Flow

All playbooks target `orin-nano` and are run from the `homelab-iac` repository:

- **`curate-raphael-refs.yml`** creates the Python venv, installs `numpy<2`, `onnxruntime`, and `audio-separator[cpu]`, copies `curate_refs.py` to the dataset root, and executes it.
- **`mine-sage-dataset.yml`** copies `mine_and_align_sage.py` to orin-nano and runs it with the dataset venv's Python.
- **`inspect-tts-env.yml`** uses `ansible.builtin.fetch` to pull `curate_refs.py` and `filter_pure_sage.py` from orin-nano to `/tmp/orin-tts-inspect/` for local review — useful for auditing without SSH.

### Data Flow

```
raw/*.wav
  │
  ├─► curate_refs.py ──► pre-screen (SNR, duration)
  │                         │
  │                         ▼
  │                    MDX vocal isolation ──► isolated/
  │                         │
  │                         ▼
  │                    ffmpeg denoise + 32kHz ──► curated/
  │                         │
  │                         ▼
  │                    STT @ 127.0.0.1:8001 ──► transcripts
  │
  ├─► filter_pure_sage.py ──► faster-whisper transcription
  │                             │
  │                             ▼
  │                        regex filter (Sage vs. noise)
  │                             │
  │                             ▼
  │                        MDX + ffmpeg ──► pure_sage/
  │
  └─► run_sage_finetune.py ──► assemble train_sage/
                                │
                                ▼
                           GPT-SoVITS S1 + S2 training
                                │
                                ▼
                           custom_weights/
```

### Key Ports & Paths

- **STT API**: `127.0.0.1:8001` on orin-nano (localhost only)
- **GPT-SoVITS pretrained models**: `/opt/gpt-sovits/repo/GPT_SoVITS/pretrained_models/

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 12:54 PM EST.*
