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
5. **Audio cleanup** via `ffmpeg`: highpass at 85 Hz, FFT denoise (`afftdn=nf=-25`), loudness normalization to −16 LUFS with −1.5 dBTP ceiling, resampled to 32 kHz mono PCM 16-bit.
6. Writes cleaned clips to `/opt/raphael-tts-dataset/pure_sage/` and a `pure_sage_manifest.json` with metadata (filename, duration, transcript).

### `run_sage_finetune.py` — GPT-SoVITS Fine-Tuning Driver

1. **Prepares training data**: copies 8 hand-picked isolated vocal clips into `train_sage/wavs/`, applies highpass filtering at 80 Hz, resamples to 32 kHz mono, and generates a `train.list` file mapping each clip to its transcript text.
2. **Runs a 5-step training pipeline** using GPT-SoVITS pretrained models (v2final):
   - **[1/5]** Extract phonemes & BERT features (using `chinese-roberta-wwm-ext-large` and `chinese-hubert-base`).
   - **[2/5]** Train the semantic token GPT (s1bert).
   - **[3/5]** Train the VITS-based acoustic model (s2).
   - **[4/5]** Train the duration predictor.
   - **[5/5]** Export final weights to `/opt/gpt-sovits/custom_weights/`.
3. All steps run on GPU (`_CUDA_VISIBLE_DEVICES=0`) in full precision (`is_half=False`).

### `mine_and_align_sage.py` — Autonomous Dataset Miner

Deployed and executed via the `mine-sage-dataset.yml` playbook. This script autonomously mines additional Great Sage clips from raw audio and performs strict transcript alignment, expanding the dataset beyond the initial hand-curated set.

---

## 3. How It Is Deployed & Wired Together

### Ansible Playbooks

| Playbook | Target Host | What It Does |
|----------|-------------|--------------|
| `curate-raphael-refs.yml` | `orin-nano` | Copies `curate_refs.py` to the dataset root (owned by `maynard`, mode `0755`), then executes it via the curator venv. Displays top 5 curated clips from stdout. |
| `mine-sage-dataset.yml` | `orin-nano` | Copies `mine_and_align_sage.py` from the playbook's `scripts/` directory, runs it with the dataset venv, and prints the mining summary. |
| `inspect-tts-env.yml` | `orin-nano` | Fetches `curate_refs.py` and `filter_pure_sage.py` from the host to `/tmp/orin-tts-inspect/` for local inspection — a read-only diagnostic playbook. |

### Data Flow

```
raw/*.wav
    │
    ├──► curate_refs.py ──► isolated/ (vocal stems) ──► curated/ (top-25 cleaned clips)
    │         │
    │         └── STT @ 127.0.0.1:8001 (transcription)
    │
    ├──► filter_pure_sage.py ──► isolated/ ──► pure_sage/ (character clips + manifest)
    │              │
    │              └── faster-whisper (local, CPU int8)
    │
    └──► run_sage_finetune.py ──► train_sage/wavs/ + train.list
                    │
                    └──► GPT-SoVITS training ──► custom_weights/
```

### Key Ports & Services

- **Port 8001** (`127.0.0.1`): Local STT service exposing an OpenAI-compatible `/v1/audio/transcriptions` endpoint. Used by `curate_refs.py` for transcription. The `filter_pure_sage.py` script bypasses this and uses `faster-whisper` directly on CPU.

### Audio Processing Chain

All scripts converge on the same audio normalization target: **32 kHz, mono, PCM 16-bit**. The `ffmpeg` filter chain applies highpass filtering (80–85 Hz), FFT-based denoising, and loudness normalization (−16 LUFS, −1.5 dBTP, LRA 7) to ensure consistent input quality for the GPT-SoVITS training pipeline.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 10:47 PM EST.*
