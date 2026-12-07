# SAGE Dataset Filtering & Finetuning Pipeline

## Overview

This pipeline builds a custom voice model for **Great Sage** (Raphael's persona from *So I'm a Spider, So What?*) using GPT-SoVITS v2. It takes raw audio recordings, filters them to isolate only Great Sage–style dialogue, cleans the audio, and then finetunes a pretrained GPT-SoVITS v2 model on the curated dataset. The entire workflow runs on the **Orin Nano** and is orchestrated via Ansible playbooks and standalone Python scripts.

---

## 1. What Is Installed & Configured

| Component | Path / Location | Purpose |
|-----------|----------------|---------|
| Raw dataset directory | `/opt/raphael-tts-dataset/raw/` | Source `.wav` files (unfiltered) |
| Pure SAGE output | `/opt/raphael-tts-dataset/pure_sage/` | Cleaned, isolated vocal clips + `pure_sage_manifest.json` |
| Isolated stems | `/opt/raphael-tts-dataset/isolated/` | Intermediate vocal/instrumental separation |
| Training directory | `/opt/raphael-tts-dataset/train_sage/` | Final training wavs, logs, and `train.list` |
| Dataset venv | `/opt/raphael-tts-dataset/venv/bin/python` | Python environment for dataset scripts |
| GPT-SoVITS repo | `/opt/gpt-sovits/repo/GPT_SoVITS/` | Model code and pretrained weights |
| GPT-SoVITS venv | `/opt/gpt-sovits/venv/bin/python3` | Python environment for finetuning |
| Custom weights output | `/opt/gpt-sovits/custom_weights/` | Exported finetuned model checkpoints |
| UVR-MDX-NET-Inst_HQ_3 | Loaded via `audio_separator` | Vocal separation ONNX model |
| Whisper `small.en` | Loaded via `faster_whisper` | Speech-to-text transcription (CPU, int8) |
| Pretrained GSV v2 weights | `pretrained_models/gsv-v2final-pretrained/` | Base model for finetuning (s1, s2G, s2D checkpoints) |
| BERT | `pretrained_models/chinese-roberta-wwm-ext-large` | Feature extraction for training |
| HuBERT | `pretrained_models/chinese-hubert-base` | Feature extraction for training |
| Ansible playbook | `mine-sage-dataset.yml` | Deploys and runs the dataset mining script on `orin-nano` |

---

## 2. What Each Script Does (Plain English)

### `filter_pure_sage.py` — Dataset Filtering & Cleaning

This script answers the question: *"Which raw recordings actually sound like Great Sage?"*

**Step-by-step:**

1. **Duration gate** — Scans all `.wav` files in `raw/`. Discards anything shorter than 2.2 s or longer than 12.0 s (Great Sage lines are short, declarative statements).

2. **Transcription** — Runs Whisper (`small.en`, CPU, int8) on each surviving clip with word-level timestamps and VAD filtering enabled. Collects the full transcript text.

3. **Regex classification** — Applies two regex filters:
   - **`SAGE_START_RE`** — The transcript must *start with* a Great Sage signature phrase: `notice`, `answer`, `confirmed`, `understood`, `report`, `warning`, `affirmative`, `analysis`, `announcement`, `skills`, `attained`, `deletion of data`, `it appears`, etc.
   - **`RIMURU_NOISE_RE`** — The transcript must *not* contain casual/human filler words: `gonna`, `wanna`, `dude`, `yeah`, `heck`, `slime`, `awesome`, etc. This eliminates clips where Rimuru or other characters bleed in.

4. **Vocal separation** — For each matched clip, loads the **UVR-MDX-NET-Inst_HQ_3** ONNX model via the `audio_separator` library and splits the audio into vocal and instrumental stems. Only the vocal stem is kept; the instrumental file is deleted.

5. **Audio cleaning via ffmpeg** — The isolated vocal is then processed through a three-stage ffmpeg filter chain:
   - `highpass=f=85` — Removes sub-bass rumble below 85 Hz
   - `afftdn=nf=-25` — FFT-based denoising at −25 dB noise floor
   - `loudnorm=I=-16:TP=-1.5:LRA=7` — EBU R128 loudness normalization to −16 LUFS with a −1.5 dBTP ceiling

   Output is resampled to **32 kHz mono, 16-bit PCM** — the format GPT-SoVITS expects.

