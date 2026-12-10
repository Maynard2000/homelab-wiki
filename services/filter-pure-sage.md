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

Every WAV in `raw/` is opened with Python's `wave` module. Clips shorter than **2.2 s** or longer than **12.0 s** are skipped immediately. This eliminates unusably short blips and overly long segments that would confuse downstream alignment.

### 2. Speech-to-Text Transcription

Surviving clips are transcribed locally using **faster-whisper** (`small.en` model, int8 quantization, CPU-only). The model runs with `word_timestamps=True` and `vad_filter=True`, returning both the full text and per-word timing data. No cloud API is involved.

### 3. Character Authenticity Filter

Two regex gates decide whether a clip belongs to the Great Sage:

- **`SAGE_START_RE`** — the transcript must begin with one of the Great Sage's signature phrases: *notice, answer, confirmed, understood, report, warning, affirmative, negative, request confirmed, acquisition, analysis, announcement, unique skill, extra skill, skills, attained, creating, deletion of data, receiving thought, judging from, signs of life, the magic of, the energy has, it appears*.
- **`RIMURU_NOISE_RE`** — the transcript must **not** contain casual/Rimuru-style filler words: *gonna, wanna, dude, yeah, hey, whoa, awesome, slime, baldi, shabam*, etc.

Only clips that pass **both** gates are promoted to the isolation stage.

### 4. AI Source Separation

Matched clips are fed into `audio_separator` using the **UVR-MDX-NET-Inst_HQ_3** ONNX model. This separates each clip into vocal and instrumental stems. The vocal stem is kept; instrumental stems are deleted.

### 5. Audio Normalization (ffmpeg)

Each vocal stem is post-processed with a single ffmpeg command:

- **Highpass filter** at 85 Hz (removes rumble)
- **FFT denoise** (`afftdn=nf=-25`)
- **Loudness normalization** to −16 LUFS, true-peak −1.5 dB, LRA 7
- Output: **32 kHz, mono, 16-bit PCM WAV**

The cleaned file is written to `pure_sage/` as `sage_<original_name>.wav`.

### 6. Manifest Generation

A `pure_sage_manifest.json` is written to `pure_sage/`, containing each clip's raw path, filename, duration, transcript, and cleaned file path.

---

## Acoustic Fingerprinting & Alignment (`mine_and_align_sage.py`)

This companion script performs deeper quality analysis:

- **Acoustic fingerprinting**: computes a 50-dimensional vector per clip from 24 log-mel band means, band standard deviations, spectral centroid, and spectral flatness. Also extracts SNR (dB) and reverb ratio.
- **Anchor matching**: compares fingerprints against a set of known-good anchor clips (IDs `0008`, `0009`, `0021`, `0026`, `0038`, `0113`, `0134`, `0161`) using cosine similarity.
- **Cadence normalization**: rewrites transcripts to match the Great Sage's formal punctuation style (e.g., "Notice." → "Notice, ").
- **Output**: writes `verified_sage_dataset.json` and `sage_train.list` to `train_sage/`.

This script is deployed and executed via the **`mine-sage-dataset.yml`** Ansible playbook, which copies the script to `orin-nano` and runs it inside the dataset venv (`/opt/raphael-tts-dataset/venv/bin/python`).

---

## Fine-Tuning Pipeline (`run_sage_finetune.py`)

The final stage consumes isolated vocal stems and trains a GPT-SoVITS v2 model:

1. **Clip preparation**: selected clips from `isolated/` are highpassed (80 Hz), resampled to 32 kHz mono, and written to `train_sage/wavs/`.
2. **Training list**: a pipe-delimited `train.list` maps each WAV to its transcript text.
3. **GPT-SoVITS training**: runs through 5 stages using pretrained models (`s2G2333k.pth`, `s2D2333k.pth`, `s1bert25hz` checkpoint, Chinese RoBERTa, Chinese HuBERT) from `/opt/gpt-sovits/repo/GPT_SoVITS/pretrained_models/`.
4. **Output weights**: saved to `/opt/gpt-sovits/custom_weights/`.

---

## Deployment & Wiring

| Layer | Detail |
|-------|--------|
| Host | `orin-nano` |
| Python venv | `/opt/raphael-tts-dataset/venv/` |
| Ansible playbook | `mine-sage-dataset.yml` (deploys + runs miner) |
| Harvester playbook | `deploy_raphael_harvester.yml` (sources.txt + harvest script) |
| Execution | Manual or playbook-driven; no systemd timer |

The pipeline is **batch-oriented**: run the filter, inspect the manifest, run the miner for quality verification, then kick off fine-tuning. No daemons or continuous loops are involved.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 11:40 PM EST.*
