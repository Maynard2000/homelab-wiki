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

### 2. Speech-to-Text Transcription

Surviving clips are transcribed locally using `faster-whisper` (`small.en` model, `int8` quantization, CPU-only). The model runs with `word_timestamps=True` and `vad_filter=True`, producing both a full text string and a per-word timing list.

### 3. Character Authenticity Filter

Two regex gates decide whether a clip belongs to the Great Sage:

- **`SAGE_START_RE`** — the transcript must *begin* with a known Great Sage utterance pattern (e.g., `notice`, `answer`, `confirmed`, `understood`, `report`, `warning`, `affirmative`, `unique skill`, `skills`, `attained`, `creating`, `deletion of data`, `receiving thought`, `judging from`, `signs of life`, `the magic of`, `the energy has`, `it appears`).
- **`RIMURU_NOISE_RE`** — the transcript must *not* contain any casual/Rimuru-era filler words (e.g., `gonna`, `wanna`, `dude`, `yeah`, `slime`, `baldi`, `shabam`, `uh-huh`).

Only clips that pass **both** gates are kept.

### 4. AI Source Separation

Matched clips are fed into `audio_separator` using the **UVR-MDX-NET-Inst_HQ_3** ONNX model. This extracts the vocal stem from the mixed audio. Non-vocal output files are deleted; only the vocal stem is retained in `isolated/`.

### 5. Audio Post-Processing (ffmpeg)

Each vocal stem is cleaned with a single `ffmpeg` pass:

- **Highpass filter** at 85 Hz (removes rumble)
- **FFT denoise** (`afftdn=nf=-25`)
- **Loudness normalization** (`loudnorm=I=-16:TP=-1.5:LRA=7`)
- Resampled to **32 kHz mono**, PCM 16-bit LE

Output is written to `pure_sage/` as `sage_<original_name>.wav`.

### 6. Manifest Generation

A `pure_sage_manifest.json` is written to `pure_sage/` containing each clip's raw path, filename, duration, transcript, and clean file path.

---

## Acoustic Fingerprinting & Alignment (`mine_and_align_sage.py`)

This companion script performs deeper quality analysis:

- **Acoustic fingerprinting** — computes a 50-dimensional vector per clip from 24 log-spectral band means, band standard deviations, spectral centroid, and spectral flatness. Also extracts SNR (dB) and reverb ratio.
- **Anchor matching** — compares fingerprints against a known set of anchor clip IDs (`0008`, `0009`, `0021`, `0026`, `0038`, `0113`, `0134`, `0161`) using cosine similarity.
- **Cadence normalization** — rewrites transcripts to standardize punctuation (e.g., `Notice.` → `Notice,`).
- **Output** — writes `verified_sage_dataset.json` and `sage_train.list` into `train_sage/`.

Deployed via the **`mine-sage-dataset.yml`** Ansible playbook, which copies the script to `orin-nano` and executes it using the dataset venv at `/opt/raphael-tts-dataset/venv/bin/python`.

---

## Downstream: GPT-SoVITS Fine-Tuning

`run_sage_finetune.py` consumes the isolated vocal stems and runs a 5-step GPT-SoVITS v2 fine-tuning pipeline:

1. Extract phonemes & BERT features
2. Train S2 semantic model
3. Train S2 acoustic model
4. Train S1 BERT model
5. Export final weights to `/opt/gpt-sovits/custom_weights/`

Pretrained models used: `gsv-v2final-pretrained` (S2G, S2D, S1 BERT), `chinese-roberta-wwm-ext-large`, and `chinese-hubert-base`.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 03:35 PM EST.*
