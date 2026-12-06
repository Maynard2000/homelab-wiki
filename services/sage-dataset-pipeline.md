# SAGE Dataset Filtering & Finetuning Pipeline

## Overview

This pipeline builds a custom voice model for **Great Sage** (Raphael's persona from *So I'm a Spider, So What?*) using GPT-SoVITS. It takes raw audio recordings, filters them to isolate only Great Sage–style dialogue, cleans the audio, and then finetunes a pretrained GPT-SoVITS v2 model on the curated dataset. The entire workflow runs on the **Orin Nano** and is orchestrated via Ansible playbooks and standalone Python scripts.

---

## 1. What Is Installed & Configured

| Component | Path / Location | Purpose |
|-----------|----------------|---------|
| Raw dataset directory | `/opt/raphael-tts-dataset/raw/` | Source `.wav` files (unfiltered) |
| Pure SAGE output | `/opt/raphael-tts-dataset/pure_sage/` | Cleaned, isolated vocal clips |
| Isolated stems | `/opt/raphael-tts-dataset/isolated/` | Intermediate vocal/instrumental separation |
| Training directory | `/opt/raphael-tts-dataset/train_sage/` | Final training wavs, logs, and list file |
| Dataset venv | `/opt/raphael-tts-dataset/venv/bin/python` | Python environment for dataset scripts |
| GPT-SoVITS repo | `/opt/gpt-sovits/repo/GPT_SoVITS/` | Model code and pretrained weights |
| GPT-SoVITS venv | `/opt/gpt-sovits/venv/bin/python3` | Python environment for finetuning |
| Custom weights output | `/opt/gpt-sovits/custom_weights/` | Exported finetuned model checkpoints |
| UVR-MDX-NET-Inst_HQ_3 | Loaded via `audio_separator` | Vocal separation ONNX model |
| Whisper `small.en` | Loaded via `faster_whisper` | Speech-to-text transcription |
| Pretrained GSV v2 weights | `pretrained_models/gsv-v2final-pretrained/` | Base model for finetuning |
| BERT & HuBERT | `chinese-roberta-wwm-ext-large`, `chinese-hubert-base` | Feature extraction for training |

---

## 2. What Each Script Does (Plain English)

### `filter_pure_sage.py` — Dataset Filtering & Cleaning

This script answers the question: *"Which raw recordings actually sound like Great Sage?"*

**Step-by-step:**

1. **Duration gate** — Scans all `.wav` files in `raw/`. Discards anything shorter than 2.2 s or longer than 12.0 s (Great Sage lines are short, declarative statements).

2. **Transcription** — Runs Whisper (`small.en`, CPU, int8) on each clip to get text and word-level timestamps.

3. **Regex matching** — Applies two regex filters:
   - **`SAGE_START_RE`** — The transcript must *start with* a known Great Sage phrase (e.g., "Notice", "Confirmed", "Answer", "Analysis", "Warning", "Acquisition", "Skills", "Attained", "It appears").
   - **`RIMURU_NOISE_RE`** — Rejects any clip containing casual/human filler words ("gonna", "dude", "heck", "slime", "shabam", etc.) that would indicate Rimuru or background dialogue rather than Great Sage.

4. **Vocal separation** — For each matched clip, runs `audio_separator` with the UVR-MDX-NET-Inst_HQ_3 ONNX model to split vocals from instrumental/background audio. Only the vocal stem is kept; instrumental stems are deleted.

5. **Audio cleaning via ffmpeg** — The isolated vocal is then processed:
   - High-pass filter at 85 Hz (removes rumble)
   - FFT denoise (`afftdn=nf=-25`)
   - Loudness normalization to −16 LUFS with true-peak ceiling of −1.5 dB
   - Resampled to 32 kHz, mono, 16-bit PCM

6. **Manifest output** — Writes `pure_sage_manifest.json` to `/opt/raphael-tts-dataset/pure_sage/` containing the raw path, clean file path, duration, and transcript for every curated clip.

