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

Every WAV in `raw/` is opened with Python's `wave` module to measure duration. Clips shorter than **2.2 s** or longer than **12.0 s** are skipped immediately. Surviving clips are transcribed locally using `faster-whisper` (small.en model, int8 quantization, CPU-only) with word-level timestamps and VAD filtering.

Two regex gates then decide whether a clip is Great Sage speech:

- **`SAGE_START_RE`** — the transcript must *begin* with a known Great Sage phrase (e.g., "Notice", "Answer", "Confirmed", "Understood", "Report", "Warning", "Affirmative", "Negative", "Acquisition", "Analysis", "Announcement", "Unique Skill", "Extra Skill", "Attained", "Creating", "Deletion of Data", "Receiving Thought", "Judging From", "Signs of Life", "The Magic Of", "The Energy Has", "It Appears").
- **`RIMURU_NOISE_RE`** — the transcript must *not* contain casual/slang words associated with other characters (e.g., "gonna", "wanna", "dude", "heck", "slime", "shabam", "uh-huh").

Clips that pass both gates are logged as `pure_hits` with their raw path, name, duration, and transcript.

### Stage 2 — AI Source Separation

All `pure_hits` are fed into the `audio_separator` library using the **UVR-MDX-NET-Inst_HQ_3** ONNX model. This model splits each mixed WAV into instrumental and vocal stems. Only the vocal stem is kept; instrumental files are deleted. The vocal stem is written to `isolated/`.

### Stage 3 — Audio Post-Processing (ffmpeg)

Each isolated vocal stem is cleaned and normalized via a single `ffmpeg` invocation:

- **Highpass filter** at 85 Hz — removes rumble and low-frequency noise.
- **FFT denoise** (`afftdn=nf=-25`) — reduces broadband hiss.
- **Loudness normalization** (`loudnorm=I=-16:TP=-1.5:LRA=7`) — targets −16 LUFS integrated loudness with a −1.5 dB true-peak ceiling.
- **Resample** to 32 kHz, mono, 16-bit PCM.

The cleaned file is saved as `sage_<original_name>.wav` in `pure_sage/`. A JSON manifest (`pure_sage_manifest.json`) records every curated clip with its path, duration, and transcript.

---

## Stage 1.5 — Acoustic Fingerprinting & Strict Alignment (`mine_and_align_sage.py`)

This is a more rigorous second-pass miner deployed via the `mine-sage-dataset.yml` Ansible playbook. It copies the script to `orin-nano` and runs it inside the dataset venv (`/opt/raphael-tts-dataset/venv/bin/python`).

For each clip it computes an **acoustic fingerprint** using numpy:

- **Frame-level RMS** (25 ms frames, 10 ms hop) to estimate **SNR** (signal-to-noise ratio in dB) and **reverb ratio** (median RMS / 85th-percentile RMS).
- **Log-mel-like spectral bands** (24 bands from FFT bins 4–320) with mean and standard deviation, plus spectral centroid and flatness — concatenated into a 50-dimensional unit-normalized vector.

Clips are then gated:

| Gate | Threshold | Purpose |
|------|-----------|---------|
| Duration | 1.5–10.5 s | Too short/long for TTS |
| Cosine similarity | ≥ `sim_gate` vs. anchor centroid | Must sound like Great Sage |
| SNR | ≥ 18 dB | Reject noisy clips |
| Reverb ratio | ≤ 0.58 | Reject roomy/reverberant clips |
| Whisper confidence | ≥ 0.78 | Reject unclear speech |
| Characters per second | ≥ 10.0 | Reject slow/droning clips |
| Word count | ≥ 3 | Reject fragments |

**Anchor clips** (IDs `0008`, `0009`, `0021`, `0026`, `0038`, `0113`, `0134`, `0161`) bypass the similarity, SNR, reverb, confidence, and cadence gates — they are known-good references used to build the centroid vector.

Passing clips are transcribed with `transcribe_strict()`, cadence-normalized (Great Sage punctuation style), and written to `verified_sage_dataset.json` and `sage_train.list` in `train_sage/`.

---

## Downstream: Fine-Tuning (`run_sage_finetune.py`)

The training script consumes isolated vocal stems from `isolated/`, applies a lighter ffmpeg pass (highpass at 80 Hz, 32 kHz mono), and builds a `train.list` for GPT-SoVITS v2. It orchestrates a 5-step pipeline: phoneme/BERT feature extraction, S2G (text-to-semantic) training, S2D (semantic-to-mel) training, and final weight export to `/opt/gpt-sovits/custom_weights/`.

---

## Deployment & Wiring

- **`filter_pure_sage.py`** runs manually or via cron on `orin-nano`. It is a standalone script with no systemd unit — it processes all WAVs in `raw/` in a single pass.
- **`mine_and_align_sage.py`** is deployed and executed via the **`mine-sage-dataset.yml`** Ansible playbook, which copies the script and runs it inside the dataset virtualenv.
- **`inspect-tts-env.yml`** is a diagnostic playbook that fetches `curate_refs.py` and `filter_pure_sage.py` from `orin-nano` to `/tmp/orin-tts-inspect/`

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 12:57 PM EST.*
