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

This is the main curation script. It runs a **three-stage funnel** on raw `.wav` files:

1. **Pre-screening** — Every raw WAV is analyzed for duration (must be 4–11 s) and signal-to-noise ratio (SNR). A composite score (`snr_db − duration_penalty`) ranks clips. Only the **top 25** are shortlisted.
2. **Vocal stem isolation** — The shortlisted clips are fed through **UVR-MDX-NET-Inst_HQ_3** (an ONNX model loaded via `audio-separator`) to separate vocals from background music/effects. Only the vocal stem is kept; instrumental stems are deleted.
3. **Transcription & scoring** — Each isolated vocal clip is sent to the local STT service at `127.0.0.1:8001` via a multipart HTTP POST to `/v1/audio/transcriptions`. The transcript is stored alongside audio metadata in a manifest.

Final output lands in `/opt/raphael-tts-dataset/curated/` with a JSON manifest.

### `filter_pure_sage.py` — Character-Specific Mining

This script isolates clips where the speaker delivers lines in the **Great Sage persona** (formal, robotic speech patterns). It works differently from `curate_refs.py`:

- **Regex-based text matching** — Two regexes filter transcripts:
  - `SAGE_START_RE` matches Great Sage opening words (*"Notice," "Answer," "Confirmed," "Warning,"* etc.)
  - `RIMURU_NOISE_RE` rejects casual/Rimuru-style speech (*"gonna," "dude," "awesome," "slime"*)
- **Local Whisper STT** — Uses `faster-whisper` with the `small.en` model (int8, CPU) with word-level timestamps and VAD filtering, rather than the remote STT service.
- **Duration gate** — Clips must be 2.2–12 s.
- **MDX isolation + ffmpeg cleanup** — Matching clips go through the same UVR-MDX vocal separation, then are cleaned with `ffmpeg`: highpass at 85 Hz, FFT denoise (`afftdn`), loudness normalization (`loudnorm`), resampled to **32 kHz mono PCM S16LE**.

Output: `/opt/raphael-tts-dataset/pure_sage/` with `pure_sage_manifest.json`.

### `run_sage_finetune.py` — GPT-SoVITS Training

This script assembles the final training set and runs the **5-stage GPT-SoVITS fine-tuning pipeline**:

1. **Clip assembly** — A hardcoded list of 8 Great Sage clips (by ID and exact transcript text) is copied from `isolated/` into `train_sage/wavs/`, resampled to 32 kHz mono via ffmpeg.
2. **`train.list` generation** — Each line maps `wav_path|experiment_name|language|transcript`.
3. **Phoneme & BERT feature extraction** — Uses Chinese RoBERTa-wwm-ext-large for BERT features and Chinese-HuBERT-base for audio features, with pretrained GSV-v2 weights (`s2G2333k.pth`, `s2D2333k.pth`, `s1bert25hz` checkpoint).
4. **S2 model training** — Fine-tunes the semantic-to-mel decoder.
5. **Weight export** — Final checkpoints are saved to `/opt/gpt-sovits/custom_weights/`.

All training runs with `is_half=False` (full precision) on CUDA device 0.

### STT Service (`127.0.0.1:8001`)

A local speech-to-text API exposing an OpenAI-compatible `/v1/audio/transcriptions` endpoint. `curate_refs.py` calls it via `urllib.request` with a 30-second timeout. The `filter_pure_sage.py` script bypasses this and uses `faster-whisper` directly for word-level timestamps.

---

## 3. How It's Deployed & Wired Together

### Deployment Flow

```
homelab-iac repo
  ├── playbooks/curate-raphael-refs.yml   ──→ copies curate_refs.py to orin-nano
  ├── playbooks/mine-sage-dataset.yml     ──→ copies mine_and_align_sage.py to orin-nano
  └── playbooks/inspect-tts-env.yml       ──→ fetches scripts back for review
```

**`curate-raphael-refs.yml`** performs these steps on `orin-nano`:
- Creates a Python venv at `/opt/raphael-tts-dataset/venv/`
- Installs `numpy<2`, `onnxruntime`, and `audio-separator[cpu]`
- Copies `curate_refs.py` (owned by `maynard`, mode `0755`)
- Runs the script

**`mine-sage-dataset.yml`** copies `mine_and_align_sage.py` and executes it with the dataset venv's Python, then prints the mining summary.

**`inspect-tts-env.yml`** uses `ansible.builtin.fetch` to pull `curate_refs.py` and `filter_pure_sage.py` from orin-nano to `/tmp/orin-tts-inspect/` for local code review.

### Data Flow Diagram

```
raw/*.wav
  │
  ├─→ curate_refs.py ──→ pre-screen (SNR + duration)
  │                         │
  │                    top 25 shortlisted
  │                         │

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 04:40 PM EST.*