---

### `run_sage_finetune.py` — Model Finetuning

This script takes the curated dataset and trains a custom GPT-SoVITS v2 voice model.

**Step-by-step:**

1. **Prepare training wavs** — Reads a hardcoded `CLIPS` list (clip IDs and their exact Great Sage transcripts). For each clip, it locates the isolated vocal in `ISO_DIR`, applies a high-pass filter at 80 Hz via ffmpeg, and copies the result to `train_sage/wavs/` as `sage_{id}.wav`.

2. **Build training list** — Writes a `train.list` file in GPT-SoVITS format: `{wav_path}|{experiment_name}|{language}|{transcript}`.

3. **Run GPT-SoVITS training pipeline** — Invokes the GPT-SoVITS training scripts in sequence (5 steps), using:
   - Pretrained S2 generator/discriminator weights (`s2G2333k.pth`, `s2D2333k.pth`)
   - Pretrained S1 BERT checkpoint (`s1bert25hz-5kh-longer-epoch=12-step=369668.ckpt`)
   - BERT features from `chinese-roberta-wwm-ext-large`
   - HuBERT features from `chinese-hubert-base`
   - Base config from `configs/s2.json`
   - CUDA device 0, full precision (`is_half: False`)

4. **Export weights** — Final checkpoints land in `/opt/gpt-sovits/custom_weights/`.

---

### `mine-sage-dataset.yml` — Ansible Playbook

A lightweight Ansible playbook that:
1. Copies `mine_and_align_sage.py` to the Orin Nano at `/opt/raphael-tts-dataset/`
2. Executes it using the dataset venv
3. Prints the mining summary to stdout

This handles the initial dataset acquisition phase — mining raw audio sources and aligning transcripts before the filtering pipeline takes over.

---

## 3. How It's Wired Together

### Data Flow

```
raw/*.wav
    │
    ▼  filter_pure_sage.py
    ├── Duration filter (2.2–12.0 s)
    ├── Whisper transcription
    ├── Regex gate (SAGE_START_RE ✓, RIMURU_NOISE_RE ✗)
    ├── UVR vocal separation → isolated/
    └── ffmpeg clean → pure_sage/sage_*.wav + manifest.json
    │
    ▼  run_sage_finetune.py
    ├── ffmpeg highpass → train_sage/wavs/sage_*.wav
    ├── Build train.list
    └── GPT-SoVITS v2 finetune (5 steps)
            │
            ▼
        /opt/gpt-sovits/custom_weights/
```

### Key Technical Details

| Aspect | Detail |
|--------|--------|
| **Hardware** | Orin Nano (CUDA GPU for training, CPU for Whisper inference) |
| **Audio format** | 32 kHz, mono, 16-bit PCM WAV throughout |
| **Separation model** | UVR-MDX-NET-Inst_HQ_3 (ONNX, loaded via `audio_separator` library) |
| **ASR model** | Whisper `small.en`, int8 quantized, CPU-only, VAD filter enabled |
| **Training precision** | Full precision (`is_half: False`) |
| **Experiment name** | `raphael_sage` |
| **Logs** | `/opt/raphael-tts-dataset/train_sage/logs/raphael_sage/` |
| **PYTHONPATH** | Set to include both `/opt/gpt-sovits/repo` and `GPT_SoVITS/` subdirectory |

### Environment Isolation

Two separate Python virtual environments prevent dependency conflicts:
- **Dataset venv** (`/opt/raphael-tts-dataset/venv/`) — hosts `faster_whisper`, `audio_separator`, `numpy`
- **GPT-SoVITS venv** (`/opt/gpt-sovits/venv/`) — hosts PyTorch, GPT-SoVITS training dependencies

The Ansible playbook (`mine-sage-dataset.yml`) targets `hosts: orin-nano` with `gather_facts: false`, keeping execution minimal and fast.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 20:05 UTC.*
