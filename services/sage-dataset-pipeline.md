# SAGE Dataset Filtering & Finetuning Pipeline

## Overview

This pipeline builds a custom voice model for **Great Sage** (Raphael's persona from *So I'm a Spider, So What?*) using **GPT-SoVITS v2**. It takes raw audio recordings, filters them to isolate only Great Sage–style dialogue, cleans the audio, and then finetunes a pretrained GPT-SoVITS v2 model on the curated dataset. The entire workflow runs on the **Orin Nano** and is orchestrated via Ansible playbooks and standalone Python scripts.

---

## 1. What Is Installed & Configured

| Component | Path / Location | Purpose |
|-----------|----------------|---------|
| Raw dataset directory | `/opt/raphael-tts-dataset/raw/` | Source `.wav` files (unfiltered) |
| Pure SAGE output | `/opt/raphael-tts-dataset/pure_sage/` | Cleaned vocal clips + manifest |
| Isolated stems | `/opt/raphael-tts-dataset/isolated/` | Intermediate vocal separation |
| Training directory | `/opt/raphael-tts-dataset/train_sage/` | Final wavs, logs, `train.list` |
| Dataset venv | `/opt/raphael-tts-dataset/venv/bin/python` | Python env for dataset scripts |
| GPT-SoVITS repo | `/opt/gpt-sovits/repo/GPT_SoVITS/` | Model code & pretrained weights |
| GPT-SoVITS venv | `/opt/gpt-sovits/venv/bin/python3` | Python env for finetuning |
| Custom weights output | `/opt/gpt-sovits/custom_weights/` | Exported finetuned checkpoints |

**Pretrained model assets** (all under `pretrained_models/` inside the GPT-SoVITS repo):

- `gsv-v2final-pretrained/s2G2333k.pth` — S2 generator checkpoint
- `gsv-v2final-pretrained/s2D2333k.pth` — S2 discriminator checkpoint
- `gsv-v2final-pretrained/s1bert25hz-5kh-longer-epoch=12-step=369668.ckpt` — S1 BERT checkpoint
- `chinese-roberta-wwm-ext-large/` — BERT text encoder
- `chinese-hubert-base/` — HuBERT audio encoder

---

## 2. What Each Script / Component Does

### `filter_pure_sage.py` — Dataset Curation

This script is the **quality gate** between raw recordings and training-ready audio. It runs in three stages:

1. **Duration filter** — Discards any `.wav` shorter than 2.2 s or longer than 12.0 s. Great Sage lines are short declarative statements; anything outside that window is noise or unrelated speech.
2. **Transcription & regex matching** — Uses **Faster-Whisper** (`small.en` model, CPU int8) to transcribe each clip with word-level timestamps. Two regexes then classify the text:
   - `SAGE_START_RE` — Matches canonical Great Sage opening phrases: *"notice"*, *"answer"*, *"confirmed"*, *"analysis"*, *"acquisition"*, *"warning"*, etc.
   - `RIMURU_NOISE_RE` — Rejects clips containing casual/human speech markers: *"gonna"*, *"dude"*, *"awesome"*, *"slime"*, etc.
   - A clip passes only if it **matches SAGE_START_RE** and **does not match RIMURU_NOISE_RE**.
3. **Vocal separation & audio cleaning** — Passing clips go through **UVR-MDX-NET-Inst_HQ_3** (via `audio-separator`) to strip background music/noise, keeping only the vocal stem. The isolated vocal is then processed with **ffmpeg**:
   - `highpass=f=85` — Removes low-frequency rumble
   - `afftdn=nf=-25` — FFT-based denoising
   - `loudnorm=I=-16:TP=-1.5:LRA=7` — EBU R128 loudness normalization
   - Output: 32 kHz, mono, 16-bit PCM WAV

Results are written to `/opt/raphael-tts-dataset/pure_sage/` with a `pure_sage_manifest.json` containing file paths, durations, and transcripts.

### `mine_and_align_sage.py` — Autonomous Mining & Strict Alignment

Deployed via the `mine-sage-dataset.yml` Ansible playbook. This script performs a more targeted operation: it mines raw recordings for **specific anchor clip IDs** (e.g., `0008`, `0009`, `0021`, `0026`, `0038`, `0113`, `0134`, `0161`) and performs strict transcript alignment. It writes a `verified_sage_dataset.json` manifest and a `sage_train.list` file into the training directory — these are the ground-truth references used during finetuning.

### `run_sage_finetune.py` — GPT-SoVITS v2 Finetuning

This is the **training orchestrator**. It executes a multi-step pipeline:

1. **Prepare training wavs** — Takes isolated vocal stems from `/opt/raphael-tts-dataset/isolated/`, applies a highpass filter at 80 Hz, resamples to 32 kHz mono, and writes them to `train_sage/wavs/`.
2. **Build `train.list`** — Each line maps a wav path to the experiment name, language code (`en`), and the exact Great Sage transcript text.
3. **Run GPT-SoVITS v2 training** — Invokes the GPT-SoVITS training scripts in sequence (phoneme extraction, BERT feature extraction, S2 generator/discriminator training) using the pretrained checkpoints listed above. All subprocesses run with `PYTHONPATH` set to include both the repo root and `GPT_SoVITS/` directory, on CUDA device 0, in full precision (`is_half=False`).
4. **Export weights** — Final checkpoints land in `/opt/gpt-sovits/custom_weights/`.

---

## 3. How It's Deployed & Wired Together

### Ansible Orchestration

| Playbook | Target Host | What It Does |
|----------|-------------|--------------|
| `mine-sage-dataset.yml` | `orin-nano` | Copies `mine_and_align_sage.py` to the Orin Nano, runs it with the dataset venv, prints summary |
| `inspect-tts-env.yml` | `orin-nano` | Fetches `curate_refs.py` and `filter_pure_sage.py` from the Orin Nano to the control node for inspection |

### Data Flow

```
raw/*.wav
  │
  ├─► filter_pure_sage.py
  │     ├─ Duration gate (2.2–12s)
  │     ├─ Faster-Whisper transcription
  │     ├─ Regex: SAGE_START_RE ✓ / RIMURU_NOISE_RE ✗
  │     ├─ UVR-MDX-NET vocal separation → isolated/
  │     └─ ffmpeg clean → pure_sage/ + manifest
  │
  ├─► mine_and_align_sage.py
  │     ├─ Anchor ID matching
  │     ├─ Strict transcript alignment
  │     └─ verified_sage_dataset.json + sage_train.list
  │
  └─► run_sage_finetune.py
        ├─ ffmpeg prep → train_sage/wavs/
        ├─ Build train.list
        ├─ GPT-SoVITS v2 training (5 steps)
        └─ Export → custom_weights/
```

### Key Technical Details

- **Two separate Python venvs** isolate dataset tooling (Faster-Whisper, audio-separator, numpy) from the finetuning environment (PyTorch, GPT-SoVITS internals). This prevents dependency conflicts.
- **All audio processing is CPU-bound** on the

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 08:39 AM EST.*
