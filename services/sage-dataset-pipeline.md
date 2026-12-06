# SAGE Dataset Filtering & Finetuning Pipeline

## Overview

This pipeline builds a custom voice model for **Great Sage** (Raphael's persona from *So I'm a Spider, So What?*) using GPT-SoVITS. It takes raw audio recordings, filters them to isolate only Great Sage–style dialogue, cleans the audio, and then finetunes a pretrained GPT-SoVITS v2 model on the curated dataset. The entire workflow runs on the **Orin Nano** and is orchestrated via Ansible playbooks and standalone Python scripts.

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

2. **Transcription** — Runs Whisper (`small.en`, CPU, int8) on each clip to get text and word-level timestamps.

3. **Regex matching** — Applies two regex filters:
   - **`SAGE_START_RE`** — The transcript must *start with* a known Great Sage phrase (e.g., "Notice", "Confirmed", "Answer", "Analysis", "Warning", "Acquisition", "Deletion of data", "Receiving thought", "It appears").
   - **`RIMURU_NOISE_RE`** — Rejects any clip containing casual/human filler words ("gonna", "dude", "heck", "slime", "baldi", "shabam", etc.) that would indicate Rimuru or non-SAGE speech bled in.

4. **Vocal separation** — For each matched clip, runs `audio_separator` with the `UVR-MDX-NET-Inst_HQ_3` ONNX model to split vocals from background music/noise. Only the vocal stem is kept; instrumental stems are deleted.

5. **Audio cleaning via ffmpeg** — The isolated vocal is then processed:
   - `highpass=f=85` — removes low-frequency rumble
   - `afftdn=nf=-25` — FFT-based denoise
   - `loudnorm=I=-16:TP=-1.5:LRA=7` — EBU R128 loudness normalization
   - Output: 32 kHz, mono, 16-bit PCM WAV

6. **Manifest** — Writes `pure_sage_manifest.json` with metadata (raw path, clean path, duration, transcript) for every curated clip.

---

### `run_sage_finetune.py` — Model Finetuning

This script takes the curated dataset and finetunes GPT-SoVITS v2 to produce a Great Sage voice model.

**Step-by-step:**

1. **Prepare training wavs** — Reads a hardcoded `CLIPS` list (clip IDs + exact transcripts). For each clip, locates the isolated vocal in `ISO_DIR`, applies a highpass filter at 80 Hz, resamples to 32 kHz mono PCM, and writes to `train_sage/wavs/`.

2. **Build `train.list`** — Writes a pipe-delimited file (`path|experiment_name|language|transcript`) that GPT-SoVITS uses as its training manifest.

3. **Run GPT-SoVITS pipeline** — Executes the finetuning in stages via `subprocess.run`, setting `PYTHONPATH` to include the repo root and `GPT_SoVITS/`. The stages use pretrained weights:
   - **s1bert25hz** checkpoint (semantic token prediction)
   - **s2G2333k** and **s2D2333k** checkpoints (generator and discriminator)
   - BERT and HuBERT pretrained models for feature extraction
   - Config: `configs/s2.json`, version `v2`, full precision (`is_half=False`)

4. **Export weights** — Final checkpoints are written to `/opt/gpt-sovits/custom_weights/`.

---

### `mine-sage-dataset.yml` — Ansible Orchestration

A minimal playbook targeting `orin-nano`:

| Task | Action |
|------|--------|
| Copy script | Deploys `mine_and_align_sage.py` to `/opt/raphael-tts-dataset/` |
| Run miner | Executes it with the dataset venv |
| Show output | Prints mining summary to stdout |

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
    ├──► pure_sage/  (cleaned clips + manifest.json)
    │
    ▼  run_sage_finetune.py
    │  (re-isolate from ISO_DIR → ffmpeg → train.list → GPT-SoVITS finetune)
    │
    ├──► train_sage/wavs/  (final training wavs)
    ├──► train_sage/train.list  (training manifest)
    ├──► train_sage/logs/raphael_sage/  (experiment logs)
    │
    ▼
custom_weights/  (exported finetuned model)
```

### Key Technical Details

| Aspect | Detail |
|--------|--------|
| **Hardware** | Orin Nano (CUDA GPU for finetuning, CPU for Whisper inference) |
| **Python environments** | Two separate venvs — one for dataset work (`/opt/raphael-tts-dataset/venv`), one for GPT-SoVITS (`/opt/gpt-sovits/venv`) |
| **Audio format** | All intermediate and final audio is 32 kHz, mono, 16-bit PCM WAV |
| **Separation model** | UVR-MDX-NET-Inst_HQ_3 (ONNX, loaded via `audio_separator` library) |
| **Transcription** | `faster_whisper` with `small.en` model, VAD filter enabled, word timestamps |
| **Finetuning precision** | Full precision (`is_half=False`), single GPU (`_CUDA_VISIBLE_DEVICES=0`) |
| **Experiment name** | `raphael_sage` — used in log paths and train.list |
| **Pretrained base** | GPT-SoVITS v2 final pretrained (s1bert25hz-5kh-longer, s2G2333k, s2D2333k) |
| **Deployment** | Ansible playbook `mine-sage-dataset.yml` copies scripts and runs them remotely on `orin-nano` |

### Port & Service Notes

This pipeline is **batch-oriented** — no long-running services or network ports are involved. It runs as one-shot scripts invoked manually or via Ansible. The finetuning script sets `PYTHONPATH` to resolve GPT-SoVITS internal imports and passes all configuration via environment variables and CLI arguments to the underlying training scripts.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 22:02 UTC.*
