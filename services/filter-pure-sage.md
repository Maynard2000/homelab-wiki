# Pure SAGE Filter

## Overview

The **Pure SAGE Filter** is a Python pipeline that automatically identifies, isolates, and cleans voice clips belonging to the "Great Sage" character from a raw audio dataset. It sits at the front of a TTS (text-to-speech) training workflow: raw WAV recordings are scanned, filtered for character authenticity, stripped of background music, and normalized into clean, training-ready vocal samples. The output feeds directly into a GPT-SoVITS fine-tuning pipeline (`run_sage_finetune.py`) to produce a voice model that speaks exclusively in the Great Sage's cadence.

---

## What Is Installed and Configured

| Component | Purpose |
|-----------|---------|
| `filter_pure_sage.py` | Main filter script (regex + source separation) |
| `mine_and_align_sage.py` | Acoustic fingerprinting & alignment miner |
| `faster-whisper` (small.en, int8) | Local STT with word timestamps |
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

### Stage 1 — Duration Gate (`filter_pure_sage.py`)

Every WAV in `raw/` is opened with Python's `wave` module. Clips shorter than **2.2 s** or longer than **12.0 s** are skipped immediately—Great Sage lines are short declarative statements, not monologues.

### Stage 2 — STT & Regex Filter

Surviving clips are transcribed locally using **faster-whisper** (`small.en` model, `int8` quantization, CPU-only). The transcript is tested against two compiled regexes:

- **`SAGE_START_RE`** — matches canonical Great Sage opening phrases: *"Notice"*, *"Answer"*, *"Confirmed"*, *"Understood"*, *"Report"*, *"Warning"*, *"Affirmative"*, *"Negative"*, *"Unique Skill"*, *"Extra Skill"*, *"Deletion of data"*, *"Receiving thought"*, *"Judging from"*, *"Signs of life"*, *"The magic of"*, *"The energy has"*, *"It appears"*, and similar.
- **`RIMURU_NOISE_RE`** — rejects clips containing casual/human filler words: *"gonna"*, *"wanna"*, *"dude"*, *"slime"*, *"heck"*, *"crap"*, *"shabam"*, and similar. A clip must match the SAGE pattern **and** contain zero Rimuru noise tokens.

Clips passing both tests are logged as `pure_hits` with their transcript and duration.

### Stage 3 — AI Source Separation

The `audio_separator` library loads the **UVR-MDX-NET-Inst_HQ_3** ONNX model and runs each pure hit through it. The model splits the WAV into stems; only the **vocals** stem is kept. Instrumental stems are deleted. Vocal stems land in `isolated/`.

### Stage 4 — FFmpeg Post-Processing

Each vocal stem is piped through `ffmpeg` with a three-filter chain:

1. **`highpass=f=85`** — removes sub-bass rumble below 85 Hz.
2. **`afftdn=nf=-25`** — FFT-based denoise at −25 dB noise floor.
3. **`loudnorm=I=-16:TP=-1.5:LRA=7`** — EBU R128 loudness normalization to −16 LUFS with −1.5 dBTP true-peak ceiling.

Output is resampled to **32 kHz mono PCM S16LE** and saved as `sage_<original_name>.wav` in `pure_sage/`. A `pure_sage_manifest.json` is written with metadata (file path, duration, transcript) for every curated clip.

---

## Stage 5 — Acoustic Fingerprinting & Strict Alignment (`mine_and_align_sage.py`)

This is the **second-pass quality gate**, deployed via the `mine-sage-dataset.yml` Ansible playbook. It operates on already-isolated vocal stems and applies multi-dimensional scoring:

- **Acoustic fingerprint** — 25 ms frames with 10 ms hop, Hanning window, 24-band log-spectrum means and standard deviations, spectral centroid, and spectral flatness concatenated into a 50-dimensional unit-normalized vector.
- **Duration gate** — clips must be **1.5–10.5 s**.
- **Cosine similarity** — fingerprint compared against a centroid built from **anchor clips** (IDs `0008`, `0009`, `0021`, `0026`, `0038`, `0113`, `0134`, `0161`). Non-anchor clips below the similarity gate are rejected.
- **SNR & reverb** — SNR must be ≥ **18 dB**; reverb ratio (median RMS / 85th-percentile RMS) must be ≤ **0.58**.
- **Cadence check** — strict STT transcription via `transcribe_strict()`, then `normalize_sage_cadence()` (punctuation cleanup, trailing period enforcement). Average confidence must be ≥ **0.78**, characters-per-second ≥ **10.0**, and word count ≥ **3**.

Clips passing all gates are written to `train_sage/` with a `verified_sage_dataset.json` manifest and a `sage_train.list` file for GPT-SoVITS.

---

## Deployment & Wiring

| Mechanism | Detail |
|-----------|--------|
| `mine-sage-dataset.yml` | Ansible playbook: copies `mine_and_align_sage.py` to `orin-nano`, runs it via the dataset venv |
| `inspect-tts-env.yml` | Ansible playbook: fetches `curate_refs.py` and `filter_pure_sage.py` from `orin-nano` for inspection |
| `run_sage_finetune.py` | Downstream consumer: reads isolated vocals, applies highpass + resample, builds `train.list`, orchestrates 5-step GPT-SoVITS fine-tune |
| Python venv | `/opt/raphael-tts-dataset/venv/` — houses `faster-whisper`, `audio_separator`, `numpy` |

**Data flow:**

```
raw/*.wav
  → filter_pure_sage.py (duration + regex + STT)
    → isolated/ (vocal stems via UVR)
      → pure_sage/ (ffmpeg cleaned + manifest)
        → mine_and_align_sage.py (fingerprint + cadence gates)
          → train_sage/ (verified JSON + train list)
            → run_sage_finetune.py (GPT-SoVITS fine-tune)
```

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **TTS** | Text-to-Speech | The entire pipeline exists to produce training data for a TTS voice model. |
| **STT** | Speech-to-Text | `faster-whisper` transcribes clips locally so regex filters can inspect spoken content without cloud APIs. |
| **WAV** |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 01:37 AM EST.*
