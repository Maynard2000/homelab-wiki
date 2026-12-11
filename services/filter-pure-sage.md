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

Surviving clips are transcribed locally using `faster-whisper` (model `small.en`, int8 quantization, CPU). The transcript is tested against two regexes:

- **`SAGE_START_RE`** — matches Great Sage's signature opening words: *notice, answer, confirmed, understood, report, warning, affirmative, negative, request confirmed, acquisition, analysis, announcement, unique skill, extra skill, skills, attained, creating, deletion of data, receiving thought, judging from, signs of life, the magic of, the energy has, it appears*.
- **`RIMURU_NOISE_RE`** — rejects clips containing Rimuru's casual speech patterns: *gonna, wanna, dude, yeah, hey, whoa, awesome, freaking, slime, baldi, p-ha, shabam*, etc.

A clip passes only if it **matches** `SAGE_START_RE` **and does not match** `RIMURU_NOISE_RE`.

### 3. AI Source Separation

Passing clips are fed to `audio_separator` using the **UVR-MDX-NET-Inst_HQ_3** ONNX model. This AI model splits each WAV into stems (vocals, accompaniment, etc.). Only the vocal stem is kept; everything else is deleted.

### 4. Audio Post-Processing (ffmpeg)

Each vocal stem is cleaned with a single `ffmpeg` pass:

- **Highpass at 85 Hz** — removes rumble and low-frequency noise.
- **FFT denoise (`afftdn=nf=-25`)** — spectral noise reduction.
- **Loudness normalization (`loudnorm=I=-16:TP=-1.5:LRA=7`)** — EBU R128 loudness targeting −16 LUFS with a −1.5 dB true-peak ceiling.
- **Resample to 32 kHz, mono, 16-bit PCM** — standard format for GPT-SoVITS training.

Output files are written to `pure_sage/` with a `sage_` prefix, and a `pure_sage_manifest.json` is generated with metadata (filename, duration, transcript).

---

## Advanced Mining: `mine_and_align_sage.py`

This script adds a **second, stricter pass** beyond the basic filter. It computes an **acoustic fingerprint** for each clip using numpy:

- **Frame-level RMS** (25 ms frames, 10 ms hop) → SNR estimate and reverb ratio.
- **Log-mel spectral bands** (24 bands) → mean and std vectors.
- **Spectral centroid and flatness** → timbral signature.

The fingerprint vector is compared via **cosine similarity** against a centroid built from **anchor clips** (IDs `0008, 0009, 0021, 0026, 0038, 0113, 0134, 0161`—known Great Sage lines). Additional rejection gates:

| Gate | Threshold | Rejects |
|------|-----------|---------|
| Duration | 1.5–10.5 s | Too short/long |
| Cosine similarity | ≥ sim_gate | Wrong voice timbre |
| SNR | ≥ 18 dB | Noisy recordings |
| Reverb ratio | ≤ 0.58 | Room echo |
| Whisper confidence | ≥ 0.78 | Unclear speech |
| Characters per second | ≥ 10.0 | Too slow / wrong cadence |
| Word count | ≥ 3 | Fragmentary clips |

Clips that pass all gates are transcribed, cadence-normalized (e.g., "Notice." → "Notice,"), and written to `train_sage/` with a `verified_sage_dataset.json` manifest and a `sage_train.list` file for GPT-SoVITS.

---

## Deployment via Ansible

Two playbooks manage this pipeline on `orin-nano`:

- **`mine-sage-dataset.yml`** — copies `mine_and_align_sage.py` to the dataset root and executes it using the dataset's virtualenv (`/opt/raphael-tts-dataset/venv/bin/python`). Outputs the mining summary to stdout.
- **`inspect-tts-env.yml`** — fetches `curate_refs.py` and `filter_pure_sage.py` from `orin-nano` to a local `/tmp/` directory for inspection and review.

Both playbooks target `hosts: orin-nano` with `gather_facts: false` for speed.

---

## Data Flow Summary

```
raw/*.wav
  → Duration gate (2.2–12.0 s)
  → faster-whisper STT
  → Regex filter (SAGE_START_RE ✓, RIMURU_NOISE_RE ✗)
  → UVR-MDX-NET source separation → vocal stem
  → ffmpeg cleanup (highpass, denoise, loudnorm, 32 kHz mono)
  → pure_sage/sage_*.wav + manifest.json
  → [Optional] mine_and_align_sage.py acoustic gating
  → train_sage/verified_sage_dataset.json + sage_train.list
  → run_sage_finetune.py → GPT-SoVITS fine-tuning
```

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **TTS** | Text-to-Speech | The entire pipeline exists to produce training data for a TTS voice model. |
| **STT** | Speech-to-Text | `faster-whisper` transcribes raw audio so regex filters can inspect

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 10:24 AM EST.*
