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

3. **Regex classification** — Applies two regex filters:
   - **`SAGE_START_RE`** — The transcript must *start* with a Great Sage signature phrase: `notice`, `answer`, `confirmed`, `understood`, `report`, `warning`, `affirmative`, `analysis`, `announcement`, `unique skill`, `deletion of data`, `it appears`, etc.
   - **`RIMURU_NOISE_RE`** — Rejects any clip containing casual/human filler words: `gonna`, `wanna`, `dude`, `yeah`, `slime`, `heck`, `crap`, etc. This eliminates Rimuru's dialogue and narration bleed.

4. **Vocal separation** — For each matched clip, loads the **UVR-MDX-NET-Inst_HQ_3** ONNX model via `audio_separator` and separates vocals from instrumental background. Only the vocal stem is kept; instrumental stems are deleted.

5. **Audio cleaning via ffmpeg** — Each vocal stem is processed through a three-stage ffmpeg filter chain:
   - `highpass=f=85` — Removes sub-bass rumble
   - `afftdn=nf=-25` — FFT-based denoise at −25 dB noise floor
   - `loudnorm=I=-16:TP=-1.5:LRA=7` — EBU R128 loudness normalization to −16 LUFS with −1.5 dBTP ceiling

   Output is resampled to **32 kHz mono PCM s16le** — the format GPT-SoVITS v2 expects.

6. **Manifest generation** — Writes `pure_sage_manifest.json` containing each clip's raw path, clean file path, duration, and transcript.

---

### `run_sage_finetune.py` — Model Finetuning

This script takes curated vocal clips and finetunes the GPT-SoVITS v2 model.

**Step-by-step:**

1. **Clip preparation** — A hardcoded `CLIPS` list maps clip IDs (e.g., `"0008"`, `"0026"`) to their exact Great Sage transcript text. Each source file is pulled from the isolated directory (`raphael_{cid}_(Vocals)_UVR-MDX-NET-Inst_HQ_3.wav`), re-processed through ffmpeg (`highpass=f=80`, 32 kHz mono), and written to `train_sage/wavs/`.

2. **Training list generation** — Writes `train.list` in GPT-SoVITS format: one line per clip as `{wav_path}|{exp_name}|en|{transcript}`.

3. **Pretrained weight paths** — Resolves paths to:
   - **s2G** (`s2G2333k.pth`) — Generator network
   - **s2D** (`s2D2333k.pth`) — Discriminator network
   - **s1** (`s1bert25hz-5kh-longer-epoch=12-step=369668.ckpt`) — BERT-based text encoder
   - **BERT** (`chinese-roberta-wwm-ext-large`) — Phoneme/text feature extraction
   - **HuBERT** (`chinese-hubert-base`) — Audio feature extraction
   - **s2 config** (`configs/s2.json`)

4. **Multi-step training** — Executes GPT-SoVITS training steps via `subprocess.run` with `PYTHONPATH` set to the repo root. Environment variables pass all paths, set `_CUDA_VISIBLE_DEVICES=0`, disable half-precision (`is_half=False`), and specify version `v2`. The script runs steps sequentially (phoneme/BERT extraction → s2 training → s1 training → weight export).

5. **Output** — Finetuned checkpoints land in `/opt/gpt-sovits/custom_weights/`, logs in `train_sage/logs/raphael_sage/`.

---

### `mine-sage-dataset.yml` — Ansible Orchestration

A lightweight Ansible playbook targeting the `orin-nano` host:

| Task | Action |
|------|--------|
| Copy script | Deploys `mine_and_align_sage.py` from the playbook's `scripts/` directory to `/opt/raphael-tts-dataset/` with mode `0755` |
| Run miner | Executes the script using the dataset venv (`/opt/raphael-tts-dataset/venv/bin/python`) |
| Show summary | Prints `stdout_lines` from the mining run for operator review |

---

## 3. How It's Wired Together

```
raw/*.wav
    │
    ▼
filter_pure_sage.py
    ├── Whisper (small.en, CPU int8) ──► transcript
    ├── SAGE_START_RE + RIMURU_NOISE_RE ──► classification
    ├── UVR-MDX-NET-Inst_HQ_3 ──► vocal stem (isolated/)
    └── ffmpeg (highpass → denoise → loudnorm → 32kHz mono)
            │
            ▼
    pure_sage/pure_sage_manifest.json
            │
            ▼
run_sage_finetune.py
    ├── ffmpeg (highpass → 32kHz mono) ──► train_sage/wavs/
    ├── train.list (path|exp|lang|text)
    ├── BERT + HuBERT feature extraction
    ├── s2G/s2D finetuning (CUDA:0, full precision)
    └── s1 finetuning
            │
            ▼
    /opt/gpt-sovits/custom_weights/  (exported checkpoints)
```

**Key data flows:**

- **Raw → Filtered:** `filter_pure_sage.py` reads from `raw/`, writes cleaned clips to `pure_sage/` and intermediate stems to `isolated/`.
- **Filtered → Training:** `run_sage_finetune.py` reads from `isolated/` (using a hardcoded clip list), writes final training wavs to `train_sage/wavs/` and the training manifest to `train_sage/train.list`.
- **Training → Weights:** GPT-SoVITS training steps consume `train.list` and pretrained weights, outputting finetuned checkpoints to `custom_weights/`.
- **Orchestration:** The Ansible playbook handles deployment and execution of the mining script on the Orin Nano; the finetuning script is run directly via the GPT-SoVITS venv.

**Environment isolation:** Two separate Python venvs prevent dependency conflicts — the dataset venv (`/opt/raphael-tts-dataset/venv/`) handles audio processing (Whisper, audio-separator, ffmpeg), while the GPT-SoVITS venv (`/opt/gpt-sovits/venv/`) handles model training with its specific PyTorch and transformer dependencies.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 01:46 AM EST.*
