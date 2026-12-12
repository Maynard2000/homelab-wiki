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

This is the main curation script. It processes raw `.wav` files through a multi-stage quality funnel:

1. **Pre-screening** — Reads every `.wav` in `/opt/raphael-tts-dataset/raw/`, computes duration, RMS energy, frame-level noise floor (15th percentile), speech level (85th percentile), and an SNR estimate in dB. Clips must be 4–11 seconds long. A composite score (`snr_db − duration_penalty`) ranks them; the top 25 are shortlisted.
2. **Vocal stem isolation** — Uses the `UVR-MDX-NET-Inst_HQ_3` ONNX model via `audio-separator` to split each shortlisted clip into vocal and instrumental stems. Only the vocal stem is kept; instrumental stems are deleted.
3. **STT transcription** — Sends each isolated vocal clip to the local STT service at `127.0.0.1:8001` via a multipart HTTP POST to `/v1/audio/transcriptions`. The returned transcript text is used for quality validation.
4. **Output** — Cleaned, normalized clips land in `/opt/raphael-tts-dataset/curated/`.

### `filter_pure_sage.py` — Character-Specific Clip Mining

This script isolates clips where the speaker is delivering **Great Sage** dialogue (the Raphael persona's in-character voice). It works differently from `curate_refs.py`:

1. **Local STT with word timestamps** — Uses `faster-whisper` (`small.en` model, CPU, int8) directly in-process rather than calling the remote STT API. This gives word-level timestamps and VAD filtering.
2. **Regex matching** — Two regexes filter clips:
   - `SAGE_START_RE` — Matches transcripts that begin with Great Sage catchphrases ("Notice", "Answer", "Confirmed", "Analysis", "Skills", etc.).
   - `RIMURU_NOISE_RE` — Rejects clips containing casual/modern speech patterns ("gonna", "dude", "slime", "heck") that would indicate non-Sage dialogue.
3. **Vocal isolation + cleanup** — Same MDX stem separation as `curate_refs.py`, then `ffmpeg` applies highpass at 85 Hz, FFT denoise (`afftdn=nf=-25`), loudness normalization (`loudnorm=I=-16:TP=-1.5:LRA=7`), resamples to 32 kHz mono PCM S16LE.
4. **Output** — Clean clips go to `/opt/raphael-tts-dataset/pure_sage/` with a `pure_sage_manifest.json` containing filenames, durations, and transcripts.

### `run_sage_finetune.py` — GPT-SoVITS Fine-Tuning

This script assembles the final training set and runs the full GPT-SoVITS v2 fine-tuning pipeline:

1. **Training set assembly** — Takes 8 hand-picked clip IDs (e.g., `0008`, `0009`, `0021`), copies their isolated vocal stems, applies highpass at 80 Hz, resamples to 32 kHz mono, and writes a `train.list` file mapping each clip to its transcript.
2. **5-stage training pipeline** — Runs sequentially inside the GPT-SoVITS repo:
   - **[1/5]** Extract phonemes & BERT features (Chinese RoBERTa + HuBERT)
   - **[2/5]** Extract HuBERT content features
   - **[3/5]** Train S1 (text-to-semantic) and S2 (semantic-to-mel) models
   - **[4/5]** Train GPT (mel-to-audio)
   - **[5/5]** Export final weights to `/opt/gpt-sovits/custom_weights/`
3. **Pretrained bases** — Uses GPT-SoVITS v2 pretrained checkpoints (`s2G2333k.pth`, `s2D2333k.pth`, `s1bert25hz`), Chinese RoBERTa WWM Ext Large for BERT, and Chinese HuBERT Base for content features.

### STT Service (`127.0.0.1:8001`)

A local speech-to-text API running on orin-nano. `curate_refs.py` calls it via HTTP multipart upload; `filter_pure_sage.py` bypasses it and uses `faster-whisper` in-process instead.

---

## 3. How It's Deployed & Wired Together

### Deployment Flow

All playbooks target `orin-nano` and are run from the `homelab-iac` Ansible repository:

- **`curate-raphael-refs.yml`** — Creates the Python venv at `/opt/raphael-tts-dataset/venv/`, installs `numpy<2`, `onnxruntime`, and `audio-separator[cpu]` via pip. Copies `curate_refs.py` to the dataset root (owned by `maynard`, mode `0755`). Executes the script to run stem isolation, denoising, and 32 kHz normalization.
- **`mine-sage-dataset.yml`** — Copies `mine_and_align_sage.py` from the playbook's `scripts/` directory to the dataset root, then runs it with the dataset venv's Python. Outputs a mining summary to stdout.
- **`inspect-tts-env.yml`** — Uses `ansible.builtin.fetch` to pull `curate_refs.py` and `filter_pure_sage.py` from orin-nano to `/tmp/orin-tts-inspect/

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 04:08 AM EST.*
