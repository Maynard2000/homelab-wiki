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

Every WAV in `raw/` is opened with Python's `wave` module. Clips shorter than **2.2 s** or longer than **12.0 s** are skipped immediately—no transcription cost wasted.

### 2. Speech-to-Text & Regex Filter

Surviving clips are transcribed locally using **faster-whisper** (`small.en` model, `int8` quantization, CPU-only). The transcript is then tested against two regex patterns:

- **`SAGE_START_RE`** — matches transcripts that *begin* with Great Sage signature phrases: `notice`, `answer`, `confirmed`, `understood`, `report`, `warning`, `affirmative`, `negative`, `unique skill`, `extra skill`, `deletion of data`, `receiving thought`, `judging from`, `signs of life`, `the magic of`, `the energy has`, `it appears`, and others.
- **`RIMURU_NOISE_RE`** — rejects any clip containing casual/slang words associated with other characters: `gonna`, `wanna`, `dude`, `slime`, `shabam`, `heck`, `crap`, `awesome`, `freaking`, etc.

A clip passes only if it **matches** `SAGE_START_RE` **and does not match** `RIMURU_NOISE_RE`.

### 3. AI Source Separation

Passing clips are fed into the `audio_separator` library using the **UVR-MDX-NET-Inst_HQ_3** ONNX model. This separates each clip into vocal and instrumental stems. Only the vocal stem is kept; the instrumental file is deleted. Vocal stems land in `isolated/`.

### 4. Audio Post-Processing (ffmpeg)

Each vocal stem is cleaned via a single `ffmpeg` invocation:

- **Highpass filter** at 85 Hz — removes rumble and low-frequency noise
- **FFT denoise** (`afftdn=nf=-25`) — spectral noise reduction
- **Loudness normalization** (`loudnorm=I=-16:TP=-1.5:LRA=7`) — EBU R128 compliant loudness targeting −16 LUFS
- **Resample** to 32 kHz, mono, 16-bit PCM

Output files are written to `pure_sage/` with a `sage_` prefix. A **`pure_sage_manifest.json`** is generated listing every curated clip with its path, duration, and transcript.

---

### 5. Acoustic Fingerprinting & Strict Alignment (`mine_and_align_sage.py`)

This is the **second-pass quality gate** that runs after initial filtering. It applies multi-dimensional scoring:

- **Acoustic fingerprint extraction**: 25 ms frames with 10 ms hop, Hanning window, producing a 50-dimensional vector (24 log-mel band means + 24 band stds × 0.5 + spectral centroid + spectral flatness).
- **Duration gate**: 1.5–10.5 s (tighter than the first pass).
- **Cosine similarity gate**: fingerprint compared against a centroid built from **anchor clips** (IDs `0008`, `0009`, `0021`, `0026`, `0038`, `0113`, `0134`, `0161`). Non-anchor clips must exceed a similarity threshold.
- **SNR & reverb gate**: SNR ≥ 18 dB, reverb ratio ≤ 0.58.
- **Cadence gate**: Whisper confidence ≥ 0.78, characters-per-second ≥ 10.0, minimum 3 words.
- **Cadence normalization**: leading phrases like `Notice.` are converted to `Notice, ` for consistent training text.

Results are written to `train_sage/verified_sage_dataset.json` and `sage_train.list`.

---

## Deployment & Wiring

### Ansible Playbooks

| Playbook | Target | What It Does |
|----------|--------|--------------|
| `inspect-tts-env.yml` | `orin-nano` | Fetches `curate_refs.py` and `filter_pure_sage.py` from `/opt/raphael-tts-dataset/` to `/tmp/orin-tts-inspect/` for remote inspection |
| `mine-sage-dataset.yml` | `orin-nano` | Copies `mine_and_align_sage.py` to `orin-nano`, runs it via the dataset venv (`/opt/raphael-tts-dataset/venv/bin/python`), and prints the mining summary |

### Data Flow

```
raw/*.wav
  → filter_pure_sage.py (duration gate → STT → regex filter)
    → audio_separator (vocal isolation)
      → isolated/*(Vocals)*.wav
        → ffmpeg (highpass, denoise, loudnorm)
          → pure_sage/sage_*.wav + pure_sage_manifest.json
            → mine_and_align_sage.py (fingerprint, cosine sim, cadence)
              → train_sage/verified_sage_dataset.json + sage_train.list
                → run_sage_finetune.py (GPT-SoVITS fine-tuning)
```

### Fine-Tuning Handoff (`run_sage_finetune.py`)

The finetune script reads from `isolated/` (not `pure_sage/`), applies a highpass at 80 Hz, resamples to 32 kHz mono, and writes a `train.list` in GPT-SoVITS format (`path|exp_name|language|text`). It then orchestrates a 5-step training pipeline using pretrained models (`s2G2333k.pth`, `s2D2333k.pth`, BERT, HuBERT) stored under `/opt/gpt-sovits/repo/GPT_SoVITS/pretrained_models/`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 02:14 PM EST.*
