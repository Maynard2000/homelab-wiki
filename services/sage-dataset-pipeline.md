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

2. **Transcription** — Runs Whisper (`small.en`, CPU, int8) on each surviving clip with word-level timestamps and VAD filtering. Collects the full transcript text.

3. **Regex filtering** — Applies two regex gates:
   - **`SAGE_START_RE`** — The transcript must *start with* a Great Sage signature phrase: `notice`, `answer`, `confirmed`, `understood`, `report`, `warning`, `affirmative`, `analysis`, `announcement`, `unique skill`, `attained`, `deletion of data`, `it appears`, etc.
   - **`RIMURU_NOISE_RE`** — The transcript must *not* contain casual/human filler words: `gonna`, `wanna`, `dude`, `yeah`, `slime`, `heck`, `crap`, etc. This eliminates clips where Rimuru or other characters are speaking.

4. **Vocal separation** — For each matched clip, loads the **UVR-MDX-NET-Inst_HQ_3** ONNX model via the `audio_separator` library. Separates the clip into vocal and instrumental stems. Keeps only the vocal stem; deletes the instrumental.

5. **Audio cleaning via ffmpeg** — Runs a three-stage audio filter chain on the isolated vocal:
   - `highpass=f=85` — Removes sub-bass rumble below 85 Hz
   - `afftdn=nf=-25` — FFT-based noise reduction at −25 dB floor
   - `loudnorm=I=-16:TP=-1.5:LRA=7` — EBU R128 loudness normalization to −16 LUFS with −1.5 dBTP true-peak ceiling

   Output format: **32 kHz, mono, 16-bit PCM WAV** — the standard input format for GPT-SoVITS.

6. **Manifest generation** — Writes `pure_sage_manifest.json` containing each clip's raw path, clean file path, duration, and transcript.

---

### `run_sage_finetune.py` — Model Finetuning

This script takes curated vocal clips and finetunes the GPT-SoVITS v2 model. It operates in a **5-step pipeline**:

1. **Prepare training wavs** — Copies specific isolated clips (identified by clip IDs like `0008`, `0009`, etc.) from `isolated/` into `train_sage/wavs/`, applying a `highpass=f=80` filter and converting to 32 kHz mono PCM. Writes a `train.list` file in GPT-SoVITS format: `path|experiment_name|language|transcript_text`.

2. **Extract phonemes & BERT features** — Runs GPT-SoVITS's data preparation with BERT (`chinese-roberta-wwm-ext-large`) and HuBERT (`chinese-hubert-base`) for feature extraction. Uses the s2G pretrained weights and `s2.json` config.

3. **Finetune Stage 1 (s1)** — Trains the BERT-based text encoder using the pretrained `s1bert25hz-5kh-longer-epoch=12-step=369668.ckpt` checkpoint.

4. **Finetune Stage 2 (s2)** — Trains the VITS-based acoustic model using pretrained `s2G2333k.pth` and `s2D2333k.pth` checkpoints.

5. **Export weights** — Copies final checkpoints to `/opt/gpt-sovits/custom_weights/`.

All steps run via `subprocess` with `PYTHONPATH` set to include both the repo root and `GPT_SoVITS/` directory, using the dedicated GPT-SoVITS venv at `/opt/gpt-sovits/venv/bin/python3`.

---

### `mine-sage-dataset.yml` — Ansible Orchestration

A single-play Ansible playbook targeting the `orin-nano` host:

| Task | Action |
|------|--------|
| Copy script | Deploys `mine_and_align_sage.py` to `/opt/raphael-tts-dataset/` with `0755` permissions |
| Run miner | Executes the script via the dataset venv (`/opt/raphael-tts-dataset/venv/bin/python`) |
| Show summary | Prints the script's stdout for operator review |

---

## 3. How It's Wired Together

### Data Flow

```
raw/*.wav
    │
    ▼  filter_pure_sage.py
    │  (duration gate → Whisper → regex → UVR separation → ffmpeg clean)
    │
    ├──► isolated/  (vocal stems, intermediate)
    ├──► pure_sage/  (cleaned clips + manifest)
    │
    ▼  run_sage_finetune.py
    │  (select clips → ffmpeg → train.list → GSV v2 finetune)
    │
    ├──► train_sage/wavs/  (final training audio)
    ├──► train_sage/logs/raphael_sage/  (training logs)
    └──► /opt/gpt-sovits/custom_weights/  (exported checkpoints)
```

### Key Environment Details

- **Two separate Python venvs** isolate dependencies: the dataset venv (`/opt/raphael-tts-dataset/venv/`) handles Whisper, audio-separator, and numpy; the GPT-SoVITS venv (`/opt/gpt-sovits/venv/`) handles PyTorch and model training.
- **No systemd units or network ports** — both scripts are run manually or via Ansible. There is no persistent service; this is a batch pipeline.
- **GPU usage** — The finetuning script sets `_CUDA_VISIBLE_DEVICES=0` and `is_half=False` (full precision), indicating it runs on the Orin Nano's integrated GPU.
- **Pretrained model paths** are all relative to `GSV_DIR` (`/opt/gpt-sovits/repo/GPT_SoVITS/`), keeping the repo self-contained.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 23:59 UTC.*
