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

**Key directories on the target host (`orin-nano`):**

| Path | Role |
|------|------|
| `/opt/raphael-tts-dataset/raw/` | Input: raw WAV clips (mixed audio, any character) |
| `/opt/raphael-tts-dataset/isolated/` | Intermediate: vocal stems after source separation |
| `/opt/raphael-tts-dataset/pure_sage/` | Output: cleaned, normalized Great Sage clips + manifest |

---

## How Each Stage Works

### 1. Duration Gate

Every WAV in `raw/` is opened with Python's `wave` module. Clips shorter than **2.2 seconds** or longer than **12.0 seconds** are skipped immediately—these bounds match typical Great Sage utterance lengths and eliminate noise or long monologues from other characters.

### 2. Transcription & Character Detection

Surviving clips are transcribed locally using `faster-whisper` (model `small.en`, `int8` on CPU, VAD filter enabled). The resulting text is checked against two regex gates:

- **`SAGE_START_RE`** — the transcript must *begin* with a Great Sage signature phrase (e.g., "Notice", "Answer", "Confirmed", "Understood", "Report", "Warning", "Affirmative", "Negative", "Analysis", "Announcement", "Unique Skill", "Attained", "Creating", etc.).
- **`RIMURU_NOISE_RE`** — the transcript must *not* contain casual/human filler words (e.g., "gonna", "wanna", "dude", "yeah", "slime", "heck", "crap"). This eliminates clips where Rimuru or another character is speaking.

Only clips that pass **both** gates are added to the `pure_hits` list.

### 3. Source Separation

For each matched clip, the `audio_separator` library loads the **UVR-MDX-NET-Inst_HQ_3** ONNX model and separates the audio into stems. The script keeps only the file whose name contains `"vocals"` and deletes all other stems (instrumentals, backing). The vocal stem lands in `/opt/raphael-tts-dataset/isolated/`.

### 4. Audio Normalization (ffmpeg)

Each isolated vocal stem is processed through a single `ffmpeg` invocation with a three-stage audio filter chain:

- **`highpass=f=85`** — removes sub-bass rumble below 85 Hz.
- **`afftdn=nf=-25`** — FFT-based denoise at −25 dB noise floor.
- **`loudnorm=I=-16:TP=-1.5:LRA=7`** — EBU R128 loudness normalization to −16 LUFS integrated, −1.5 dBTP true peak, 7 LU loudness range.

Output is resampled to **32 kHz mono, PCM 16-bit LE** and saved as `sage_<original_name>.wav` in `/opt/raphael-tts-dataset/pure_sage/`.

### 5. Manifest Generation

A `pure_sage_manifest.json` is written to the output directory. Each entry records the raw source path, filename, duration, transcript text, and the path to the cleaned file. This manifest serves as the handoff artifact for downstream training scripts.

---

## Deployment & Wiring

The script is deployed to `orin-nano` via the Ansible playbook **`mine-sage-dataset.yml`**, which copies the script and executes it using the dataset virtualenv at `/opt/raphael-tts-dataset/venv/bin/python`.

A companion script, **`mine_and_align_sage.py`**, extends this pipeline with acoustic fingerprinting (spectral centroid, flatness, SNR, reverb ratio) and cosine-similarity clustering against a set of known anchor clip IDs (`0008`, `0009`, `0021`, `0026`, `0038`, `0113`, `0134`, `0161`). It produces a verified dataset manifest (`verified_sage_dataset.json`) and a GPT-SoVITS-compatible training list (`sage_train.list`).

The final training step is handled by **`run_sage_finetune.py`**, which takes the curated clips, applies additional highpass filtering, and drives the GPT-SoVITS v2 fine-tuning workflow (phoneme extraction, BERT feature encoding, S2G/S2D/S1 model training) using pretrained weights from `/opt/gpt-sovits/repo/GPT_SoVITS/pretrained_models/`.

---

## Data Flow Summary

```
raw/*.wav
  → Duration gate (2.2–12.0s)
  → faster-whisper transcription
  → SAGE_START_RE + RIMURU_NOISE_RE filter
  → audio_separator (UVR-MDX-NET-Inst_HQ_3)
  → isolated/*(Vocals)*.wav
  → ffmpeg (highpass → denoise → loudnorm → 32kHz mono)
  → pure_sage/sage_*.wav + pure_sage_manifest.json
  → [mine_and_align_sage.py] → verified_sage_dataset.json + sage_train.list
  → [run_sage_finetune.py] → GPT-SoVITS fine-tuned "raphael_sage" model

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 12:44 AM EST.*
