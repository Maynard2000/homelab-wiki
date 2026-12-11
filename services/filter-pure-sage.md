# Pure SAGE Filter

## Overview

The **Pure SAGE Filter** is a Python pipeline that automatically identifies, isolates, and cleans voice clips belonging to the "Great Sage" character from a raw audio dataset. It sits at the front of a TTS (text-to-speech) training workflow: raw WAV recordings are scanned, filtered for character authenticity, stripped of background music, and normalized into clean, training-ready vocal samples. The output feeds directly into a GPT-SoVITS fine-tuning pipeline (`run_sage_finetune.py`) to produce a voice model that speaks exclusively in the Great Sage's cadence.

---

## What Is Installed and Configured

| Component | Purpose |
|-----------|---------|
| `filter_pure_sage.py` | Main filter script (regex + source separation) |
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

### 1. Duration Gate (`filter_pure_sage.py`)

Every WAV in `raw/` is opened with Python's `wave` module. Clips shorter than **2.2 s** or longer than **12.0 s** are skipped immediately—Great Sage lines are short declarative statements, not monologues.

### 2. Speech-to-Text & Regex Filter

Surviving clips are transcribed locally using `faster-whisper` (model `small.en`, int8 quantization, CPU). The transcript is then tested against two regex patterns:

- **`SAGE_START_RE`** — matches Great Sage's signature opening words: *notice, answer, confirmed, understood, report, warning, affirmative, negative, request confirmed, acquisition, analysis, announcement, unique skill, extra skill, skills, attained, creating, deletion of data, receiving thought, judging from, signs of life, the magic of, the energy has, it appears*.
- **`RIMURU_NOISE_RE`** — rejects clips containing casual/human filler words: *gonna, wanna, dude, yeah, hey, awesome, slime, baldi, p-ha, shabam*, etc.

A clip passes only if it **matches** `SAGE_START_RE` **and does not match** `RIMURU_NOISE_RE`.

### 3. AI Source Separation

Passing clips are fed to `audio_separator` using the **UVR-MDX-NET-Inst_HQ_3** ONNX model. This AI model splits each WAV into stems (vocals, accompaniment, etc.). Only the vocal stem is kept; everything else is deleted.

### 4. Audio Post-Processing (`ffmpeg`)

Each vocal stem is cleaned in a single `ffmpeg` pass:

- **Highpass filter** at 85 Hz — removes rumble and low-frequency noise.
- **FFT denoise** (`afftdn=nf=-25`) — spectral noise reduction.
- **Loudness normalization** (`loudnorm=I=-16:TP=-1.5:LRA=7`) — EBU R128 loudness targeting −16 LUFS.
- **Resample** to 32 kHz, mono, 16-bit PCM.

Output is written to `pure_sage/` as `sage_<original_name>.wav`, and a `pure_sage_manifest.json` is generated with metadata (file path, duration, transcript).

---

## Advanced Mining: `mine_and_align_sage.py`

This script adds a second, stricter quality layer on top of the basic filter. It is deployed via the Ansible playbook `mine-sage-dataset.yml` and runs on `orin-nano`.

### Acoustic Fingerprinting

For each isolated vocal clip, the script computes a **50-dimensional acoustic fingerprint** using numpy:

- **Frame-level RMS** (25 ms frames, 10 ms hop) → **SNR estimate** (85th percentile / 12th percentile ratio in dB).
- **Reverb ratio** (median RMS / 85th-percentile RMS) — high values indicate excessive room reverb.
- **Log-mel spectral bands** (24 bands) → mean and standard deviation vectors.
- **Spectral centroid** and **spectral flatness** — timbral characteristics.

The fingerprint vector is L2-normalized for cosine similarity comparison.

### Quality Gates

| Gate | Threshold | Purpose |
|-------|-----------|---------|
| Duration | 1.5–10.5 s | Tighter than basic filter |
| Cosine similarity | ≥ `sim_gate` vs. centroid | Matches Great Sage timbre |
| SNR | ≥ 18 dB | Rejects noisy recordings |
| Reverb ratio | ≤ 0.58 | Rejects echo-heavy clips |
| Whisper confidence | ≥ 0.78 | Ensures clear speech |
| Characters per second | ≥ 10.0 | Rejects overly slow clips |
| Word count | ≥ 3 | Rejects fragments |

Anchor clips (IDs `0008`, `0009`, `0021`, `0026`, `0038`, `0113`, `0134`, `0161`) bypass similarity, SNR, reverb, and cadence gates—they are ground-truth references.

### Cadence Normalization

Passing transcripts are normalized: leading keywords like "Notice." become "Notice," (comma instead of period), and trailing punctuation is enforced. This ensures consistent training text.

Output: `verified_sage_dataset.json` and `sage_train.list` in `train_sage/`.

---

## Deployment & Wiring

- **`filter_pure_sage.py`** is fetched from `orin-nano` via the `inspect-tts-env.yml` Ansible playbook for inspection.
- **`mine_and_align_sage.py`** is copied to `orin-nano` and executed via `mine-sage-dataset.yml` using the dataset venv at `/opt/raphael-tts-dataset/venv/bin/python`.
- **`run_sage_finetune.py`** consumes the isolated vocals from `isolated/`, applies a highpass at 80 Hz, resamples to 32 kHz mono, and feeds them into GPT-SoVITS v2 fine-tuning (5-step pipeline: phoneme extraction → BERT features → S2G training → S2D training → inference).

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **TTS** | Text-to-Speech | The entire pipeline exists to produce training data for a TTS voice model. |
| **WAV** | Waveform Audio File Format | The raw audio container format used throughout the pipeline. |
| **ONNX** | Open Neural Network Exchange | Portable model format; the UVR separation model is distributed as an `.onnx` file. |
| **SNR** | Signal-to-Noise Ratio | Measures how much speech dominates over background noise; gated at

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 05:58 PM EST.*
