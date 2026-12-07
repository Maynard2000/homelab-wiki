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

3. **Regex matching** — Applies two regex filters:
   - **`SAGE_START_RE`** — The transcript must *start with* a Great Sage signature phrase: `notice`, `answer`, `confirmed`, `understood`, `report`, `warning`, `affirmative`, `analysis`, `announcement`, `unique skill`, `attained`, `deletion of data`, `it appears`, etc.
   - **`RIMURU_NOISE_RE`** — The transcript must *not* contain casual/human filler words: `gonna`, `wanna`, `dude`, `yeah`, `heck`, `crap`, `slime`, `shabam`, etc. This eliminates clips where Rimuru (or background dialogue) bleeds in.

4. **Vocal separation** — For each matched clip, loads the **UVR-MDX-NET-Inst_HQ_3** ONNX model via the `audio_separator` library. Separates the file into vocal and instrumental stems in `isolated/`. Keeps only the vocal stem; deletes the instrumental.

5. **Audio cleaning via ffmpeg** — Runs a three-stage audio filter chain on the isolated vocal:
   - `highpass=f=85` — Removes sub-bass rumble below 85 Hz.
   - `afftdn=nf=-25` — FFT-based denoise at −25 dB noise floor.
   - `loudnorm=I=-16:TP=-1.5:LRA=7` — EBU R128 loudness normalization to −16 LUFS with −1.5 dB true-peak ceiling.
   - Output format: **32 kHz, mono, 16-bit PCM WAV** — the sample rate and format GPT-SoVITS v2 expects.

6. **Manifest generation** — Writes `pure_sage_manifest.json` containing each curated clip's raw path, clean file path, duration, and transcript. This manifest is the authoritative record of what made it into training.

### `run_sage_finetune.py` — Model Finetuning

This script takes the curated clips and finetunes GPT-SoVITS v2 on them.

1. **Clip selection** — Uses a hardcoded `CLIPS` list of 8 specific clip IDs (e.g., `0008`, `0009`, `0021`) with their exact transcripts. These are pulled from the `isolated/` directory using the UVR naming convention (`raphael_{id}_(Vocals)_UVR-MDX-NET-Inst_HQ_3.wav`).

2. **Preprocessing** — Each selected clip is re-processed through ffmpeg with `highpass=f=80`, resampled to 32 kHz mono PCM, and placed into `train_sage/wavs/` with a `sage_` prefix.

3. **Training list** — Writes `train.list` in GPT-SoVITS format: `{wav_path}|{experiment_name}|en|{transcript}` — one line per clip.

4. **Feature extraction (Step 1/5)** — Runs GPT-SoVITS's data preparation pipeline with:
   - BERT pretrained dir: `chinese-roberta-wwm-ext-large`
   - HuBERT base dir: `chinese-hubert-base`
   - Pretrained s2G weights: `s2G2333k.pth`
   - Pretrained s2D weights: `s2D2333k.pth`
   - Pretrained s1 weights: `s1bert25hz-5kh-longer-epoch=12-step=369668.ckpt`
   - Config: `configs/s2.json`
   - `is_half=False` (full precision), `version=v2`, single GPU (`_CUDA_VISIBLE_DEVICES=0`)

5. **Environment** — Sets `PYTHONPATH` to include both the repo root and `GPT_SoVITS/` directory, runs all commands from within `GPT_SoVITS/`, and uses the dedicated venv at `/opt/gpt-sovits/venv/bin/python3`.

### `mine-sage-dataset.yml` — Ansible Orchestration

A simple Ansible playbook targeting the `orin-nano` host:

1. **Copy** — Deploys `mine_and_align_sage.py` from the playbook's `scripts/` directory to `/opt/raphael-tts-dataset/mine_and_align_sage.py` with executable permissions.
2. **Run** — Executes the script using the dataset venv (`/opt/raphael-tts-dataset/venv/bin/python`).
3. **Report** — Prints the script's stdout for review.

---

## 3. How It's Wired Together

### Data Flow

```
raw/*.wav
    │
    ▼  filter_pure_sage.py
    │  ├─ Duration gate (2.2–12.0s)
    │  ├─ Whisper transcription (small.en, CPU int8)
    │  ├─ Regex filter (SAGE_START_RE ✓, RIMURU_NOISE_RE ✗)
    │  ├─ UVR-MDX-NET vocal separation → isolated/
    │  └─ ffmpeg clean (highpass, denoise, loudnorm, 32kHz mono)
    │
    ▼
pure_sage/pure_sage_manifest.json  +  pure_sage/sage_*.wav
    │
    ▼  run_sage_finetune.py
    │  ├─ Select 8 canonical clips from isolated/
    │  ├─ ffmpeg preprocess → train_sage/wavs/
    │  ├─ Write train.list
    │  └─ GPT-SoVITS v2 finetune (BERT + HuBERT features → s1/s2G/s2D training)
    │
    ▼
custom_weights/  (exported finetuned checkpoints)
```

### Key Ports, Paths & Dependencies

| Aspect | Detail |
|--------|--------|
| **Target host** | `orin-nano` (Ansible inventory) |
| **GPU** | Single device (`_CUDA_VISIBLE_DEVICES=0`) — Orin Nano's integrated GPU |
| **Inference model** | Whisper `small.en` on CPU with int8 quantization (no GPU needed for transcription) |
| **Separation model** | UVR-MDX-NET-Inst_HQ_3 ONNX (runs via `audio_separator` library) |
| **Audio format** | 32 kHz, mono, 16-bit PCM WAV throughout the pipeline |
| **Pretrained checkpoints** | s1: `s1bert25hz-5kh-longer-epoch=12-step=369668.ckpt`, s2G: `s2G2333k.pth`, s2D: `s2D2333k.pth` |
| **Feature extractors** | BERT (`chinese-roberta-wwm-ext-large`) for text, HuBERT (`chinese-hubert-base`) for audio |
| **Python environments** | Two isolated venvs — one for dataset work (`/opt/raphael-tts-dataset/venv/`), one for finetuning (`/opt/gpt-sovits/venv/`) |
| **Experiment name** | `raphael_sage` — used in log directories and training list |

The pipeline is fully offline and self-contained on the Orin Nano. No network calls, no external APIs — Whisper runs locally, separation runs locally, and finetuning runs on the local GPU. The Ansible playbook handles deployment of the mining script, while the filtering and finetuning scripts are invoked manually or via separate automation.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 03:53 AM EST.*