6. **Manifest generation** — Writes `pure_sage_manifest.json` containing each clip's raw path, clean file path, duration, and transcript.

### `run_sage_finetune.py` — Model Finetuning

This script takes curated vocal clips and finetunes the GPT-SoVITS v2 model.

1. **Prepare training wavs** — Copies specific isolated clips (identified by clip IDs like `0008`, `0009`, etc.) into `train_sage/wavs/`, applying a `highpass=f=80` filter and resampling to 32 kHz mono PCM.

2. **Build `train.list`** — Generates a pipe-delimited training manifest in the format `filepath|experiment_name|language|transcript_text`. Each line maps a wav file to its ground-truth text.

3. **Run GPT-SoVITS pipeline** — Executes the GPT-SoVITS training steps as subprocesses from within the repo directory, setting `PYTHONPATH` to include both the repo root and `GPT_SoVITS/`. The pipeline uses:
   - **s1bert checkpoint** (`s1bert25hz-5kh-longer-epoch=12-step=369668.ckpt`) as the semantic token model
   - **s2G** (`s2G2333k.pth`) and **s2D** (`s2D2333k.pth`) as the acoustic model and discriminator
   - **BERT** (`chinese-roberta-wwm-ext-large`) for text feature extraction
   - **HuBERT** (`chinese-hubert-base`) for audio feature extraction
   - Config: `configs/s2.json`, version `v2`, full precision (`is_half=False`), single GPU (`CUDA_VISIBLE_DEVICES=0`)

4. **Export weights** — Final checkpoints are written to `/opt/gpt-sovits/custom_weights/`.

### `mine-sage-dataset.yml` — Ansible Orchestration

A simple playbook targeting the `orin-nano` host:

1. **Copy** `mine_and_align_sage.py` to `/opt/raphael-tts-dataset/`
2. **Execute** it using the dataset venv (`/opt/raphael-tts-dataset/venv/bin/python`)
3. **Display** the mining summary from stdout

---

## 3. How It's Wired Together

### Data Flow

```
raw/*.wav
    │
    ▼  filter_pure_sage.py
    │  ├─ Duration gate (2.2–12.0s)
    │  ├─ Whisper transcription
    │  ├─ Regex: SAGE_START_RE ✓ + RIMURU_NOISE_RE ✗
    │  ├─ UVR-MDX-NET vocal separation → isolated/
    │  └─ ffmpeg clean → pure_sage/sage_*.wav + manifest
    │
    ▼  run_sage_finetune.py
    │  ├─ ffmpeg prep → train_sage/wavs/sage_*.wav
    │  ├─ Build train.list (path|exp|lang|text)
    │  └─ GPT-SoVITS v2 finetune (s1 + s2G + s2D)
    │
    ▼
custom_weights/  (deployable model)
```

### Key Ports & Interfaces

- **No network services** — This is a fully offline, batch-processing pipeline. No ports are opened.
- **GPU access** — Finetuning uses `CUDA_VISIBLE_DEVICES=0` on the Orin Nano's integrated GPU.
- **Inter-script contract** — `filter_pure_sage.py` writes `pure_sage_manifest.json`; `run_sage_finetune.py` reads from the `isolated/` directory using a hardcoded clip ID list. The manifest serves as an audit trail but the finetune script references isolated stems directly by naming convention (`raphael_{id}_(Vocals)_UVR-MDX-NET-Inst_HQ_3.wav`).

### Deployment Model

The Ansible playbook (`mine-sage-dataset.yml`) handles remote deployment to the Orin Nano. The Python scripts themselves are invoked manually or via the playbook. Both scripts use their respective virtual environments (`/opt/raphael-tts-dataset/venv/` for dataset work, `/opt/gpt-sovits/venv/` for training) to isolate dependencies — the dataset venv needs `faster-whisper`, `audio-separator`, and `numpy`; the training venv needs PyTorch and the full GPT-SoVITS stack.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 11:23 PM EST.*
