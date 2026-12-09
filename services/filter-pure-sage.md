# Pure SAGE Filter

## Overview

The **Pure SAGE Filter** is a Python pipeline (`filter_pure_sage.py`) that automatically identifies, isolates, and cleans voice clips belonging to the "Great Sage" character from a raw audio dataset. It sits at the front of a TTS (text-to-speech) training workflow: raw WAV recordings are scanned, filtered for character authenticity, stripped of background music, and normalized into clean, training-ready vocal samples. The output feeds directly into a GPT-SoVITS fine-tuning pipeline (`run_sage_finetune.py`) to produce a voice model that speaks exclusively in the Great Sage's cadence.

---

## What Is Installed and Configured

| Component | Purpose |
|-----------|---------|
| `filter_pure_sage.py` | Main filter script, lives in the homelab IaC repo |
| `mine_and_align_sage.py` | Acoustic fingerprinting & strict alignment miner |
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

Every WAV in `raw/` is opened with Python's `wave` module. Clips shorter than **2.2 seconds** or longer than **12.0 seconds** are skipped immediately—these bounds match typical Great Sage utterance lengths and eliminate noise or long monologues from other characters.

### 2. Character Detection (Regex Gate)

Transcribed text is checked against two regex patterns:

- **`SAGE_START_RE`** — matches canonical Great Sage opening words: *notice, answer, confirmed, understood, report, warning, affirmative, negative, request confirmed, acquisition, analysis, announcement, unique skill, extra skill, skills, attained, creating, deletion of data, receiving thought, judging from, signs of life, the magic of, the energy has, it appears*.
- **`RIMURU_NOISE_RE`** — rejects clips containing casual/other-character language: *gonna, wanna, dude, yeah, hey, whoa, awesome, slime, baldi, uh-huh*, etc.

A clip passes only if it **matches** `SAGE_START_RE` **and does not match** `RIMURU_NOISE_RE`.

### 3. Source Separation

Passing clips are fed to `audio_separator` using the **UVR-MDX-NET-Inst_HQ_3** ONNX model. This AI model splits each WAV into instrumental and vocal stems. Only the vocal stem is kept; instrumental files are deleted.

### 4. Audio Normalization (ffmpeg)

Each vocal stem is processed through a single ffmpeg command:

- **`highpass=f=85`** — removes low-frequency rumble
- **`afftdn=nf=-25`** — FFT-based denoising
- **`loudnorm=I=-16:TP=-1.5:LRA=7`** — EBU R128 loudness normalization
- Output: **32 kHz, mono, 16-bit PCM WAV**

Cleaned files are saved as `sage_<original_name>.wav` in `pure_sage/`.

### 5. Manifest Generation

A `pure_sage_manifest.json` is written containing each clip's path, duration, and transcript.

---

## Acoustic Fingerprinting & Alignment (`mine_and_align_sage.py`)

This companion script adds a **strict alignment** layer using acoustic fingerprints:

- **SNR estimation** — percentile-based frame RMS ratio (85th vs 12th percentile)
- **Reverb ratio** — median-to-peak RMS ratio
- **Spectral fingerprint** — 24-band log-mel means + stds, spectral centroid, and flatness, L2-normalized into a 50-dim vector
- **Cosine similarity** — compares candidate clips against 8 known anchor clips (`0008`, `0009`, `0021`, `0026`, `0038`, `0113`, `0134`, `0161`)

Only clips exceeding the similarity threshold are written to `verified_sage_dataset.json` and `sage_train.list`.

---

## Deployment

The pipeline is deployed via the **`mine-sage-dataset.yml`** Ansible playbook targeting `orin-nano`:

1. Copies `mine_and_align_sage.py` to `/opt/raphael-tts-dataset/`
2. Executes it using the dataset venv (`/opt/raphael-tts-dataset/venv/bin/python`)
3. Prints the mining summary to stdout

The fine-tuning script (`run_sage_finetune.py`) runs separately on `orin-nano`, pulling isolated vocals from `isolated/`, applying highpass filtering, and feeding the GPT-SoVITS training pipeline with pretrained v2 models (s2G, s2D, BERT, HuBERT).

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 03:48 AM EST.*
