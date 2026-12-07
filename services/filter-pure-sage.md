# Pure SAGE Filter

## Overview

The **Pure SAGE Filter** is a Python pipeline (`filter_pure_sage.py`) that automatically identifies, isolates, and cleans voice clips belonging to the "Great Sage" character from a raw audio dataset. It sits at the front of a TTS (text-to-speech) training workflow: raw WAV recordings are scanned, filtered for character authenticity, stripped of background music, and normalized into clean, training-ready vocal samples. The output feeds directly into a GPT-SoVITS fine-tuning pipeline to produce a voice model that speaks exclusively in the Great Sage's cadence.

---

## What Is Installed and Configured

| Component | Purpose |
|-----------|---------|
| `filter_pure_sage.py` | Main filter script, lives in the homelab IaC repo |
| `faster-whisper` (small.en, int8) | Local speech-to-text transcription with word timestamps |
| `audio_separator` + `UVR-MDX-NET-Inst_HQ_3.onnx` | AI source separation to extract vocals from mixed audio |
| `ffmpeg` | Audio post-processing (highpass, denoise, loudness normalization) |
| `numpy` | Numerical operations for audio duration calculations |

**Key directories on the target host (orin-nano):**

| Path | Role |
|------|------|
| `/opt/raphael-tts-dataset/raw/` | Input: raw WAV clips (mixed audio, any character) |
| `/opt/raphael-tts-dataset/isolated/` | Intermediate: vocal stems after source separation |
| `/opt/raphael-tts-dataset/pure_sage/` | Output: cleaned, normalized Great Sage clips + manifest |

---

## How Each Stage Works

### 1. Duration Gate

Every WAV in `raw/` is opened with Python's `wave` module. Clips shorter than **2.2 seconds** or longer than **12.0 seconds** are skipped immediately—these bounds match typical Great Sage utterance lengths and eliminate noise or long monologues from other characters.

### 2. Transcription & Character Matching

Surviving clips are transcribed using **faster-whisper** (`small.en` model, CPU, int8 quantization) with VAD filtering and word-level timestamps enabled. The resulting text is tested against two regex patterns:

- **`SAGE_START_RE`** — The transcript must *begin* with a phrase characteristic of Great Sage (e.g., "Notice", "Answer", "Confirmed", "Analysis", "Skills", "It appears"). This ensures only in-character lines pass.
- **`RIMURU_NOISE_RE`** — The transcript must *not* contain casual/human filler words ("gonna", "dude", "heck", "slime", "baldi", etc.) that would indicate Rimuru or another character bleeding through.

Clips that pass both checks are added to the `pure_hits` list with their metadata (filename, duration, transcript).

### 3. Vocal Isolation

The `audio_separator` library loads the **UVR-MDX-NET-Inst_HQ_3** ONNX model and runs source separation on each matched clip. The model outputs multiple stems (vocals, accompaniment, etc.). The script keeps only the file with "vocals" in its name and deletes the rest from the `isolated/` directory.

### 4. Audio Normalization via ffmpeg

Each isolated vocal stem is processed through a single ffmpeg invocation:

```
highpass=f=85, afftdn=nf=-25, loudnorm=I=-16:TP=-1.5:LRA=7
```

| Filter | Effect |
|--------|--------|
| `highpass=f=85` | Removes rumble and low-frequency noise below 85 Hz |
| `afftdn=nf=-25` | FFT-based denoising at −25 dB noise floor |
| `loudnorm=I=-16:TP=-1.5:LRA=7` | EBU R128 loudness normalization to −16 LUFS, true peak −1.5 dB, loudness range 7 LU |

Output format: **32 kHz, mono, 16-bit PCM WAV** — the standard input format for GPT-SoVITS training.

Final files are written to `pure_sage/` with a `sage_` prefix (e.g., `sage_0008.wav`).

### 5. Manifest Generation

A JSON manifest (`pure_sage_manifest.json`) is written containing an array of objects, each with:

- `raw` — original file path
- `name` — original filename
- `duration` — clip length in seconds
- `transcript` — full transcribed text
- `clean_file` — path to the normalized output WAV

This manifest serves as the ground-truth index for downstream training scripts.

---

## Deployment and Wiring

The script is deployed to the **orin-nano** host via Ansible. The companion playbook `mine-sage-dataset.yml` copies the mining/alignment script and executes it inside a dedicated Python virtualenv at `/opt/raphael-tts-dataset/venv/`. The filter script itself is run manually or as part of the broader dataset pipeline.

**Data flow:**

```
raw/*.wav
  → duration gate (2.2–12.0s)
  → faster-whisper transcription
  → regex character filter (SAGE_START_RE ✓, RIMURU_NOISE_RE ✗)
  → UVR-MDX-NET vocal separation → isolated/
  → ffmpeg normalize → pure_sage/sage_*.wav
  → pure_sage_manifest.json
```

The cleaned clips and manifest then feed into `run_sage_finetune.py`, which prepares the GPT-SoVITS training list and initiates the 5-stage fine-tuning process (phoneme extraction, BERT features, S2G/S2D training, and final weight export to `/opt/gpt-sovits/custom_weights/`).

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 01:07 PM EST.*
