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

Clips that pass both checks are added to a `pure_hits` list with their raw path, filename, duration, and transcript.

### 3. Vocal Separation

The `audio_separator` library loads the **UVR-MDX-NET-Inst_HQ_3** ONNX model and runs source separation on each matched clip. Output files land in `/opt/raphael-tts-dataset/isolated/`. The script scans the output directory for a file whose name contains "vocals" (case-insensitive) and keeps only that stem—any instrumental or other outputs are deleted.

### 4. Audio Post-Processing via ffmpeg

Each isolated vocal stem is processed through a single `ffmpeg` invocation:

| Filter | Effect |
|--------|--------|
| `highpass=f=85` | Removes sub-bass rumble below 85 Hz |
| `afftdn=nf=-25` | FFT-based denoise at −25 dB noise floor |
| `loudnorm=I=-16:TP=-1.5:LRA=7` | EBU R128 loudness normalization to −16 LUFS, true-peak cap −1.5 dB, loudness range 7 LU |
| `-ar 32000 -ac 1 -c:a pcm_s16le` | Resample to 32 kHz mono 16-bit PCM |

Output files are written to `/opt/raphael-tts-dataset/pure_sage/` with a `sage_` prefix (e.g., `sage_0008.wav`).

### 5. Manifest Generation

All curated clips are written to `pure_sage_manifest.json`—a JSON array where each entry records the raw source path, filename, duration, transcript, and the path to the cleaned file. This manifest is the handoff point to downstream training scripts.

---

## How It Is Deployed and Wired Together

### Deployment

The script is deployed to **orin-nano** via the Ansible playbook `mine-sage-dataset.yml`, which:

1. Copies the Python script to `/opt/raphael-tts-dataset/` with executable permissions (`0755`).
2. Runs it using the dataset-specific virtualenv at `/opt/raphael-tts-dataset/venv/bin/python`.
3. Prints the stdout summary (match counts, clip details) back via `ansible.builtin.debug`.

### Data Flow

```
raw/*.wav
  │
  ├─ Duration gate (2.2–12.0s)
  ├─ faster-whisper transcription
  ├─ Regex character filter (SAGE_START_RE ✓, RIMURU_NOISE_RE ✗)
  │
  ▼
pure_hits[]
  │
  ├─ audio_separator (UVR-MDX-NET-Inst_HQ_3) → isolated/*(Vocals)*.wav
  ├─ ffmpeg (highpass → denoise → loudnorm → 32kHz mono PCM)
  │
  ▼
pure_sage/sage_*.wav  +  pure_sage_manifest.json
  │
  ▼
run_sage_finetune.py  (GPT-SoVITS fine-tuning)
```

### Downstream Consumer

The companion script `run_sage_finetune.py` reads from `/opt/raphael-tts-dataset/isolated/` (not `pure_sage/` directly), selecting a hardcoded set of anchor clip IDs (`0008`, `0009`, `0021`, `0026`, `0038`, `0113`, `0134`, `0161`). It re-processes them with a lighter ffmpeg pass (`highpass=f=80`, 32 kHz mono), writes a `train.list` file in GPT-SoVITS format (`path|speaker|language|text`), and orchestrates a five-stage fine-tuning run against pretrained v2 models on the Orin Nano's GPU.

### Companion: `mine_and_align_sage.py`

A more advanced script (`mine_and_align_sage.py`) extends the filter concept with **acoustic fingerprinting**—computing spectral band means, spectral centroid, flatness, SNR, and reverb ratio per clip—then uses cosine similarity against anchor clips to verify character consistency. It also normalizes Great Sage cadence in transcripts (e.g., converting "Notice." to "Notice, ") and outputs both a `verified_sage_dataset.json` and a `sage_train.list` ready for GPT-SoVITS ingestion. This script is deployed via the same Ansible playbook pattern to the same host.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 01:16 PM EST.*
