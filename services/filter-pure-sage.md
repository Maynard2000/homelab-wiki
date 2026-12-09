# Pure SAGE Filter

## Overview

The **Pure SAGE Filter** is a Python pipeline that automatically identifies, isolates, and cleans voice clips belonging to the "Great Sage" character from a raw audio dataset. It sits at the front of a TTS (text-to-speech) training workflow: raw WAV recordings are scanned, filtered for character authenticity, stripped of background music, and normalized into clean, training-ready vocal samples. The output feeds directly into a GPT-SoVITS fine-tuning pipeline (`run_sage_finetune.py`) to produce a voice model that speaks exclusively in the Great Sage's cadence.

---

## What Is Installed and Configured

| Component | Purpose |
|-----------|---------|
| `filter_pure_sage.py` | Main filter script |
| `mine_and_align_sage.py` | Acoustic fingerprinting & alignment miner |
| `faster-whisper` (small.en, int8) | Local speech-to-text with word timestamps |
| `audio_separator` + `UVR-MDX-NET-Inst_HQ_3.onnx` | AI source separation (vocal extraction) |
| `ffmpeg` | Audio post-processing (highpass, denoise, loudness norm) |
| `numpy` | Numerical ops for acoustic fingerprinting & duration math |

**Key directories on `orin-nano`:**

| Path | Role |
|------|------|
| `/opt/raphael-tts-dataset/raw/` | Input: raw WAV clips (mixed audio, any character) |
| `/opt/raphael-tts-dataset/isolated/` | Intermediate: vocal stems after source separation |
| `/opt/raphael-tts-dataset/pure_sage/` | Output: cleaned Great Sage clips + manifest |
| `/opt/raphael-tts-dataset/train_sage/` | Training-ready clips, lists, and verified JSON |
| `/opt/gpt-sovits/repo/` | GPT-SoVITS fine-tuning repo and pretrained models |

---

## How Each Stage Works

### 1. Duration Gate

Every WAV in `raw/` is opened with Python's `wave` module. Clips shorter than **2.2 s** or longer than **12.0 s** are skipped immediately. This eliminates silence padding and overly long multi-line recordings that would hurt training quality.

### 2. Speech-to-Text Transcription

Surviving clips are transcribed using `faster-whisper` (model `small.en`, int8 quantization, CPU-only). The model runs with `word_timestamps=True` and `vad_filter=True`, returning both the full text and a per-word timing list. This is the first character-authenticity gate.

### 3. Character Filtering (Two Regex Gates)

Transcripts are tested against two compiled regex patterns:

- **`SAGE_START_RE`** — the clip must *begin* with a Great Sage signature phrase: `notice`, `answer`, `confirmed`, `understood`, `report`, `warning`, `affirmative`, `negative`, `unique skill`, `extra skill`, `skills`, `attained`, `creating`, `deletion of data`, `receiving thought`, `judging from`, `signs of life`, `the magic of`, `the energy has`, `it appears`, and others.
- **`RIMURU_NOISE_RE`** — the clip must *not* contain Rimuru's casual speech patterns: `gonna`, `wanna`, `dude`, `heck`, `crap`, `slime`, `baldi`, `p-ha`, `shabam`, `uh-huh`, and similar colloquialisms.

Only clips that pass **both** gates (SAGE match + no Rimuru noise) are promoted to the isolation stage.

### 4. AI Source Separation

Promoted clips are fed into the `audio_separator` library using the **UVR-MDX-NET-Inst_HQ_3** ONNX model. This AI model splits each WAV into stems (vocals, accompaniment, etc.). The script keeps only the file whose name contains `"vocals"` and deletes the rest. Vocal stems land in `/opt/raphael-tts-dataset/isolated/`.

### 5. Audio Post-Processing (ffmpeg)

Each isolated vocal stem is cleaned with a single `ffmpeg` pass:

- **Highpass filter** at 85 Hz — removes rumble and low-frequency noise
- **FFT denoise** (`afftdn=nf=-25`) — suppresses broadband background hiss
- **Loudness normalization** (`loudnorm=I=-16:TP=-1.5:LRA=7`) — EBU R128 compliant, targeting −16 LUFS integrated loudness
- **Resample** to 32 kHz, mono, 16-bit PCM

Output files are written to `/opt/raphael-tts-dataset/pure_sage/` with a `sage_` prefix. A **`pure_sage_manifest.json`** is generated containing each clip's source path, name, duration, transcript, and clean file path.

---

## Acoustic Fingerprinting & Alignment (`mine_and_align_sage.py`)

This companion script performs deeper quality analysis on the isolated clips:

- **Acoustic fingerprinting** — computes a 50-dimensional vector per clip from 24 log-mel band means, band standard deviations, spectral centroid, and spectral flatness. Also extracts SNR (dB), reverb ratio, and duration.
- **Anchor matching** — compares each clip's fingerprint against a set of known Great Sage anchor clips (IDs: `0008`, `0009`, `0021`, `0026`, `0038`, `0113`, `0134`, `0161`) using cosine similarity.
- **Cadence normalization** — rewrites transcripts to enforce Great Sage punctuation style (e.g., `"Notice."` → `"Notice, "`).
- **Output** — writes `verified_sage_dataset.json` and `sage_train.list` to `/opt/raphael-tts-dataset/train_sage/`.

This script is deployed and executed via the **`mine-sage-dataset.yml`** Ansible playbook, which copies the script to `orin-nano` and runs it using the dataset venv at `/opt/raphael-tts-dataset/venv/bin/python`.

---

## Downstream: GPT-SoVITS Fine-Tuning

The cleaned clips feed into `run_sage_finetune.py`, which:

1. Copies anchor clips from `isolated/` into `train_sage/wavs/` with highpass filtering
2. Generates a `train.list` file mapping each WAV to its transcript
3. Runs the GPT-SoVITS v2 pipeline (phoneme extraction, BERT features, S2 training) using pretrained models from `/opt/gpt-sovits/repo/GPT_SoVITS/pretrained_models/`
4. Saves custom weights to `/opt/gpt-sovits/custom_weights/`

---

## Deployment Summary

| Method | Target |
|--------|--------|
| Manual/script execution | `filter_pure_sage.py` on `orin-nano` |
| Ansible playbook | `mine-sage-dataset.yml` → `orin-nano` |
| Python venv | `/opt/raphael-tts-dataset/venv/` |
| GPT-SoVITS venv | `/opt/gpt-sovits/venv/bin/python3` |

All processing runs **CPU-only** on the Orin Nano — no GPU is required for the filtering pipeline itself. The fine-tuning step (`run_sage_finetune.py`) sets `_CUDA_VISIBLE_DEVICES=0` and `is_half=False`, indicating it expects GPU acceleration for training but runs in full precision.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 04:14 PM EST.*
