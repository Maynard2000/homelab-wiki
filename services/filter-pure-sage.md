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

### 2. Speech-to-Text & Character Regex

Surviving clips are transcribed locally using `faster-whisper` (`small.en` model, `int8` quantization, CPU-only). The transcript is then tested against two compiled regexes:

- **`SAGE_START_RE`** — matches clips that *begin* with Great Sage's signature vocabulary: `notice`, `answer`, `confirmed`, `understood`, `report`, `warning`, `affirmative`, `negative`, `unique skill`, `extra skill`, `attained`, `deletion of data`, `receiving thought`, `judging from`, `signs of life`, `the magic of`, `the energy has`, `it appears`.
- **`RIMURU_NOISE_RE`** — rejects clips containing casual/human filler words: `gonna`, `wanna`, `dude`, `yeah`, `slime`, `shabam`, `heck`, `crap`, and similar. If a clip matches SAGE vocabulary *and* contains zero Rimuru noise words, it is flagged as a **pure hit**.

### 3. AI Source Separation

Pure hits are fed into `audio_separator` using the **UVR-MDX-NET-Inst_HQ_3** ONNX model. This separates the vocal stem from background music/SFX. The script picks the file containing `"vocals"` in its name and deletes the instrumental stem.

### 4. Audio Post-Processing (`ffmpeg`)

Each isolated vocal stem is cleaned via a single `ffmpeg` pass:

- **Highpass filter** at 85 Hz (removes rumble)
- **FFT denoise** (`afftdn=nf=-25`)
- **Loudness normalization** to −16 LUFS, true-peak −1.5 dB, LRA 7
- Resampled to **32 kHz mono**, 16-bit PCM

Output is written to `pure_sage/` as `sage_<original_name>.wav`, and a `pure_sage_manifest.json` is generated with metadata (duration, transcript, file path).

---

## Advanced Mining: `mine_and_align_sage.py`

This script adds a second, stricter layer of curation using **acoustic fingerprinting** and **cadence validation**:

1. **Acoustic fingerprint** — computes a 50-dimensional vector from log-mel band means, band standard deviations, spectral centroid, and spectral flatness across 25 ms frames with 10 ms hop.
2. **Cosine similarity gate** — compares each clip's fingerprint against a centroid built from **anchor clips** (IDs `0008`, `0009`, `0021`, `0026`, `0038`, `0113`, `0134`, `0161`). Non-anchor clips below the similarity threshold are rejected.
3. **SNR & reverb gate** — rejects clips with SNR below **18 dB** or reverb ratio above **0.58**.
4. **Cadence validation** — transcribes with `faster-whisper`, normalizes punctuation to Great Sage's comma-separated declarative style, then checks: average confidence ≥ 0.78, characters-per-second ≥ 10.0, and at least 3 words.

Clips passing all gates are written to `train_sage/` with a `verified_sage_dataset.json` manifest and a `sage_train.list` file for GPT-SoVITS.

---

## Deployment via Ansible

Two playbooks manage this pipeline on `orin-nano`:

| Playbook | Action |
|----------|--------|
| `mine-sage-dataset.yml` | Copies `mine_and_align_sage.py` to `orin-nano`, executes it via the dataset venv, and prints the mining summary |
| `inspect-tts-env.yml` | Fetches `curate_refs.py` and `filter_pure_sage.py` from `orin-nano` to `/tmp/orin-tts-inspect/` for local review |

The dataset venv lives at `/opt/raphael-tts-dataset/venv/bin/python` and contains all dependencies (`faster-whisper`, `audio_separator`, `numpy`).

---

## Data Flow Summary

```
raw/*.wav
  → duration gate (2.2–12.0 s)
  → faster-whisper STT
  → regex filter (SAGE ✓ / Rimuru ✗)
  → UVR source separation → isolated/
  → ffmpeg clean → pure_sage/
  → acoustic fingerprint + cadence validation → train_sage/
  → run_sage_finetune.py → GPT-SoVITS fine-tune
```

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **TTS** | Text-to-Speech | The end goal: training a voice model that speaks as Great Sage |
| **STT** | Speech-to-Text | `faster-whisper` transcribes clips so regex can match character vocabulary |
| **WAV** | Waveform Audio File | Lossless audio container used throughout the pipeline |
| **ONNX** | Open Neural Network Exchange | Portable model format for the UVR separation model |
| **UVR** | Universal Voice Remover | AI-based source separation tool family (MDX-NET variant used here) |
| **SNR** | Signal-to-Noise Ratio | Measures audio clarity; clips below 18 dB are rejected |
| **LUFS** | Loudness Units relative to Full Scale | Standard for perceived loudness; normalized to −16 LUFS |
| **LRA** | Loudness Range | Controls dynamic variation; capped at 7 for consistent training |
|

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 06:40 AM EST.*
