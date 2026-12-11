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

### 1. Duration Gate

Every WAV in `raw/` is opened with Python's `wave` module. Clips shorter than **2.2 s** or longer than **12.0 s** are immediately skipped. This eliminates silence padding and overly long scene recordings.

### 2. Transcription & Character Detection

Surviving clips are transcribed locally using `faster-whisper` (model `small.en`, int8 quantization, CPU inference). The script then applies two regex filters:

- **`SAGE_START_RE`** — matches clips that *begin* with Great Sage signature phrases: `notice`, `answer`, `confirmed`, `understood`, `report`, `warning`, `affirmative`, `negative`, `acquisition`, `analysis`, `announcement`, `unique skill`, `attained`, `deletion of data`, `receiving thought`, `judging from`, `signs of life`, `the magic of`, `the energy has`, `it appears`.
- **`RIMURU_NOISE_RE`** — rejects clips containing casual/human slang: `gonna`, `wanna`, `dude`, `yeah`, `slime`, `baldi`, `shabam`, `heck`, `crap`, etc.

A clip must match `SAGE_START_RE` **and** not match `RIMURU_NOISE_RE` to pass.

### 3. Source Separation (Vocal Isolation)

Passing clips are fed into the `audio_separator` library using the **UVR-MDX-NET-Inst_HQ_3** ONNX model. This AI model splits each WAV into stems; only the `vocals` stem is kept. Non-vocal files are deleted from `isolated/`.

### 4. Audio Post-Processing

Each vocal stem is cleaned via `ffmpeg` with a three-stage audio filter chain:

- `highpass=f=85` — removes sub-bass rumble
- `afftdn=nf=-25` — FFT-based denoise at −25 dB noise floor
- `loudnorm=I=-16:TP=-1.5:LRA=7` — EBU R128 loudness normalization (−16 LUFS integrated, −1.5 dBTP true-peak ceiling)

Output is resampled to **32 kHz mono, 16-bit PCM** and saved as `sage_<original_name>.wav` in `pure_sage/`.

### 5. Manifest Generation

A `pure_sage_manifest.json` is written with metadata for every curated clip: source path, filename, duration, and transcript text.

---

## Advanced Miner: `mine_and_align_sage.py`

This script adds a second, more rigorous filtering layer using **acoustic fingerprinting**:

- **Acoustic fingerprint** — a 50-dimensional vector built from 24 log-mel band means, 24 band standard deviations (×0.5), spectral centroid, and spectral flatness.
- **Cosine similarity gate** — each clip's fingerprint is compared against a centroid built from anchor clips (IDs `0008`, `0009`, `0021`, `0026`, `0038`, `0113`, `0134`, `0161`). Clips below the similarity threshold are rejected.
- **SNR gate** — rejects clips with signal-to-noise ratio below **18 dB**.
- **Reverb gate** — rejects clips with reverb ratio above **0.58**.
- **Cadence gate** — after strict transcription, rejects clips with average confidence below **0.78**, characters-per-second below **10.0**, or fewer than **3 words**.
- **Duration re-check** — clips must be between **1.5 s** and **10.5 s** post-isolation.

Output: `verified_sage_dataset.json` and `sage_train.list` in `train_sage/`.

---

## Deployment & Wiring

| Mechanism | Detail |
|-----------|--------|
| Ansible playbook `mine-sage-dataset.yml` | Copies `mine_and_align_sage.py` to `orin-nano`, runs it via the dataset venv |
| Ansible playbook `inspect-tts-env.yml` | Fetches `filter_pure_sage.py` and `curate_refs.py` from `orin-nano` for inspection |
| Python venv | `/opt/raphael-tts-dataset/venv/bin/python` — isolated environment with all dependencies |
| Downstream consumer | `run_sage_finetune.py` reads from `isolated/` and `train_sage/` to drive GPT-SoVITS training |

**Data flow:**

```
raw/*.wav → duration gate → faster-whisper transcription → regex filter
  → audio_separator (UVR-MDX-NET) → isolated/*(Vocals)*.wav
  → ffmpeg (highpass + denoise + loudnorm) → pure_sage/sage_*.wav
  → manifest JSON → mine_and_align_sage.py (acoustic gates)
  → train_sage/verified_sage_dataset.json → GPT-SoVITS fine-tune
```

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **TTS** | Text-to-Speech | The entire pipeline exists to produce training data for a TTS voice model |
| **WAV** | Waveform Audio File Format | The raw audio container format used throughout the pipeline |
| **ONNX** | Open Neural Network Exchange | Portable model format; the UVR separation model is distributed as `.onnx` |
| **SNR** | Signal-to-Noise Ratio | Acoustic quality gate — clips below 18 dB are rejected as too noisy |
| **RMS** | Root Mean Square | Used in frame energy calculation for SNR and reverb estimation |
| **FFT** | Fast Fourier Transform | Core math behind denoising (`afftdn`) and spectral fingerprinting |
| **EBU R128** | European Broadcasting Union

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 02:55 AM EST.*
