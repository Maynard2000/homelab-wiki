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
   - **`SAGE_START_RE`** — The transcript must *start with* a known Great Sage phrase (e.g., "Notice", "Confirmed", "Answer", "Analysis", "Warning", "Acquisition", "Skills attained", etc.).
   - **`RIMURU_NOISE_RE`** — The transcript must *not* contain casual/human filler words ("gonna", "dude", "yeah", "slime", "heck", etc.) that would indicate a non-SAGE speaker.

4. **Vocal separation** — Matched clips are passed through `audio_separator` using the UVR-MDX-NET-Inst_HQ_3 model to strip background music/effects, keeping only the vocal stem.

5. **Audio normalization** — The isolated vocal is processed with `ffmpeg`:
   - Highpass filter at 85 Hz (remove rumble)
   - FFT denoise (`afftdn=nf=-25`)
   - Loudness normalization to −16 LUFS, true peak −1.5 dB, LRA 7
   - Resampled to 32 kHz mono, 16-bit PCM

6. **Manifest output** — Writes `pure_sage_manifest.json` with metadata (filename, duration, transcript, clean file path) for downstream use.

### `run_sage_finetune.py` — Model Finetuning

This script takes the curated clips and finetunes GPT-SoVITS v2 to produce a Great Sage voice model.

**Step-by-step:**

1. **Prepare training wavs** — Copies specific isolated clips (identified by ID like `0008`, `0009`, etc.) into `train_sage/wavs/`, applying a final highpass at 80 Hz and resampling to 32 kHz mono.

2. **Build training list** — Creates a `train.list` file in GPT-SoVITS format: `path|speaker|language|transcript`.

3. **Run 5-stage finetuning pipeline** (via `run_step` helper that sets `PYTHONPATH` and runs commands from the GSV directory):
   - **[1/5]** Extract phonemes & BERT features
   - **[2/5]** Extract HuBERT features
   - **[3/5]** Train S2 (semantic/acoustic model)
   - **[4/5]** Train S2D (discriminator)
   - **[5/5]** Export final weights to `/opt/gpt-sovits/custom_weights/`

4. **Pretrained model references** — Uses the full v2 pretrained stack: `s2G2333k.pth`, `s2D2333k.pth`, `s1bert25hz` checkpoint, Chinese RoBERTa, and Chinese HuBERT.

### `mine-sage-dataset.yml` — Ansible Playbook

Deploys and executes the dataset mining script on the Orin Nano:

- Copies `mine_and_align_sage.py` to the dataset root
- Runs it using the dataset venv
- Prints the mining summary output

---

## 3. How It's Wired Together

### Data Flow

```
raw/*.wav
    │
    ▼ (filter_pure_sage.py)
    ├── Duration filter (2.2–12s)
    ├── Whisper transcription
    ├── Regex match (SAGE phrases, no noise)
    ├── UVR vocal separation → isolated/
    ├── ffmpeg normalize → pure_sage/sage_*.wav
    └── pure_sage_manifest.json
            │
            ▼ (run_sage_finetune.py)
            ├── Copy to train_sage/wavs/
            ├── Build train.list
            └── GPT-SoVITS 5-stage finetune
                    │
                    ▼
                /opt/gpt-sovits/custom_weights/
```

### Key Ports & Paths

| Resource | Path |
|----------|------|
| Training list | `/opt/raphael-tts-dataset/train_sage/train.list` |
| Experiment logs | `/opt/raphael-tts-dataset/train_sage/logs/raphael_sage/` |
| S2 config | `GPT_SoVITS/configs/s2.json` |
| Exported weights | `/opt/gpt-sovits/custom_weights/` |

### Deployment Model

- **No systemd units** — These are run manually or via Ansible (`mine-sage-dataset.yml`).
- **Single GPU** — `_CUDA_VISIBLE_DEVICES=0` ensures finetuning uses one GPU.
- **CPU inference for Whisper** — Transcription uses `device="cpu"` with `int8` quantization, keeping GPU free for training.
- **Two separate venvs** — Dataset scripts use `/opt/raphael-tts-dataset/venv/`; finetuning uses `/opt/gpt-sovits/venv/`, isolating dependencies (e.g., `faster_whisper` + `audio_separator` vs. PyTorch + GPT-SoVITS internals).

### Training Clips (Hardcoded)

The finetuning script references 8 specific clips with known Great Sage lines, including skill acquisitions, analysis confirmations, and damage reports — all short, authoritative statements that define the character's voice.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 18:00 UTC.*
