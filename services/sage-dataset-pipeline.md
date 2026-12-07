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

3. **Regex filtering** — Applies two opposing regex patterns:
   - **`SAGE_START_RE`** — The transcript must *start with* a Great Sage signature phrase: `notice`, `answer`, `confirmed`, `understood`, `report`, `warning`, `affirmative`, `analysis`, `announcement`, `unique skill`, `deletion of data`, `it appears`, etc.
   - **`RIMURU_NOISE_RE`** — The transcript must *not* contain casual/human filler words: `gonna`, `wanna`, `dude`, `heck`, `slime`, `baldi`, `shabam`, etc. This eliminates clips where Rimuru (or background dialogue) bleeds in.

4. **Vocal separation** — For each matched clip, loads the **UVR-MDX-NET-Inst_HQ_3** model via the `audio_separator` library and splits the audio into vocal and instrumental stems. Only the vocal stem is kept; the instrumental file is deleted.

5. **Audio cleaning via ffmpeg** — The isolated vocal is then processed through a three-stage ffmpeg filter chain:
   - `highpass=f=85` — Removes low-frequency rumble/noise below 85 Hz.
   - `afftdn=nf=-25` — FFT-based denoise at −25 dB noise floor.
   - `loudnorm=I=-16:TP=-1.5:LRA=7` — EBU R128 loudness normalization to −16 LUFS with a −1.5 dB true-peak ceiling.
   - Output is resampled to **32 kHz mono, 16-bit PCM** (the format GPT-SoVITS expects).

6. **Manifest generation** — Writes `pure_sage_manifest.json` containing each curated clip's raw path, clean file path, duration, and transcript.

### `run_sage_finetune.py` — Model Finetuning

This script takes the curated vocal clips and finetunes GPT-SoVITS v2 to produce a Great Sage voice model.

**Step-by-step:**

1. **Clip selection** — Uses a hardcoded list of 8 specific clip IDs (e.g., `0008`, `0009`, `0021`) with their exact Great Sage transcripts. Each clip is sourced from the isolated stems directory as `raphael_{id}_(Vocals)_UVR-MDX-NET-Inst_HQ_3.wav`.

2. **Audio preparation** — Runs ffmpeg on each clip with a highpass filter at 80 Hz, resamples to 32 kHz mono 16-bit PCM, and writes to `train_sage/wavs/`.

3. **Training list generation** — Builds `train.list` in GPT-SoVITS format: each line is `{wav_path}|{experiment_name}|en|{transcript_text}`.

4. **Feature extraction (Step 1/5)** — Invokes GPT-SoVITS's data preparation pipeline with:
   - BERT pretrained from `chinese-roberta-wwm-ext-large`
   - HuBERT from `chinese-hubert-base`
   - Pretrained s2G weights (`s2G2333k.pth`)
   - s2 config from `configs/s2.json`
   - Full precision (`is_half: False`), version `v2`

5. **Training steps (2–5)** — The script continues through the remaining GPT-SoVITS finetuning stages (S2 acoustic model training, S1 BERT training, etc.), writing logs to `train_sage/logs/raphael_sage/` and exporting final weights to `/opt/gpt-sovits/custom_weights/`.

### `mine-sage-dataset.yml` — Ansible Orchestration

A lightweight Ansible playbook targeting the `orin-nano` host that:

1. Copies `mine_and_align_sage.py` to `/opt/raphael-tts-dataset/` on the Orin Nano.
2. Executes it using the dataset venv (`/opt/raphael-tts-dataset/venv/bin/python`).
3. Prints the mining summary output for review.

---

## 3. How It's Wired Together

### Data Flow

```
raw/*.wav
    │
    ▼  filter_pure_sage.py
    │  (duration gate → Whisper → regex → UVR separation → ffmpeg clean)
    │
    ├──► isolated/  (intermediate vocal stems)
    ├──► pure_sage/  (cleaned clips + manifest)
    │
    ▼  run_sage_finetune.py
    │  (clip selection → ffmpeg prep → train.list → GPT-SoVITS pipeline)
    │
    ├──► train_sage/wavs/  (final training wavs)
    ├──► train_sage/train.list  (training manifest)
    ├──► train_sage/logs/raphael_sage/  (training logs)
    │
    ▼
custom_weights/  (exported finetuned checkpoints)
```

### Key Technical Details

| Aspect | Detail |
|--------|--------|
| **Target hardware** | Orin Nano (CPU inference for Whisper int8; GPU for finetuning via `_CUDA_VISIBLE_DEVICES=0`) |
| **Audio format** | 32 kHz, mono, 16-bit PCM WAV throughout the pipeline |
| **Transcription model** | `faster_whisper` with `small.en` on CPU, int8 quantization, VAD filter enabled |
| **Separation model** | UVR-MDX-NET-Inst_HQ_3 (ONNX format, loaded via `audio_separator` library) |
| **Pretrained base** | GPT-SoVITS v2 final pretrained (`s1bert25hz-5kh-longer-epoch=12-step=369668.ckpt`, `s2G2333k.pth`, `s2D2333k.pth`) |
| **Feature extractors** | BERT (`chinese-roberta-wwm-ext-large`) + HuBERT (`chinese-hubert-base`) |
| **Python environments** | Two separate venvs — one for dataset scripts, one for GPT-SoVITS finetuning |
| **PYTHONPATH** | Set to `{REPO_ROOT}:{GSV_DIR}` during finetuning subprocess calls |
| **Deployment** | Ansible playbook copies and executes mining scripts; finetuning is run manually or via direct invocation |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 06:00 AM EST.*
