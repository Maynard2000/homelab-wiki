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
   - **`SAGE_START_RE`** — The transcript must *start* with a Great Sage signature phrase: `notice`, `answer`, `confirmed`, `understood`, `report`, `warning`, `affirmative`, `analysis`, `announcement`, `unique skill`, `attained`, `deletion of data`, `it appears`, etc.
   - **`RIMURU_NOISE_RE`** — The transcript must *not* contain casual/human filler words: `gonna`, `wanna`, `dude`, `yeah`, `heck`, `crap`, `slime`, `shabam`, etc. This eliminates clips where Rimuru or other characters are speaking.

4. **Vocal separation** — For each matched clip, loads the **UVR-MDX-NET-Inst_HQ_3** ONNX model via the `audio_separator` library and separates vocals from background music/noise. Only the vocal stem is kept; instrumental stems are deleted.

5. **Audio cleaning via ffmpeg** — Each vocal stem is processed through a three-stage ffmpeg filter chain:
   - `highpass=f=85` — Removes sub-bass rumble below 85 Hz
   - `afftdn=nf=-25` — FFT-based denoising at −25 dB noise floor
   - `loudnorm=I=-16:TP=-1.5:LRA=7` — EBU R128 loudness normalization to −16 LUFS with −1.5 dBTP ceiling

   Output is resampled to **32 kHz mono, PCM 16-bit** and saved as `sage_<original_name>.wav` in `pure_sage/`.

6. **Manifest** — Writes `pure_sage_manifest.json` containing each clip's raw path, clean file path, duration, and transcript.

### `run_sage_finetune.py` — Model Finetuning

This script takes isolated vocal clips and finetunes the GPT-SoVITS v2 model. It uses a hardcoded `CLIPS` list of 8 curated clip IDs and their exact transcripts.

**Step-by-step:**

1. **Prepare training wavs** — Copies each clip from `isolated/` into `train_sage/wavs/`, applying a `highpass=f=80` filter and resampling to 32 kHz mono PCM 16-bit.

2. **Build `train.list`** — Writes a pipe-delimited file (`path|experiment_name|language|transcript`) that GPT-SoVITS uses as its training manifest.

3. **Feature extraction** — Runs GPT-SoVITS's data preparation pipeline, extracting phonemes and BERT/HuBERT features using the pretrained `chinese-roberta-wwm-ext-large` and `chinese-hubert-base` models.

4. **Finetuning** — Trains from the pretrained v2 checkpoints (`s2G2333k.pth`, `s2D2333k.pth`, `s1bert25hz-5kh-longer-epoch=12-step=369668.ckpt`) with `is_half=False` (full precision) on CUDA device 0.

5. **Export** — Outputs final weights to `/opt/gpt-sovits/custom_weights/`.

### `mine-sage-dataset.yml` — Ansible Orchestration

A playbook targeting `orin-nano` that:
1. Copies `mine_and_align_sage.py` to the dataset root
2. Executes it using the dataset venv
3. Prints the mining summary output

---

## 3. How It's Wired Together

### Data Flow

```
raw/*.wav
  │
  ▼  filter_pure_sage.py
  │  ├─ duration gate (2.2–12.0s)
  │  ├─ Whisper transcription
  │  ├─ regex match (SAGE_START_RE ✓, RIMURU_NOISE_RE ✗)
  │  ├─ UVR-MDX-NET vocal separation → isolated/
  │  └─ ffmpeg clean → pure_sage/sage_*.wav + manifest
  │
  ▼  run_sage_finetune.py
  │  ├─ ffmpeg prep → train_sage/wavs/sage_*.wav
  │  ├─ train.list generation
  │  ├─ BERT + HuBERT feature extraction
  │  ├─ GPT-SoVITS v2 finetuning (s1 + s2G + s2D)
  │  └─ export → custom_weights/
  │
  ▼  Deployable voice model
```

### Key Technical Details

| Aspect | Detail |
|--------|--------|
| **Target host** | `orin-nano` (NVIDIA Orin Nano, CUDA) |
| **Python environments** | Two separate venvs — dataset scripts use `/opt/raphael-tts-dataset/venv/`, finetuning uses `/opt/gpt-sovits/venv/` |
| **PYTHONPATH** | Set to `/opt/gpt-sovits/repo:/opt/gpt-sovits/repo/GPT_SoVITS` during finetuning |
| **Audio format** | All training audio normalized to 32 kHz, mono, PCM 16-bit |
| **Pretrained checkpoints** | s1: `s1bert25hz-5kh-longer-epoch=12-step=369668.ckpt`, s2G: `s2G2333k.pth`, s2D: `s2D2333k.pth` |
| **Config** | `configs/s2.json` for stage-2 training |
| **Experiment name** | `raphael_sage` |
| **Logs** | Written to `/opt/raphael-tts-dataset/train_sage/logs/raphael_sage/` |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 12:33 PM EST.*
