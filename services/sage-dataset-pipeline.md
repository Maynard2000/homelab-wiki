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

3. **Regex filtering** — Applies two regex gates:
   - **`SAGE_START_RE`** — The transcript must *start with* a Great Sage signature phrase: `notice`, `answer`, `confirmed`, `understood`, `report`, `warning`, `affirmative`, `analysis`, `announcement`, `unique skill`, `attained`, `deletion of data`, `it appears`, etc.
   - **`RIMURU_NOISE_RE`** — The transcript must *not* contain casual/human filler words: `gonna`, `wanna`, `dude`, `yeah`, `slime`, `heck`, `crap`, etc. This eliminates clips where Rimuru or other characters bleed in.

4. **Vocal separation** — For each matched clip, loads the **UVR-MDX-NET-Inst_HQ_3** ONNX model via the `audio_separator` library and separates vocals from background music/noise. The instrumental stem is deleted; only the vocal stem is kept.

5. **Audio cleaning via ffmpeg** — Each isolated vocal is processed through a three-stage ffmpeg filter chain:
   - `highpass=f=85` — Removes sub-bass rumble below 85 Hz
   - `afftdn=nf=-25` — FFT-based denoise at −25 dB noise floor
   - `loudnorm=I=-16:TP=-1.5:LRA=7` — EBU R128 loudness normalization to −16 LUFS with −1.5 dBTP ceiling

   Output is resampled to **32 kHz mono, 16-bit PCM** (the format GPT-SoVITS expects).

6. **Manifest generation** — Writes `pure_sage_manifest.json` containing each clip's raw path, clean file path, duration, and transcript.

### `run_sage_finetune.py` — Model Finetuning

This script takes curated vocal clips and finetunes the GPT-SoVITS v2 model.

1. **Data preparation** — Reads a hardcoded list of 8 canonical Great Sage clips (IDs `0008` through `0161`). Each isolated vocal is re-processed with ffmpeg (`highpass=f=80`, 32 kHz mono PCM) and copied into `train_sage/wavs/`. A `train.list` file is generated in GPT-SoVITS format: `filepath|experiment_name|language|transcript`.

2. **Feature extraction** — Runs GPT-SoVITS's data preparation pipeline, extracting phonemes and BERT/HuBERT features from the training wavs. Uses `chinese-roberta-wwm-ext-large` for BERT and `chinese-hubert-base` for HuBERT.

3. **Training** — Finetunes from pretrained v2 checkpoints:
   - **s1bert** (`s1bert25hz-5kh-longer-epoch=12-step=369668.ckpt`) — BERT-based text encoder
   - **s2G** (`s2G2333k.pth`) — Semantic-to-mel generator
   - **s2D** (`s2D2333k.pth`) — Semantic-to-mel discriminator

   Training runs in full precision (`is_half=False`) on CUDA device 0, with experiment name `raphael_sage` and logs written to `train_sage/logs/raphael_sage/`.

4. **Weight export** — Final checkpoints are exported to `/opt/gpt-sovits/custom_weights/`.

### `mine-sage-dataset.yml` — Ansible Orchestration

A simple Ansible playbook targeting the `orin-nano` host:

1. Copies `mine_and_align_sage.py` to `/opt/raphael-tts-dataset/`
2. Executes it using the dataset venv
3. Prints the mining summary output

---

## 3. How It's Wired Together

### Data Flow

```
raw/*.wav
    │
    ▼  filter_pure_sage.py
    ├── Duration gate (2.2–12.0s)
    ├── Whisper transcription (small.en, CPU int8)
    ├── Regex match (SAGE_START_RE ✓, RIMURU_NOISE_RE ✗)
    ├── UVR-MDX-NET vocal separation → isolated/
    ├── ffmpeg clean (highpass, denoise, loudnorm, 32kHz mono)
    └── pure_sage/pure_sage_manifest.json
            │
            ▼  run_sage_finetune.py
            ├── ffmpeg re-clean → train_sage/wavs/
            ├── train.list generation
            ├── BERT + HuBERT feature extraction
            ├── Finetune s1 + s2G + s2D from pretrained v2
            └── custom_weights/ (exported checkpoints)
```

### Key Ports & Environments

| Aspect | Detail |
|--------|--------|
| **Python envs** | Two isolated venvs: dataset scripts use `/opt/raphael-tts-dataset/venv/`, finetuning uses `/opt/gpt-sovits/venv/` |
| **PYTHONPATH** | Set to `/opt/gpt-sovits/repo:/opt/gpt-sovits/repo/GPT_SoVITS` during finetuning steps |
| **CUDA** | Finetuning targets device `0` via `_CUDA_VISIBLE_DEVICES=0` |
| **ffmpeg** | System-level binary invoked via `subprocess.run` for all audio processing |
| **Deployment** | Ansible playbook `mine-sage-dataset.yml` pushes scripts to `orin-nano` and executes them remotely |

### Directory Dependencies

The pipeline is strictly sequential: `raw/` feeds `filter_pure_sage.py`, which populates `isolated/` and `pure_sage/`. The finetuning script reads from `isolated/` (using a specific naming convention: `raphael_{id}_(Vocals)_UVR-MDX-NET-Inst_HQ_3.wav`), writes to `train_sage/`, and exports final weights to `custom_weights/`. Each stage is idempotent — directories are created with `mkdir(parents=True, exist_ok=True)` and ffmpeg uses `-y` to overwrite.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 08:12 AM EST.*
