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

Every WAV in `raw/` is opened with Python's `wave` module. Clips shorter than **2.2 s** or longer than **12.0 s** are skipped immediately.

### 2. Character Detection (Text Filter)

Accepted clips are transcribed locally using `faster-whisper` (model `small.en`, CPU, int8 quantization, VAD filter enabled). The transcript is then tested against two regex gates:

- **`SAGE_START_RE`** — the text must *begin* with a Great Sage signature phrase (e.g., "Notice", "Answer", "Confirmed", "Understood", "Report", "Warning", "Affirmative", "Negative", "Announcement", "Unique skill", "Skills", "Acquisition", "Analysis", etc.).
- **`RIMURU_NOISE_RE`** — the text must *not* contain any Rimuru-era casual slang (e.g., "gonna", "dude", "heck", "slime", "awesome", "freaking", "uh-huh").

Only clips that pass both gates are kept as "pure hits."

### 3. Source Separation

Each pure hit is fed into `audio_separator` using the **UVR-MDX-NET-Inst_HQ_3** ONNX model. This AI model splits the clip into vocal and instrumental stems. Only the vocal stem is retained; instrumental files are deleted.

### 4. Audio Normalization (ffmpeg)

The isolated vocal stem is post-processed with a single `ffmpeg` pass:

- **Highpass filter** at 85 Hz (removes rumble)
- **FFT denoise** (`afftdn=nf=-25`)
- **Loudness normalization** to −16 LUFS, true-peak −1.5 dB, LRA 7
- **Resample** to 32 kHz, mono, 16-bit PCM

Output is written to `pure_sage/` as `sage_<original_name>.wav`.

### 5. Manifest Generation

A `pure_sage_manifest.json` is written to `pure_sage/`, containing each clip's raw path, filename, duration, transcript, and clean file path.

---

## Acoustic Fingerprinting & Alignment (`mine_and_align_sage.py`)

This companion script performs deeper quality analysis:

- **Acoustic fingerprinting**: computes a 50-dimensional vector per clip from 24 log-mel band means, band standard deviations, spectral centroid, and spectral flatness. Also extracts SNR (dB) and reverb ratio.
- **Anchor matching**: compares fingerprints against 8 known-good anchor clip IDs (`0008`, `0009`, `0021`, `0026`, `0038`, `0113`, `0134`, `0161`) using cosine similarity.
- **Cadence normalization**: rewrites transcripts to Great Sage punctuation style (e.g., "Notice." → "Notice, ").
- **Output**: writes `verified_sage_dataset.json` and `sage_train.list` to `train_sage/`.

Deployed via the `mine-sage-dataset.yml` Ansible playbook, which copies the script to `orin-nano` and executes it using the dataset venv at `/opt/raphael-tts-dataset/venv/bin/python`.

---

## Downstream: GPT-SoVITS Fine-Tuning

`run_sage_finetune.py` consumes the isolated vocal stems from `isolated/`, applies a final highpass at 80 Hz, resamples to 32 kHz mono, and writes a `train.list` for GPT-SoVITS. It orchestrates a 5-step training pipeline (phoneme extraction, BERT features, S2 training, S1 training, inference) using pretrained models from `/opt/gpt-sovits/repo/GPT_SoVITS/pretrained_models/`.

---

## Data Flow Summary

```
raw/*.wav
  → Duration gate (2.2–12.0 s)
  → Whisper transcription
  → Regex character filter
  → UVR source separation → isolated/ (vocals only)
  → ffmpeg normalize → pure_sage/
  → mine_and_align_sage.py → train_sage/
  → run_sage_finetune.py → GPT-SoVITS weights

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 07:24 PM EST.*
