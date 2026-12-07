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
3. **Regex matching**: clips must start with a Great Sage phrase (matched by `SAGE_START_RE` — e.g., "notice", "confirmed", "analysis", "unique skill") and must **not** contain casual/Rimuru-style language (blocked by `RIMURU_NOISE_RE` — e.g., "gonna", "dude", "slime").
4. **Vocal isolation** via the same `UVR-MDX-NET-Inst_HQ_3` model.
5. **Audio cleanup** via ffmpeg: highpass at 85 Hz, FFT denoise (`afftdn=nf=-25`), loudness normalization to −16 LUFS with true-peak ceiling of −1.5 dB, resampled to 32 kHz mono PCM S16LE.
6. Outputs cleaned clips to `/opt/raphael-tts-dataset/pure_sage/` prefixed with `sage_`, plus a `pure_sage_manifest.json` with metadata (filename, duration, transcript).

### `run_sage_finetune.py` — GPT-SoVITS Fine-Tuning Driver

1. **Prepares training data**: takes 8 hand-picked isolated vocal clips from `/opt/raphael-tts-dataset/isolated/`, applies ffmpeg highpass at 80 Hz, resamples to 32 kHz mono, and writes them to `/opt/raphael-tts-dataset/train_sage/wavs/`.
2. **Generates `train.list`**: a pipe-delimited manifest (`path|experiment_name|language|transcript`) consumed by GPT-SoVITS.
3. **Runs the 5-stage training pipeline** inside `/opt/gpt-sovits/repo/GPT_SoVITS/` using the dedicated venv at `/opt/gpt-sovits/venv/bin/python3`:
   - Stage 1: Extract phonemes & BERT features (using `chinese-roberta-wwm-ext-large` and `chinese-hubert-base` pretrained models).
   - Subsequent stages: S2 data preparation, S2G/S2D training, S1 training, and inference setup.
4. **Exports weights** to `/opt/gpt-sovits/custom_weights/`.

### `mine_and_align_sage.py` — Autonomous Dataset Miner

Deployed and executed via the `mine-sage-dataset.yml` playbook. Copies the script to the dataset root and runs it with the dataset venv. Performs ongoing mining and strict transcript alignment for new Great Sage clips.

---

## 3. How It Is Deployed & Wired Together

### Ansible Playbooks

| Playbook | Target Host | What It Does |
|----------|-------------|--------------|
| `curate-raphael-refs.yml` | `orin-nano` | Copies `curate_refs.py` to `/opt/raphael-tts-dataset/` (owned by `maynard`, mode `0755`), then executes it with the curator venv. Displays top 5 curated clips from stdout. |
| `mine-sage-dataset.yml` | `orin-nano` | Copies `mine_and_align_sage.py` to the dataset root, runs it with the dataset venv, and prints the mining summary. |
| `inspect-tts-env.yml` | `orin-nano` | Fetches `curate_refs.py` and `filter_pure_sage.py` from the host to `/tmp/orin-tts-inspect/` for local inspection. |

### Data Flow

```
raw/*.wav
    │
    ├─► curate_refs.py ──► pre-screen (SNR + duration) ──► top 25
    │       │
    │       ▼
    │   MDX vocal isolation ──► isolated/*(Vocals)*.wav
    │       │
    │       ▼
    │   STT @ 127.0.0.1:8001 ──► curated/ (cleaned + transcribed)
    │
    ├─► filter_pure_sage.py ──► duration gate (2.2–12s)
    │       │
    │       ▼
    │   faster-whisper transcription ──► regex match (SAGE_START_RE / RIMURU_NOISE_RE)
    │       │
    │       ▼
    │   MDX vocal isolation ──► ffmpeg cleanup (highpass, denoise, loudnorm, 32kHz)
    │       │
    │       ▼
    │   pure_sage/ + pure_sage_manifest.json
    │
    └─► run_sage_finetune.py ──► train_sage/wavs/ + train.list
            │
            ▼
        GPT-SoVITS 5-stage training ──► custom_weights/
```

### Key Ports & Services

- **STT service** listens on `127.0.0.1:8001` and exposes an OpenAI-compatible `/v1/audio/transcriptions` endpoint. `curate_refs.py` POSTs raw WAV bytes as multipart form-data with a 30-second timeout.
- **`filter_pure_sage.py`** does **not** use the STT service — it runs `faster-whisper` locally in-process (CPU, int8 quantization) for transcription.

### Shared Dependencies

Both curation scripts rely on:
- **`audio_separator`** library with the `UVR-MDX-NET-Inst_HQ_3.onnx` model for vocal/instrumental stem separation.
- **`ffmpeg`** for audio post-processing (resampling, filtering, normalization).
- **`numpy`** for signal analysis (SNR computation in `curate_refs.py`).
- The **`isolated/`** directory serves as a shared staging area — both scripts write separated vocal stems there, and `run_sage_finetune.py` reads from it to build the training set.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 02:36 PM EST.*
