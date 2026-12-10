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

Every WAV in `raw/` is opened with Python's `wave` module. Clips shorter than **2.2 s** or longer than **12.0 s** are immediately skipped. This eliminates silence padding and overly long monologues that would degrade training quality.

### 2. Speech-to-Text Transcription

Surviving clips are transcribed locally using `faster-whisper` (`small.en` model, `int8` quantization, CPU-only). The model runs with `word_timestamps=True` and `vad_filter=True`, producing both a full transcript string and a list of per-word timing dicts (`word`, `start`, `end`).

### 3. Character Authenticity Filter

Two regex gates decide whether a clip is "pure Great Sage":

- **`SAGE_START_RE`** — the transcript must *begin* with a canonical Great Sage utterance keyword: `notice`, `answer`, `confirmed`, `understood`, `report`, `warning`, `affirmative`, `negative`, `unique skill`, `extra skill`, `skills`, `attained`, `creating`, `deletion of data`, `receiving thought`, `judging from`, `signs of life`, `the magic of`, `the energy has`, `it appears`, and others.
- **`RIMURU_NOISE_RE`** — the transcript must *not* contain any casual/human-sounding filler: `gonna`, `wanna`, `dude`, `yeah`, `hey`, `whoa`, `slime`, `baldi`, `p-ha`, `shabam`, `uh-huh`, `huh`, and similar.

Only clips that pass **both** gates are kept.

### 4. AI Source Separation

Matched clips are fed into `audio_separator` using the **UVR-MDX-NET-Inst_HQ_3** ONNX model. This AI model splits each WAV into instrumental and vocal stems. The script keeps only the file whose name contains `vocals` and deletes the instrumental output.

### 5. Audio Post-Processing (ffmpeg)

Each isolated vocal stem is cleaned via a single `ffmpeg` invocation:

- **Highpass filter** at 85 Hz — removes rumble and low-frequency noise
- **FFT denoise** (`afftdn=nf=-25`) — suppresses broadband background hiss
- **Loudness normalization** (`loudnorm=I=-16:TP=-1.5:LRA=7`) — EBU R128 compliant, targeting −16 LUFS integrated loudness
- **Resample** to 32 kHz, mono, 16-bit PCM

Output files are written to `pure_sage/` with a `sage_` prefix.

### 6. Manifest Generation

A `pure_sage_manifest.json` is written to `pure_sage/`, containing an array of objects with `raw`, `name`, `duration`, `transcript`, and `clean_file` for every curated clip.

---

## Acoustic Fingerprinting & Alignment (`mine_and_align_sage.py`)

This companion script performs deeper quality analysis:

- **Acoustic fingerprinting** — computes a 50-dimensional vector per clip from 24 log-mel band means, band standard deviations, spectral centroid, and spectral flatness. Also extracts SNR (dB) and reverb ratio metrics.
- **Anchor matching** — compares fingerprints against a known set of anchor clip IDs (`0008`, `0009`, `0021`, `0026`, `0038`, `0113`, `0134`, `0161`) using cosine similarity.
- **Cadence normalization** — rewrites transcripts to standardize punctuation (e.g., `Notice.` → `Notice, `).
- **Output** — writes `verified_sage_dataset.json` and `sage_train.list` to `train_sage/`.

Deployed via the `mine-sage-dataset.yml` Ansible playbook targeting `orin-nano`.

---

## Downstream: Fine-Tuning (`run_sage_finetune.py`)

The training script consumes isolated vocal stems from `isolated/`, applies a final highpass at 80 Hz, resamples to 32 kHz mono, and builds a `train.list` file. It then orchestrates a 5-step GPT-SoVITS v2 fine-tuning pipeline using pretrained models (`s2G2333k.pth`, `s2D2333k.pth`, BERT, HuBERT) stored under `/opt/gpt-sovits/repo/GPT_SoVITS/pretrained_models/`.

---

## Deployment & Wiring

| Layer | Detail |
|-------|--------|
| Host | `orin-nano` |
| Python venv | `/opt/raphael-tts-dataset/venv/bin/python` |
| Ansible playbooks | `mine-sage-dataset.yml`, `curate-raphael-refs.yml` |
| Execution | Manual or playbook-driven; no systemd timer |

All scripts run on CPU (no GPU dependency for filtering; GPT-SoVITS training uses `_CUDA_VISIBLE_DEVICES=0`).

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 04:19 AM EST.*
