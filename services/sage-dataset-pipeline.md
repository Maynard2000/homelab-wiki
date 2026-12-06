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
   - **`SAGE_START_RE`** — The transcript must *start with* a known Great Sage phrase (e.g., "Notice", "Confirmed", "Answer", "Analysis", "Warning", "Acquisition", "Unique skill", "Deletion of data", "It appears").
   - **`RIMURU_NOISE_RE`** — The transcript must *not* contain casual/human filler words (e.g., "gonna", "dude", "heck", "slime", "awesome", "shabam"). This eliminates clips where Rimuru or background dialogue bleeds in.

4. **Vocal separation** — For each matched clip, loads the **UVR-MDX-NET-Inst_HQ_3** model via the `audio_separator` library. This splits the audio into vocal and instrumental stems. Only the vocal stem is kept; instrumental files are deleted.

5. **Audio cleaning via ffmpeg** — The vocal stem is processed through a three-stage ffmpeg filter chain:
   - `highpass=f=85` — Removes low-frequency rumble below 85 Hz.
   - `afftdn=nf=-25` — FFT-based denoising at −25 dB noise floor.
   - `loudnorm=I=-16:TP=-1.5:LRA=7` — EBU R128 loudness normalization to −16 LUFS with a −1.5 dB true-peak ceiling.
   - Output is resampled to **32 kHz mono, 16-bit PCM** (the format GPT-SoVITS expects).

6. **Manifest** — Writes `pure_sage_manifest.json` to `/opt/raphael-tts-dataset/pure_sage/` with metadata (raw path, duration, transcript, clean file path) for each curated clip.

---

### `run_sage_finetune.py` — Model Finetuning

This script takes the isolated vocal clips and trains a custom GPT-SoVITS v2 voice model.

**Step-by-step:**

1. **Prepare training wavs** — Iterates over a hardcoded `CLIPS` list (8 clips with IDs like `0008`, `0009`, etc.). Each clip is sourced from the isolated directory, re-processed with ffmpeg (`highpass=f=80`, 32 kHz mono PCM), and placed into `train_sage/wavs/`.

2. **Build `train.list`** — Writes a pipe-delimited list file in GPT-SoVITS format: `<wav_path>|<experiment_name>|en|<transcript_text>`. This is the ground-truth alignment file the trainer consumes.

3. **Feature extraction (Step 1/5)** — Runs GPT-SoVITS's data preparation pipeline, extracting phoneme sequences and BERT/HuBERT features. Uses `chinese-roberta-wwm-ext-large` for BERT and `chinese-hubert-base` for HuBERT.

4. **Training steps (2–5)** — The script orchestrates the remaining GPT-SoVITS training stages (S1 semantic token prediction, S2 acoustic model, and vocoder fine-tuning) using the pretrained v2 weights as initialization:
   - `s2G2333k.pth` / `s2D2333k.pth` — Generator and discriminator for the acoustic model.
   - `s1bert25hz-5kh-longer-epoch=12-step=369668.ckpt` — S1 BERT-based semantic model.

5. **Export** — Final checkpoints are written to `/opt/gpt-sovits/custom_weights/`.

All subprocess calls set `PYTHONPATH` to include both the repo root and `GPT_SoVITS/` directory, and run with `cwd` set to the GSV directory.

---

### `mine-sage-dataset.yml` — Ansible Playbook

A lightweight Ansible playbook targeting the `orin-nano` host:

| Task | Action |
|------|--------|
| Copy script | Deploys `mine_and_align_sage.py` to `/opt/raphael-tts-dataset/` |
| Run miner | Executes the script via the dataset venv |
| Show summary | Prints stdout for operator review |

This automates dataset mining and transcript alignment as a repeatable, idempotent operation.

---

## 3. How It's Wired Together

### Data Flow

```
raw/*.wav
    │
    ▼  filter_pure_sage.py
    │  (Whisper → regex → UVR separation → ffmpeg clean)
    ▼
pure_sage/sage_*.wav  +  pure_sage_manifest.json
    │
    ▼  run_sage_finetune.py
    │  (ffmpeg prep → train.list → GPT-SoVITS 5-stage training)
    ▼
train_sage/wavs/  +  train_sage/logs/raphael_sage/
    │
    ▼
/opt/gpt-sovits/custom_weights/  (exported model)
```

### Key Ports & Interfaces

- **No network services** — This is a fully offline, batch-processing pipeline. No ports are opened.
- **GPU access** — Training uses `_CUDA_VISIBLE_DEVICES=0` (single GPU on the Orin Nano).
- **Filesystem contracts** — Scripts communicate purely through directory conventions and the `train.list` / `pure_sage_manifest.json` files.

### Execution Model

| Script | Trigger | Environment |
|--------|---------|-------------|
| `filter_pure_sage.py` | Manual or cron | `/opt/raphael-tts-dataset/venv/bin/python` |
| `run_sage_finetune.py` | Manual | `/opt/gpt-sovits/venv/bin/python3` |
| `mine-sage-dataset.yml` | `ansible-playbook` | Targets `orin-nano`, uses dataset venv |

The two Python scripts use separate virtual environments because their dependencies diverge: the filtering script needs `faster-whisper`, `audio-separator`, and `numpy`, while the finetuning script needs PyTorch, the GPT-SoVITS training stack, and CUDA bindings.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 18:08 UTC.*
