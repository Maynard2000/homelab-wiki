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

2. **Transcription** — Runs Whisper (`small.en`, CPU, int8) on each surviving clip with VAD filtering and word-level timestamps enabled. Collects the full transcript text.

3. **Regex matching** — Applies two regex filters:
   - **`SAGE_START_RE`** — The transcript must *start with* a Great Sage signature phrase: `notice`, `answer`, `confirmed`, `understood`, `report`, `warning`, `affirmative`, `analysis`, `announcement`, `unique skill`, `attained`, `deletion of data`, `it appears`, etc.
   - **`RIMURU_NOISE_RE`** — The transcript must *not* contain casual/human filler words: `gonna`, `wanna`, `dude`, `yeah`, `heck`, `slime`, `awesome`, etc. This eliminates clips where Rimuru or another character is speaking.

4. **Vocal separation** — For each matched clip, loads the **UVR-MDX-NET-Inst_HQ_3** model via the `audio_separator` library and separates vocals from background music/noise. Only the vocal stem is kept; instrumental stems are deleted.

5. **Audio cleaning via ffmpeg** — The isolated vocal is re-encoded with:
   - High-pass filter at 85 Hz (removes rumble)
   - FFT denoise (`afftdn=nf=-25`)
   - Loudness normalization to −16 LUFS, true peak −1.5 dBTP, LRA 7
   - Output: 32 kHz, mono, 16-bit PCM WAV

6. **Manifest** — Writes `pure_sage_manifest.json` listing every curated clip with its raw path, duration, transcript, and clean file path.

### `run_sage_finetune.py` — Model Finetuning

This script takes the curated dataset and finetunes GPT-SoVITS v2 to produce a Great Sage voice model.

**Step-by-step:**

1. **Prepare training wavs** — Copies 8 specific isolated clips (identified by ID like `0008`, `0009`, etc.) from `isolated/` into `train_sage/wavs/`, applying a high-pass filter at 80 Hz and normalizing to 32 kHz mono PCM.

2. **Build `train.list`** — Writes a pipe-delimited manifest: `<wav_path>|raphael_sage|en|<transcript_text>`. This is the format GPT-SoVITS expects.

3. **Feature extraction** — Runs GPT-SoVITS's data preparation pipeline with BERT (`chinese-roberta-wwm-ext-large`) and HuBERT (`chinese-hubert-base`) to extract phoneme and semantic features from the training clips.

4. **Finetuning** — Uses pretrained v2 checkpoints (`s2G2333k.pth`, `s2D2333k.pth`, `s1bert25hz-5kh-longer-epoch=12-step=369668.ckpt`) as the starting point. Runs in full precision (`is_half=False`) on CUDA device 0.

5. **Export** — Final weights are written to `/opt/gpt-sovits/custom_weights/`.

### `mine-sage-dataset.yml` — Ansible Orchestration

A simple playbook targeting the `orin-nano` host:

1. Copies `mine_and_align_sage.py` to the dataset root on the Orin Nano.
2. Executes it using the dataset venv (`/opt/raphael-tts-dataset/venv/bin/python`).
3. Prints the mining summary output.

---

## 3. How It's Wired Together Under the Hood

### Data Flow

```
raw/*.wav
    │
    ▼  filter_pure_sage.py
    │  (duration gate → Whisper → regex → UVR separation → ffmpeg clean)
    │
    ├──→ isolated/  (intermediate vocal stems)
    ├──→ pure_sage/  (final cleaned clips + manifest)
    │
    ▼  run_sage_finetune.py
    │  (select clips → ffmpeg → train.list → BERT/HuBERT features → finetune)
    │
    ├──→ train_sage/wavs/  (training-ready audio)
    ├──→ train_sage/train.list  (training manifest)
    ├──→ train_sage/logs/raphael_sage/  (training logs & checkpoints)
    │
    ▼
custom_weights/  (exported finetuned model)
```

### Key Technical Details

| Aspect | Detail |
|--------|--------|
| **Transcription model** | Whisper `small.en`, CPU-only, int8 quantized, VAD filter on |
| **Separation model** | UVR-MDX-NET-Inst_HQ_3 (ONNX), loaded via `audio_separator` |
| **Audio normalization** | ffmpeg: `highpass=f=85, afftdn=nf=-25, loudnorm=I=-16:TP=-1.5:LRA=7` |
| **Output format** | 32 kHz, mono, 16-bit PCM WAV |
| **Finetuning precision** | Full precision (`is_half=False`), single GPU (CUDA:0) |
| **Pretrained base** | GSV v2 final pretrained (s1bert + s2G + s2D checkpoints) |
| **Feature extractors** | BERT (roberta-wwm-ext-large) + HuBERT (chinese-hubert-base) |
| **Python environments** | Two separate venvs — one for dataset work, one for GPT-SoVITS |
| **Orchestration** | Ansible playbook deploys and runs scripts on `orin-nano` |
| **PYTHONPATH** | Set to include both `/opt/gpt-sovits/repo` and `GPT_SoVITS/` subdirectory |

### Design Rationale

The two-venv separation keeps the dataset tooling (Whisper, audio-separator, numpy) isolated from the heavier ML training stack (PyTorch, GPT-SoVITS dependencies). The regex-based filtering is intentionally conservative — it requires Great Sage's distinctive opening phrases while actively rejecting casual speech patterns, ensuring only in-character dialogue enters the training set. The 8-clip finetuning set is small but carefully selected to cover Great Sage's full range of declarative statement types.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 10:25 AM EST.*
