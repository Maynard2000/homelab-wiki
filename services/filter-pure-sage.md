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

Every WAV in `raw/` is opened with Python's `wave` module. Clips shorter than **2.2 s** or longer than **12.0 s** are skipped immediately. This keeps only clips that are long enough to be useful for training but short enough to avoid excessive padding.

### Stage 2 — Speech-to-Text & Regex Gate

Surviving clips are transcribed locally using `faster-whisper` (model `small.en`, int8 quantization, CPU). The transcript is then tested against two regex patterns:

- **`SAGE_START_RE`** — matches transcripts that *begin* with Great Sage signature phrases: `notice`, `answer`, `confirmed`, `understood`, `report`, `warning`, `affirmative`, `negative`, `unique skill`, `extra skill`, `attained`, `deletion of data`, `receiving thought`, `judging from`, `signs of life`, `the magic of`, `the energy has`, `it appears`, and others.
- **`RIMURU_NOISE_RE`** — rejects clips containing casual/human filler words: `gonna`, `wanna`, `dude`, `yeah`, `slime`, `heck`, `crap`, `awesome`, `freaking`, `baldi`, `p-ha`, `shabam`, and similar.

A clip passes only if it **matches** `SAGE_START_RE` **and does not match** `RIMURU_NOISE_RE`.

### Stage 3 — AI Source Separation

Matched clips are fed into `audio_separator` using the **UVR-MDX-NET-Inst_HQ_3** ONNX model. This AI model splits each WAV into stems (vocals, accompaniment, etc.). Only the vocal stem is kept; all other stems are deleted. This strips background music and sound effects.

### Stage 4 — Audio Post-Processing (`ffmpeg`)

Each isolated vocal stem is cleaned and normalized via a single `ffmpeg` command:

- **Highpass filter** at 85 Hz — removes low-frequency rumble
- **FFT denoise** (`afftdn=nf=-25`) — reduces broadband noise floor
- **Loudness normalization** (`loudnorm=I=-16:TP=-1.5:LRA=7`) — EBU R128 compliant loudness targeting −16 LUFS
- **Output format**: 32 kHz, mono, 16-bit PCM WAV

Cleaned files are written to `pure_sage/` with a `sage_` prefix, and a `pure_sage_manifest.json` is generated with metadata (filename, duration, transcript).

---

## Stage 5 — Acoustic Fingerprinting & Strict Alignment (`mine_and_align_sage.py`)

This is the second-pass quality gate, deployed via the **`mine-sage-dataset.yml`** Ansible playbook. It applies multi-dimensional filtering:

- **Acoustic fingerprinting**: Computes a 50-dimensional vector from log-mel band means, band standard deviations, spectral centroid, and spectral flatness across 25 ms frames with 10 ms hop.
- **Cosine similarity gate**: Compares each clip's fingerprint against a centroid built from **anchor clips** (IDs: `0008`, `0009`, `0021`, `0026`, `0038`, `0113`, `0134`, `0161`). Non-anchor clips below the similarity threshold are rejected.
- **SNR & reverb gate**: Rejects clips with SNR below **18 dB** or reverb ratio above **0.58**.
- **Cadence gate**: Re-transcribes with strict Whisper settings, normalizes cadence (e.g., `Notice.` → `Notice, `), then rejects clips with average confidence below **0.78**, characters-per-second below **10.0**, or fewer than **3 words**.

Output: `verified_sage_dataset.json` and `sage_train.list` in `train_sage/`.

---

## Deployment & Wiring

| Mechanism | Detail |
|-----------|--------|
| `mine-sage-dataset.yml` | Ansible playbook: copies `mine_and_align_sage.py` to `orin-nano`, runs it via `/opt/raphael-tts-dataset/venv/bin/python` |
| `inspect-tts-env.yml` | Ansible playbook: fetches `curate_refs.py` and `filter_pure_sage.py` from `orin-nano` for inspection |
| `run_sage_finetune.py` | Downstream consumer: reads isolated vocals from `isolated/`, applies highpass at 80 Hz, writes `train.list`, then invokes GPT-SoVITS 5-step training (phoneme extraction → BERT features → S2G/S2D training → inference) |

**Data flow**: `raw/` → duration gate → STT regex gate → `isolated/` (vocal stems) → `pure_sage/` (cleaned + manifest) → `mine_and_align_sage.py` quality gates → `train_sage/` (verified JSON + train list) → `run_sage_finetune.py` → GPT-SoVITS fine-tuned model in `/opt/gpt-sovits/custom_weights/`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **TTS** | Text-to-Speech | The end goal: training a voice model that generates speech in the Great Sage's style |
| **STT** | Speech-to-Text | Used by `faster-whisper` to transcribe clips so regex gates can filter by content |
| **ONNX** | Open Neural Network Exchange | Portable model format; the UVR-MDX-NET separation model ships as `.onnx` |
| **SNR** | Signal-to-Noise Ratio | Measures how much voice vs. background noise is in a clip; clips below 18 dB are rejected |
| **R

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 09:51 PM EST.*
