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

Every WAV in `raw/` is opened with Python's `wave` module. Clips shorter than **2.2 s** or longer than **12.0 s** are immediately skipped. This eliminates silence padding and overly long multi-sentence recordings that would confuse downstream alignment.

### 2. Speech-to-Text Transcription

Surviving clips are transcribed using `faster-whisper` (model `small.en`, CPU, int8 quantization) with word-level timestamps and VAD filtering enabled. The function `transcribe_words()` returns both the full transcript string and a list of `{word, start, end}` dicts.

### 3. Character Authenticity Filter

Two regex gates decide whether a clip is "pure Great Sage":

- **`SAGE_START_RE`** — The transcript must *begin* with a canonical Great Sage phrase: `notice`, `answer`, `confirmed`, `understood`, `report`, `warning`, `affirmative`, `negative`, `unique skill`, `extra skill`, `skills`, `attained`, `creating`, `deletion of data`, `receiving thought`, `judging from`, `signs of life`, `the magic of`, `the energy has`, `it appears`, and others.
- **`RIMURU_NOISE_RE`** — The transcript must *not* contain casual/Rimuru-style filler: `gonna`, `wanna`, `dude`, `yeah`, `heck`, `crap`, `slime`, `baldi`, `shabam`, `uh-huh`, and similar colloquialisms.

Only clips that pass **both** gates are kept.

### 4. AI Source Separation

Matched clips are fed to `audio_separator` using the **UVR-MDX-NET-Inst_HQ_3** ONNX model. This AI model splits each WAV into instrumental and vocal stems. The script keeps only the file whose name contains `vocals` and deletes the instrumental output.

### 5. Audio Post-Processing (ffmpeg)

Each isolated vocal stem is cleaned with a single `ffmpeg` pass:

- **Highpass filter** at 85 Hz — removes rumble and low-frequency noise
- **FFT denoise** (`afftdn=nf=-25`) — suppresses broadband background hiss
- **Loudness normalization** (`loudnorm=I=-16:TP=-1.5:LRA=7`) — EBU R128 compliant loudness targeting −16 LUFS
- **Resample** to 32 kHz, mono, 16-bit PCM

Output files are written to `pure_sage/` with a `sage_` prefix.

### 6. Manifest Generation

A `pure_sage_manifest.json` is written containing every curated clip's source path, filename, duration, transcript, and cleaned file path.

---

## Acoustic Fingerprinting & Alignment (`mine_and_align_sage.py`)

This companion script performs deeper quality analysis:

- **Acoustic fingerprinting** — Computes a 50-dimensional vector per clip from 24 log-mel band means, band standard deviations, spectral centroid, and spectral flatness. Also extracts SNR (dB) and reverb ratio metrics.
- **Anchor matching** — Uses cosine similarity against 8 known Great Sage anchor clips (`0008`, `0009`, `0021`, `0026`, `0038`, `0113`, `0134`, `0161`) to verify character consistency.
- **Cadence normalization** — `normalize_sage_cadence()` standardizes punctuation (e.g., `Notice.` → `Notice,`) and ensures terminal punctuation.
- **Output** — Writes `verified_sage_dataset.json` and `sage_train.list` to `train_sage/` for GPT-SoVITS consumption.

---

## Deployment

The pipeline is deployed to `orin-nano` via the Ansible playbook **`mine-sage-dataset.yml`**, which:

1. Copies `mine_and_align_sage.py` to `/opt/raphael-tts-dataset/`
2. Executes it using the dataset venv (`/opt/raphael-tts-dataset/venv/bin/python`)
3. Prints the mining summary from stdout

The main filter (`filter_pure_sage.py`) and fine-tuning script (`run_sage_finetune.py`) are run manually or orchestrated separately. The fine-tuning script consumes isolated vocal stems from `isolated/`, applies a highpass at 80 Hz, resamples to 32 kHz mono, and drives the full GPT-SoVITS v2 training pipeline (phoneme extraction → BERT features → S2G/S2D/S1 model training).

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 10:01 AM EST.*
