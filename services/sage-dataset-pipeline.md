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

3. **Regex matching** — Applies two opposing regex filters:
   - **`SAGE_START_RE`** — The transcript must *start with* a Great Sage signature phrase: `notice`, `answer`, `confirmed`, `understood`, `report`, `warning`, `affirmative`, `analysis`, `announcement`, `unique skill`, `deletion of data`, `it appears`, etc.
   - **`RIMURU_NOISE_RE`** — The transcript must *not* contain casual/human filler words: `gonna`, `wanna`, `dude`, `yeah`, `slime`, `heck`, `crap`, etc. This eliminates clips where Rimuru or other characters bleed in.

4. **Vocal separation** — For each matched clip, loads the **UVR-MDX-NET-Inst_HQ_3** ONNX model via the `audio_separator` library and splits the audio into vocal and instrumental stems. Only the vocal stem is kept; instrumental stems are deleted.

5. **Audio cleaning via ffmpeg** — Each vocal stem is processed through a three-stage ffmpeg filter chain:
   - `highpass=f=85` — Removes low-frequency rumble below 85 Hz
   - `afftdn=nf=-25` — FFT-based denoising at −25 dB noise floor
   - `loudnorm=I=-16:TP=-1.5:LRA=7` — EBU R128 loudness normalization to −16 LUFS with a −1.5 dB true-peak ceiling

   Output is resampled to **32 kHz mono, 16-bit PCM** — the format GPT-SoVITS expects.

6. **Manifest generation** — Writes `pure_sage_manifest.json` with each clip's raw path, clean file path, duration, and transcript.

### `run_sage_finetune.py` — Model Finetuning

This script takes curated clips and trains a custom GPT-SoVITS v2 voice model.

1. **Prepare training wavs** — Copies specific isolated clips (identified by clip IDs like `0008`, `0009`, etc.) into `train_sage/wavs/`, applying a highpass filter at 80 Hz and resampling to 32 kHz mono PCM.

2. **Build `train.list`** — Generates a pipe-delimited manifest in the format `path|experiment_name|language|transcript_text` that GPT-SoVITS uses to map audio to text.

3. **Run the 5-step finetuning pipeline** — Executes GPT-SoVITS training scripts sequentially via `subprocess.run`, setting `PYTHONPATH` to include the repo root and `GPT_SoVITS/` directory. The steps use pretrained checkpoints:
   - **s1bert25hz** (`.ckpt`) — BERT-based semantic token predictor
   - **s2G2333k** (`.pth`) — Generator for the second stage
   - **s2D2333k** (`.pth`) — Discriminator for the second stage
   - **BERT** (`chinese-roberta-wwm-ext-large`) — Phoneme/text feature extraction
   - **HuBERT** (`chinese-hubert-base`) — Audio feature extraction

   All steps run on CUDA device 0 in full precision (`is_half: False`), version `v2`.

### `mine-sage-dataset.yml` — Ansible Orchestration

A simple Ansible playbook targeting the `orin-nano` host:

1. **Copy** `mine_and_align_sage.py` from the playbook's `scripts/` directory to `/opt/raphael-tts-dataset/` on the Orin Nano.
2. **Execute** the script using the dataset venv (`/opt/raphael-tts-dataset/venv/bin/python`).
3. **Display** the mining output summary via `ansible.builtin.debug`.

---

## 3. How It's Wired Together

### Data Flow

```
raw/*.wav
  │
  ▼  filter_pure_sage.py
  │  ├─ Duration gate (2.2–12.0s)
  │  ├─ Whisper transcription
  │  ├─ Regex filter (SAGE ✓ / RIMURU ✗)
  │  ├─ UVR-MDX-NET vocal separation → isolated/
  │  └─ ffmpeg clean → pure_sage/sage_*.wav
  │                    + pure_sage_manifest.json
  │
  ▼  run_sage_finetune.py
  │  ├─ Copy selected clips → train_sage/wavs/sage_*.wav
  │  ├─ Build train.list (path|exp|lang|text)
  │  └─ 5-step GPT-SoVITS v2 finetune
  │       ├─ BERT + HuBERT feature extraction
  │       ├─ s1 semantic token training
  │       ├─ s2 GAN generator/discriminator training
  │       └─ Export → custom_weights/
  │
  ▼  Custom voice model ready for inference
```

### Key Technical Details

| Aspect | Detail |
|--------|--------|
| **Target hardware** | Orin Nano (CUDA GPU, CPU fallback for Whisper) |
| **Audio format** | 32 kHz, mono, 16-bit PCM WAV throughout |
| **Separation model** | UVR-MDX-NET-Inst_HQ_3 (ONNX) |
| **Transcription** | faster-whisper `small.en`, int8 on CPU |
| **Training framework** | GPT-SoVITS v2, full precision, single GPU |
| **Experiment name** | `raphael_sage` |
| **Logs** | `/opt/raphael-tts-dataset/train_sage/logs/raphael_sage/` |
| **Deployment** | Ansible playbook copies scripts to Orin Nano, runs via dedicated venvs |

The two Python scripts use separate virtual environments — the dataset venv (`/opt/raphael-tts-dataset/venv/`) for filtering/separation and the GPT-SoVITS venv (`/opt/gpt-sovits/venv/`) for training — keeping dependencies isolated. The `PYTHONPATH` is explicitly set to include both the repo root and `GPT_SoVITS/` subdirectory so that all internal imports resolve correctly during finetuning.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 09:25 PM EST.*
