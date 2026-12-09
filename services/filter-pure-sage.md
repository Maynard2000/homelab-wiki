# Pure SAGE Filter

## Overview

The **Pure SAGE Filter** is a Python pipeline that automatically identifies, isolates, and cleans voice clips belonging to the "Great Sage" character from a raw audio dataset. It sits at the front of a TTS (text-to-speech) training workflow: raw WAV recordings are scanned, filtered for character authenticity, stripped of background music, and normalized into clean, training-ready vocal samples. The output feeds directly into a GPT-SoVITS fine-tuning pipeline (`run_sage_finetune.py`) to produce a voice model that speaks exclusively in the Great Sage's cadence.

---

## What Is Installed and Configured

| Component | Purpose |
|-----------|---------|
| `filter_pure_sage.py` | Main filter script |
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

Every WAV in `raw/` is opened with Python's `wave` module. Clips shorter than **2.2 s** or longer than **12.0 s** are skipped immediately. This eliminates silence padding and overly long dialogue that would confuse downstream alignment.

### 2. Transcription & Character Detection

Surviving clips are transcribed locally using **faster-whisper** (`small.en` model, `int8` quantization, CPU-only). The script extracts both full text and per-word timestamps.

Two regex gates then decide whether a clip is "pure Great Sage":

- **`SAGE_START_RE`** — the transcript must begin with one of the Great Sage's signature phrases: *notice, answer, confirmed, understood, report, warning, affirmative, negative, request confirmed, acquisition, analysis, announcement, unique skill, extra skill, skills, attained, creating, deletion of data, receiving thought, judging from, signs of life, the magic of, the energy has, it appears*.
- **`RIMURU_NOISE_RE`** — the transcript must **not** contain any casual/Rimuru-era filler words: *i'm, i've, i'll, i'd, gonna, wanna, heck, crap, dude, yeah, hey, whoa, oh no, can't, don't, what'll, what's, awesome, freaking, slime, baldi, p-ha, shabam, uh-huh, huh*.

Only clips that pass **both** gates are promoted to the isolation stage.

### 3. AI Source Separation

Matched clips are fed into the `audio_separator` library using the **UVR-MDX-NET-Inst_HQ_3** ONNX model. This splits each clip into vocal and instrumental stems. The script keeps only the file whose name contains `"vocals"` and deletes the rest. Vocal stems land in `/opt/raphael-tts-dataset/isolated/`.

### 4. Audio Normalization (ffmpeg)

Each isolated vocal stem is post-processed with a single `ffmpeg` invocation:

- **Highpass filter** at 85 Hz — removes rumble and low-frequency noise.
- **FFT denoise** (`afftdn=nf=-25`) — suppresses broadband background hiss.
- **Loudness normalization** (`loudnorm=I=-16:TP=-1.5:LRA=7`) — brings every clip to a consistent −16 LUFS target with a −1.5 dB true-peak ceiling.
- **Output format** — 32 kHz, mono, 16-bit PCM WAV.

Cleaned files are written to `/opt/raphael-tts-dataset/pure_sage/` with a `sage_` prefix.

### 5. Manifest Generation

A `pure_sage_manifest.json` is written to the `pure_sage/` directory containing an array of objects, each with the raw source path, filename, duration, transcript, and clean output path. This manifest serves as the handoff artifact for downstream tooling.

---

## Acoustic Fingerprinting & Alignment (`mine_and_align_sage.py`)

A companion script, deployed via the `mine-sage-dataset.yml` Ansible playbook, performs deeper quality analysis:

- **Acoustic fingerprinting** — computes a 50-element feature vector per clip using frame-level RMS energy, spectral centroid, spectral flatness, and 24-band log-spectrum means/stds. This vector is L2-normalized for cosine-similarity comparison.
- **SNR estimation** — derives a signal-to-noise ratio in dB from the 85th vs. 12th percentile of frame RMS values.
- **Reverb ratio** — measures the ratio of median to 85th-percentile RMS to detect room reverb.
- **Cadence normalization** — rewrites transcripts to standardize punctuation (e.g., *"Notice."* → *"Notice, "*) and ensures terminal punctuation.
- **Anchor alignment** — cross-references clips against a known set of anchor IDs (`0008, 0009, 0021, 0026, 0038, 0113, 0134, 0161`) and writes a `verified_sage_dataset.json` and `sage_train.list` into `train_sage/`.

---

## Deployment

The entire pipeline is deployed to `orin-nano` via Ansible. The `mine-sage-dataset.yml` playbook copies `mine_and_align_sage.py` into `/opt/raphael-tts-dataset/`, sets executable permissions, and runs it using the dataset's dedicated Python venv (`/opt/raphael-tts-dataset/venv/bin/python`). The main `filter_pure_sage.py` script is invoked manually or alongside the harvester playbook (`deploy_raphael_harvester.yml`), which also deploys a `sources.txt` manifest of episode URLs and timestamp ranges for batch harvesting.

---

## Downstream: Fine-Tuning (`run_sage_finetune.py`)

Once clean clips exist, `run_sage_finetune.py` drives a five-stage GPT-SoVITS v2 fine-tuning workflow:

1. **Phoneme & BERT feature extraction** — uses pretrained Chinese-RoBERTa and HuBERT models.
2. **S2G (semantic-to-phoneme) training** — initialized from `s2G2333k.pth`.
3. **S2D (duration predictor) training** — initialized from `s2D2333k.pth`.
4. **S1 (text-to-semantic) training** — initialized from `s1bert25hz-5kh-longer` checkpoint.
5. **Weight export** — final weights are saved to `/opt/gpt-sovits/custom_weights/`.

All training runs use `CUDA_VISIBLE_DEVICES=0`, full precision (`is_half=False`), and the experiment name `raphael_sage`.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 06:55 AM EST.*
