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

Every WAV in `raw/` is opened with Python's `wave` module. Clips shorter than **2.2 s** or longer than **12.0 s** are skipped immediately. This eliminates trailing silence, overlapping dialogue, and fragments too short for meaningful phoneme extraction.

### 2. Speech-to-Text Transcription

Surviving clips are transcribed locally using `faster-whisper` (model `small.en`, int8 quantization, CPU-only). The model runs with `word_timestamps=True` and `vad_filter=True`, returning both a full transcript string and a list of per-word timing dicts (`word`, `start`, `end`).

### 3. Character Authenticity Filter

Two regex gates decide whether a clip is "pure Great Sage":

- **`SAGE_START_RE`** — The transcript must *begin* with a canonical Great Sage utterance keyword: `notice`, `answer`, `confirmed`, `understood`, `report`, `warning`, `affirmative`, `negative`, `unique skill`, `skills`, `attained`, `creating`, `deletion of data`, `receiving thought`, `judging from`, `signs of life`, `the magic of`, `the energy has`, `it appears`, and others.
- **`RIMURU_NOISE_RE`** — The transcript must *not* contain casual/human noise words: `gonna`, `wanna`, `dude`, `yeah`, `slime`, `baldi`, `shabam`, `heck`, `crap`, and similar. This rejects clips where Rimuru or another character bleeds into the Sage's dialogue.

Only clips that pass **both** gates are promoted to the isolation stage.

### 4. AI Source Separation

Matched clips are fed to `audio_separator` using the **UVR-MDX-NET-Inst_HQ_3** ONNX model. This AI model splits each WAV into instrumental and vocal stems. The script keeps only the file whose name contains `vocals`; all other outputs are deleted. Vocal stems land in `/opt/raphael-tts-dataset/isolated/`.

### 5. Audio Normalization (ffmpeg)

Each isolated vocal stem is post-processed with a single `ffmpeg` invocation:

- **Highpass filter** at 85 Hz — removes rumble and low-frequency noise.
- **FFT denoise** (`afftdn=nf=-25`) — spectral noise reduction.
- **Loudness normalization** (`loudnorm=I=-16:TP=-1.5:LRA=7`) — EBU R128 compliant loudness targeting −16 LUFS.
- **Output format** — 32 kHz, mono, 16-bit PCM WAV.

Cleaned files are written to `/opt/raphael-tts-dataset/pure_sage/` with a `sage_` prefix. A JSON manifest (`pure_sage_manifest.json`) records each clip's source path, duration, and transcript.

---

## Acoustic Fingerprinting & Alignment (`mine_and_align_sage.py`)

Deployed via the `mine-sage-dataset.yml` Ansible playbook, this script performs a deeper quality pass:

- **Acoustic fingerprinting** — Computes a 50-dimensional vector per clip using 25 ms Hann-windowed frames, 10 ms hop. Features include per-band log-spectrum means and standard deviations (24 bands), spectral centroid, spectral flatness, SNR estimate (85th vs 12th percentile RMS), and a reverb ratio (50th vs 85th percentile).
- **Anchor matching** — Eight known Great Sage clip IDs (`0008`, `0009`, `0021`, `0026`, `0038`, `0113`, `0134`, `0161`) serve as reference anchors. New clips are cosine-similarity compared against these anchors to verify vocal consistency.
- **Cadence normalization** — Leading keywords like "Notice." are rewritten to "Notice, " for consistent TTS punctuation. Trailing punctuation is enforced.
- **Output** — Writes `verified_sage_dataset.json` and `sage_train.list` into `/opt/raphael-tts-dataset/train_sage/`.

---

## Downstream: GPT-SoVITS Fine-Tuning

`run_sage_finetune.py` consumes the verified clips and drives a five-stage GPT-SoVITS v2 training run:

1. **Phoneme & BERT feature extraction** — Uses `chinese-roberta-wwm-ext-large` and `chinese-hubert-base` pretrained models.
2. **S2 (semantic) model training** — Fine-tunes from `s2G2333k.pth` / `s2D2333k.pth` pretrained weights.
3. **S1 (prosody) model training** — Fine-tunes from `s1bert25hz-5kh-longer` checkpoint.
4. **Export** — Final weights saved to `/opt/gpt-sovits/custom_weights/`.

All training runs on `orin-nano` with `CUDA_VISIBLE_DEVICES=0`, using the dedicated venv at `/opt/gpt-sovits/venv/bin/python3`.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 09:52 PM EST.*
