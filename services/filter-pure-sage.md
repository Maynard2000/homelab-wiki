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

### Stage 1 — Duration Gate & Regex Filter (`filter_pure_sage.py`)

Every WAV in `raw/` is opened with Python's `wave` module to measure duration. Clips shorter than **2.2 s** or longer than **12.0 s** are skipped immediately. Surviving clips are transcribed locally using `faster-whisper` (model `small.en`, int8 quantization, CPU-only) with word-level timestamps and VAD (Voice Activity Detection) filtering.

Two regex patterns then gate the transcript:

- **`SAGE_START_RE`** — matches transcripts that *begin* with Great Sage signature phrases: `notice`, `answer`, `confirmed`, `understood`, `report`, `warning`, `affirmative`, `negative`, `unique skill`, `extra skill`, `attained`, `deletion of data`, `receiving thought`, `judging from`, `signs of life`, `the magic of`, `the energy has`, `it appears`, and more.
- **`RIMURU_NOISE_RE`** — rejects any clip containing Rimuru's casual speech patterns: `gonna`, `wanna`, `dude`, `yeah`, `slime`, `baldi`, `p-ha`, `shabam`, `uh-huh`, and similar colloquialisms.

Only clips that **match** `SAGE_START_RE` **and** do **not** match `RIMURU_NOISE_RE` are promoted to the candidate list.

### Stage 2 — AI Source Separation

Each candidate WAV is fed into the `audio_separator` library loaded with the **UVR-MDX-NET-Inst_HQ_3** ONNX model. This model splits the audio into stems (vocals, accompaniment, etc.). The script picks the file whose name contains `vocals` and deletes the rest. The vocal stem is written to `isolated/`.

### Stage 3 — Audio Post-Processing (ffmpeg)

The vocal stem is cleaned and normalized in a single `ffmpeg` pass:

- **Highpass filter** at 85 Hz — removes rumble and low-frequency noise.
- **FFT denoise** (`afftdn=nf=-25`) — reduces broadband hiss.
- **Loudness normalization** (`loudnorm=I=-16:TP=-1.5:LRA=7`) — EBU R128 compliant loudness targeting −16 LUFS.
- **Resample** to 32 kHz, mono, 16-bit PCM.

The cleaned file is saved as `sage_<original_name>.wav` in `pure_sage/`, and a `pure_sage_manifest.json` is written with metadata (filename, duration, transcript).

---

## Stage 1.5 — Acoustic Fingerprinting (`mine_and_align_sage.py`)

This is a **second-pass quality gate** that runs after initial filtering. It applies rigorous acoustic analysis to each isolated clip:

- **Acoustic fingerprint extraction**: computes frame-level RMS energy (25 ms frames, 10 ms hop), derives **SNR** (signal-to-noise ratio in dB), **reverb ratio** (median-to-peak energy ratio), spectral centroid, spectral flatness, and 24-band log-spectrum means/stds. These are concatenated into a **50-dimensional unit-normalized vector**.
- **Cosine similarity gate**: each clip's fingerprint vector is compared against a centroid vector built from **anchor clips** (IDs `0008`, `0009`, `0021`, `0026`, `0038`, `0113`, `0134`, `0161`). Clips below the similarity threshold are rejected.
- **SNR & reverb gate**: clips with SNR below **18 dB** or reverb ratio above **0.58** are rejected.
- **Cadence gate**: clips are re-transcribed with `faster-whisper` in strict mode. The normalized text is checked for average confidence ≥ **0.78**, characters-per-second ≥ **10**, and at least **3 words**. Failures are rejected.

Anchor clips bypass all gates (they are ground-truth references). The final verified dataset is written to `train_sage/verified_sage_dataset.json` and `train_sage/sage_train.list`.

---

## Deployment & Wiring

| Item | Detail |
|------|--------|
| Host | `orin-nano` |
| Python venv | `/opt/raphael-tts-dataset/venv/bin/python` |
| Ansible playbooks | `mine-sage-dataset.yml`, `inspect-tts-env.yml` |
| Execution | Manual or via Ansible `command` module |

**Ansible playbooks:**

- **`mine-sage-dataset.yml`** — copies `mine_and_align_sage.py` to `orin-nano`, runs it inside the dataset venv, and prints the mining summary.
- **`inspect-tts-env.yml`** — fetches `curate_refs.py` and `filter_pure_sage.py` from `orin-nano` to `/tmp/orin-tts-inspect/` for local inspection.

**Data flow:**

```
raw/*.wav
  → filter_pure_sage.py (duration gate + regex + STT)
    → isolated/ (vocal stems via UVR-MDX-NET)
      → pure_sage/ (cleaned WAVs + manifest)
        → mine_and_align_sage.py (acoustic fingerprint + cadence gate)
          → train_sage/ (verified JSON + train list)
            → run_sage_finetune.py (GPT-SoVITS fine-tuning)
```

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **TTS** | Text-to-Speech | The entire pipeline exists to produce training data for a TTS voice model. |
| **STT** | Speech-to-Text | `faster-whisper` transcribes raw audio so regex filters can inspect spoken content. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 09:12 AM EST.*
