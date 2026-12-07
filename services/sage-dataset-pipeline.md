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
   - **`SAGE_START_RE`** — The transcript must *begin* with a Great Sage signature phrase: `notice`, `answer`, `confirmed`, `understood`, `report`, `warning`, `affirmative`, `analysis`, `announcement`, `unique skill`, `deletion of data`, `it appears`, etc.
   - **`RIMURU_NOISE_RE`** — The transcript must *not* contain casual/human filler words: `gonna`, `wanna`, `dude`, `heck`, `slime`, `baldi`, `shabam`, etc. This eliminates clips where Rimuru or other characters are speaking.

4. **Vocal separation** — For each matched clip, loads the **UVR-MDX-NET-Inst_HQ_3** ONNX model via the `audio_separator` library. Separates the file into vocal and instrumental stems in `isolated/`. Keeps only the vocal stem; deletes the instrumental.

5. **Audio cleaning via ffmpeg** — Runs a three-stage ffmpeg filter chain on the isolated vocal:
   - `highpass=f=85` — Removes sub-bass rumble below 85 Hz.
   - `afftdn=nf=-25` — FFT-based denoising at −25 dB noise floor.
   - `loudnorm=I=-16:TP=-1.5:LRA=7` — EBU R128 loudness normalization to −16 LUFS with a −1.5 dB true-peak ceiling.
   - Output is resampled to **32 kHz mono, 16-bit PCM** (`pcm_s16le`).

6. **Manifest generation** — Writes `pure_sage_manifest.json` to `pure_sage/` containing each curated clip's raw path, filename, duration, transcript, and cleaned file path.

### `run_sage_finetune.py` — Model Finetuning

This script takes the curated clips and finetunes GPT-SoVITS v2 to produce a Great Sage voice model.

**Step-by-step:**

1. **Clip selection** — Uses a hardcoded `CLIPS` list of 8 specific clip IDs (e.g., `0008`, `0009`, `0021`) with their exact transcript text. Each clip is sourced from `isolated/` with the naming pattern `raphael_{id}_(Vocals)_UVR-MDX-NET-Inst_HQ_3.wav`.

2. **Preprocessing** — Runs ffmpeg on each clip with `highpass=f=80`, resamples to 32 kHz mono PCM, and copies into `train_sage/wavs/` as `sage_{id}.wav`.

3. **Training list** — Writes `train.list` in GPT-SoVITS format: `{wav_path}|{exp_name}|en|{transcript}`.

4. **Feature extraction** — Invokes GPT-SoVITS's data preparation pipeline with:
   - BERT pretrained dir: `chinese-roberta-wwm-ext-large`
   - HuBERT base dir: `chinese-hubert-base`
   - Pretrained s2G weights: `s2G2333k.pth`
   - Pretrained s2D weights: `s2D2333k.pth`
   - Pretrained s1 weights: `s1bert25hz-5kh-longer-epoch=12-step=369668.ckpt`
   - Config: `configs/s2.json`
   - Full precision (`is_half=False`), version `v2`, CUDA device `0`.

5. **Environment** — Sets `PYTHONPATH` to include both the repo root and `GPT_SoVITS/` directory, runs all subprocesses from the `GPT_SoVITS/` working directory using the dedicated venv at `/opt/gpt-sovits/venv/bin/python3`.

### `mine-sage-dataset.yml` — Ansible Orchestration

A playbook targeting `orin-nano` that:
1. Copies `mine_and_align_sage.py` from the playbook's `scripts/` directory to `/opt/raphael-tts-dataset/`.
2. Executes it using the dataset venv (`/opt/raphael-tts-dataset/venv/bin/python`).
3. Prints the mining summary output.

---

## 3. How It's Wired Together

### Data Flow

```
raw/*.wav
  │
  ▼  filter_pure_sage.py
  │  ├─ Duration gate (2.2–12.0s)
  │  ├─ Whisper transcription
  │  ├─ Regex filter (SAGE_START_RE ✓, RIMURU_NOISE_RE ✗)
  │  ├─ UVR-MDX-NET vocal separation → isolated/
  │  └─ ffmpeg clean (highpass→denoise→loudnorm→32kHz mono)
  │
  ▼
pure_sage/sage_*.wav + pure_sage_manifest.json
  │
  ▼  run_sage_finetune.py
  │  ├─ Select 8 canonical clips from isolated/
  │  ├─ ffmpeg preprocess → train_sage/wavs/
  │  ├─ Write train.list
  │  └─ GPT-SoVITS v2 finetune (BERT + HuBERT features → s1/s2 training)
  │
  ▼
custom_weights/  (exported finetuned checkpoints)
```

### Key Ports & Paths

| Resource | Detail |
|----------|--------|
| GPU | CUDA device `0` (Orin Nano integrated GPU) |
| Whisper inference | CPU only, int8 quantization |
| Audio sample rate | 32 kHz, mono, 16-bit PCM throughout pipeline |
| Python environments | Two isolated venvs — one for dataset work, one for GPT-SoVITS training |
| Ansible target | `orin-nano` host group |

### Design Decisions

- **Two-venv separation** keeps dataset tooling (Whisper, audio-separator, ffmpeg) isolated from the heavy ML training stack (PyTorch, GPT-SoVITS dependencies), avoiding version conflicts.
- **Hardcoded clip list** in `run_sage_finetune.py` ensures reproducibility — only verified, high-quality Great Sage lines are used for training, not every clip that passes the filter.
- **EBU R128 loudness normalization** at −16 LUFS ensures consistent volume across training samples, which is critical for voice model convergence.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 03:12 PM EST.*
