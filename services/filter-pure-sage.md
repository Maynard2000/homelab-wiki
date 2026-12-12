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

Every WAV in `raw/` is opened with Python's `wave` module to measure duration. Clips shorter than **2.2 s** or longer than **12.0 s** are skipped immediately. Surviving clips are transcribed locally using **faster-whisper** (`small.en` model, int8 quantization, CPU-only) with word-level timestamps and VAD (Voice Activity Detection) filtering.

Two regex gates then decide whether a clip is Great Sage speech:

- **`SAGE_START_RE`** — The transcript must *begin* with a known Great Sage phrase: `notice`, `answer`, `confirmed`, `understood`, `report`, `warning`, `affirmative`, `negative`, `acquisition`, `analysis`, `announcement`, `unique skill`, `attained`, `deletion of data`, `receiving thought`, `judging from`, `signs of life`, `the magic of`, `the energy has`, `it appears`, and more.
- **`RIMURU_NOISE_RE`** — The transcript must *not* contain casual/slang words associated with other characters: `gonna`, `wanna`, `dude`, `slime`, `heck`, `crap`, `shabam`, `p-ha`, and similar.

Clips passing both gates are collected as **pure hits**.

### Stage 2 — AI Source Separation

Each pure-hit WAV is fed into the **`audio_separator`** library using the **UVR-MDX-NET-Inst_HQ_3** ONNX model. This AI model splits the audio into stems (vocals, instruments, etc.). Only the vocal stem is kept; instrumental stems are deleted. The vocal stem lands in `isolated/`.

### Stage 3 — Audio Post-Processing (ffmpeg)

The isolated vocal stem is cleaned and normalized via a single `ffmpeg` command:

- **Highpass filter** at 85 Hz — removes low-frequency rumble
- **FFT denoise** (`afftdn=nf=-25`) — reduces broadband background noise
- **Loudness normalization** (`loudnorm=I=-16:TP=-1.5:LRA=7`) — EBU R128 loudness targeting −16 LUFS
- **Resample** to 32 kHz, mono, 16-bit PCM

The cleaned file is saved to `pure_sage/` with a `sage_` prefix. A **`pure_sage_manifest.json`** is written listing every curated clip with its path, duration, and transcript.

### Stage 4 — Acoustic Fingerprinting & Strict Alignment (`mine_and_align_sage.py`)

This script applies deeper quality gates beyond regex matching:

- **Acoustic fingerprinting**: Computes a 50-dimensional feature vector per clip using frame-level RMS energy, spectral band means/stds, spectral centroid, and spectral flatness. A **cosine similarity** check compares each clip against a centroid built from **anchor clips** (8 known-good Great Sage lines: IDs `0008`, `0009`, `0021`, `0026`, `0038`, `0113`, `0134`, `0161`).
- **Quality gates**: Rejects clips with SNR below **18 dB**, reverb ratio above **0.58**, duration outside **1.5–10.5 s**, average Whisper confidence below **0.78**, characters-per-second below **10.0**, or fewer than **3 words**.
- **Cadence normalization**: `normalize_sage_cadence()` standardizes punctuation (e.g., `Notice.` → `Notice,`) and ensures terminal punctuation.

Output: `verified_sage_dataset.json` and `sage_train.list` in `train_sage/`.

### Stage 5 — Fine-Tuning (`run_sage_finetune.py`)

The training script takes verified clips from `isolated/`, applies a final highpass at 80 Hz, resamples to 32 kHz mono, and writes a `train.list` file. It then orchestrates a **5-step GPT-SoVITS v2 fine-tuning** pipeline:

1. Extract phonemes & BERT features
2. Train the semantic (S2) model
3. Train the acoustic (S1) model
4. Export weights
5. Package for inference

Pretrained weights come from `gsv-v2final-pretrained/` (s2G, s2D, s1bert checkpoints) plus Chinese RoBERTa and HuBERT embeddings.

---

## Deployment & Wiring

| Aspect | Detail |
|--------|--------|
| **Host** | `orin-nano` |
| **Python venv** | `/opt/raphael-tts-dataset/venv/` |
| **Ansible playbooks** | `mine-sage-dataset.yml`, `inspect-tts-env.yml` |
| **Execution** | Manual or via Ansible `command` module |

The Ansible playbook **`mine-sage-dataset.yml`** copies `mine_and_align_sage.py` to `orin-nano` and runs it inside the dataset venv. The **`inspect-tts-env.yml`** playbook fetches `curate_refs.py` and `filter_pure_sage.py` from the node for local inspection.

**Data flow:**

```
raw/*.wav → [duration gate] → [regex filter] → [source separation]
→ isolated/*(Vocals)*.wav → [ffmpeg clean] → pure_sage/sage_*.wav
→ [acoustic fingerprint + quality gates] → train_sage/verified_sage_dataset.json
→ [GPT-SoVITS fine-tune] → custom_weights/
```

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **TTS** | Text-to-Speech | The entire pipeline exists to produce a TTS voice model |
| **STT** | Speech-to-Text | faster-whisper transcribes

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 04:44 PM EST.*
