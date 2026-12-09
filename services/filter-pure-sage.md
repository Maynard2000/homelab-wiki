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

Every WAV in `raw/` is opened with Python's `wave` module. Clips shorter than **2.2 s** or longer than **12.0 s** are immediately skipped. This eliminates silence padding and overly long scene audio that would confuse the downstream model.

### 2. Transcription & Character Detection

Surviving clips are transcribed locally using `faster-whisper` (model `small.en`, CPU, int8 quantization) with word-level timestamps and VAD filtering enabled. The resulting text is tested against two regex gates:

- **`SAGE_START_RE`** — the transcript must begin with a known Great Sage phrase (e.g., *"Notice"*, *"Answer"*, *"Confirmed"*, *"Understood"*, *"Report"*, *"Warning"*, *"Affirmative"*, *"Negative"*, *"Unique skill"*, *"Extra skill"*, *"Attained"*, *"Creating"*, *"Deletion of data"*, *"Receiving thought"*, *"Judging from"*, *"Signs of life"*, *"The magic of"*, *"The energy has"*, *"It appears"*).
- **`RIMURU_NOISE_RE`** — the transcript must **not** contain casual/human speech markers (e.g., *"gonna"*, *"wanna"*, *"dude"*, *"yeah"*, *"heck"*, *"crap"*, *"slime"*, *"baldi"*, *"uh-huh"*). This filters out clips where Rimuru or another character is speaking.

Only clips that pass **both** gates are kept as "pure Great Sage" candidates.

### 3. Vocal Source Separation

Each candidate clip is fed into the `audio_separator` library using the **UVR-MDX-NET-Inst_HQ_3** ONNX model. This AI model splits the audio into stems (vocals, accompaniment, etc.). The script keeps only the file whose name contains `"vocals"` and deletes the rest. The vocal stem is written to `/opt/raphael-tts-dataset/isolated/`.

### 4. Audio Post-Processing (ffmpeg)

The isolated vocal stem is cleaned and normalized via a single `ffmpeg` invocation:

- **Highpass filter** at 85 Hz — removes low-frequency rumble and handling noise.
- **FFT denoise** (`afftdn=nf=-25`) — reduces broadband background hiss.
- **Loudness normalization** (`loudnorm=I=-16:TP=-1.5:LRA=7`) — brings the clip to EBU R128 loudness targets suitable for TTS training.
- **Output format**: 32 kHz, mono, 16-bit PCM WAV.

The cleaned file is saved as `sage_<original_name>.wav` in `/opt/raphael-tts-dataset/pure_sage/`.

### 5. Manifest Generation

A `pure_sage_manifest.json` is written to the `pure_sage/` directory. Each entry records the raw source path, filename, duration, full transcript, and the path to the cleaned output file. This manifest serves as the audit trail and input for downstream alignment.

---

## Acoustic Fingerprinting & Alignment (`mine_and_align_sage.py`)

Deployed via the Ansible playbook `mine-sage-dataset.yml`, this script performs a second pass with deeper quality analysis:

- **Acoustic fingerprinting**: For each clip, it computes a 50-frame spectral fingerprint using 25 ms Hann-windowed frames with 10 ms hop. It extracts per-band log-spectral means and standard deviations (24 bands), spectral centroid, and spectral flatness — producing a 50-dimensional unit-normalized vector.
- **Quality metrics**: SNR (dB) is estimated from the ratio of the 85th to 12th percentile of frame RMS energy. A reverb ratio is computed as the median-to-peak RMS ratio.
- **Anchor matching**: Eight known Great Sage clip IDs (`0008`, `0009`, `0021`, `0026`, `0038`, `0113`, `0134`, `0161`) serve as reference anchors. Cosine similarity between fingerprints identifies additional clips with the same vocal character.
- **Cadence normalization**: Transcripts are cleaned — punctuation is standardized, trailing periods are added, and Great Sage prefixes are reformatted (e.g., *"Notice."* → *"Notice,"*).
- **Output**: A `verified_sage_dataset.json` and `sage_train.list` are written to `/opt/raphael-tts-dataset/train_sage/`.

---

## Fine-Tuning Pipeline (`run_sage_finetune.py`)

The final stage consumes the isolated vocal stems and trains a GPT-SoVITS v2 model:

1. **Clip preparation**: Eight curated clips are extracted from `isolated/`, highpassed at 80 Hz, resampled to 32 kHz mono, and written to `train_sage/wavs/`.
2. **Training list**: A pipe-delimited `train.list` maps each WAV path to the experiment name `raphael_sage`, language `en`, and the exact transcript text.
3. **Pretrained model weights**: The pipeline references GPT-SoVITS v2 pretrained checkpoints (`s2G2333k.pth`, `s2D2333k.pth`, `s1bert25hz-5kh-longer` BERT checkpoint), Chinese RoBERTa and HuBERT feature extractors, all under `/opt/gpt-sovits/repo/GPT_SoVITS/pretrained_models/`.
4. **Training execution**: A 5-step process extracts phonemes/BERT features, trains the S2 (semantic-to-mel) and S1 (text-to-semantic) models, and saves custom weights to `/opt/gpt-sovits/custom_weights/`.

---

## Deployment

The pipeline is deployed to `orin-nano` via Ansible playbooks:

- **`mine-sage-dataset.yml`** copies `mine_and_align_sage.py` to `/opt/raphael-tts-dataset/` and executes it using the dataset's dedicated Python venv (`/opt/raphael-tts-dataset/venv/bin/python`).
- **`deploy_raphael_harvester.yml`** provisions the

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 01:07 PM EST.*
