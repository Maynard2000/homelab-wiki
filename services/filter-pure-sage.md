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

Every WAV in `raw/` is opened with Python's `wave` module to measure duration. Clips shorter than **2.2 s** or longer than **12.0 s** are skipped immediately. Surviving clips are transcribed locally using `faster-whisper` (small.en model, int8 quantization, CPU inference, VAD filter enabled). The transcript is then tested against two regex patterns:

- **`SAGE_START_RE`** — matches clips that *begin* with Great Sage signature phrases: `notice`, `answer`, `confirmed`, `understood`, `report`, `warning`, `affirmative`, `negative`, `unique skill`, `extra skill`, `attained`, `deletion of data`, `receiving thought`, `judging from`, `signs of life`, `the magic of`, `the energy has`, `it appears`, and others.
- **`RIMURU_NOISE_RE`** — rejects clips containing casual/slang words that indicate a different character (Rimuru): `gonna`, `wanna`, `dude`, `yeah`, `slime`, `heck`, `crap`, `awesome`, `freaking`, `shabam`, and similar.

Only clips that match `SAGE_START_RE` **and** do *not* match `RIMURU_NOISE_RE` are promoted to the "pure hits" list.

### Stage 2 — Source Separation & Audio Cleanup

For each pure hit, the `audio_separator` library loads the **UVR-MDX-NET-Inst_HQ_3** ONNX model and separates the clip into vocal and instrumental stems. The vocal stem is kept; instrumental stems are deleted. The vocal stem is then post-processed via `ffmpeg`:

- **Highpass filter** at 85 Hz (removes rumble)
- **FFT denoise** (`afftdn=nf=-25`)
- **Loudness normalization** to −16 LUFS, true-peak −1.5 dB, LRA 7
- **Resample** to 32 kHz mono, 16-bit PCM

Cleaned files are written to `pure_sage/` with a `sage_` prefix, and a `pure_sage_manifest.json` is generated with metadata (filename, duration, transcript).

### Stage 3 — Acoustic Fingerprinting & Strict Alignment (`mine_and_align_sage.py`)

This is the deeper quality gate. For each cleaned clip, `mine_and_align_sage.py` computes an **acoustic fingerprint** using numpy:

- **Frame-level RMS** energy across 25 ms frames with 10 ms hop
- **SNR estimate** (85th vs 12th percentile of frame RMS)
- **Reverb ratio** (50th vs 85th percentile)
- **Spectral features**: 24-band log-spectrum means and standard deviations, spectral centroid, spectral flatness
- **Duration** check: must be between 1.5 s and 10.5 s

The fingerprint vector is compared via **cosine similarity** against a centroid built from anchor clips (IDs `0008`, `0009`, `0021`, `0026`, `0038`, `0113`, `0134`, `0161`). Clips that fail the similarity gate, have SNR below **18 dB**, or reverb ratio above **0.58** are rejected.

Surviving clips undergo a final **strict transcription** pass. The transcript is normalized for Great Sage cadence (e.g., "Notice." → "Notice, "), and the **characters-per-second** rate is checked. Clips with average Whisper confidence below **0.78**, CPS below **10.0**, or fewer than **3 words** are rejected.

Output: `verified_sage_dataset.json` and `sage_train.list` in `train_sage/`.

### Stage 4 — Fine-Tuning (`run_sage_finetune.py`)

The training script takes isolated vocal stems, applies a final highpass at 80 Hz, resamples to 32 kHz mono, and writes a GPT-SoVITS-compatible `train.list`. It then orchestrates a 5-step fine-tuning pipeline using pretrained GPT-SoVITS v2 models (s2G, s2D, s1 BERT, Chinese RoBERTa, HuBERT) on GPU.

---

## Deployment & Wiring

| Item | Detail |
|------|--------|
| Host | `orin-nano` |
| Python venv | `/opt/raphael-tts-dataset/venv/bin/python` |
| Ansible playbook | `mine-sage-dataset.yml` |
| Inspection playbook | `inspect-tts-env.yml` |

The **`mine-sage-dataset.yml`** Ansible playbook copies `mine_and_align_sage.py` to `orin-nano`, then executes it via the dataset venv. The **`inspect-tts-env.yml`** playbook fetches `curate_refs.py` and `filter_pure_sage.py` from `orin-nano` to the control node for review.

**Data flow:**

```
raw/*.wav
  → filter_pure_sage.py (regex + STT)
    → isolated/ (vocal stems via UVR)
      → pure_sage/ (cleaned + manifest)
        → mine_and_align_sage.py (fingerprint + strict gate)
          → train_sage/ (verified JSON + train list)
            → run_sage_finetune.py (GPT-SoVITS fine-tune)
```

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **TTS** | Text-to-Speech | The end goal: training a voice model that speaks like the Great Sage |
| **STT** | Speech-to-Text | Used by `faster-whisper` to transcribe clips and verify character identity |
| **

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 05:27 AM EST.*
