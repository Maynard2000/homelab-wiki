# Data Curation & Dataset Playbooks

## Overview

This section documents the automated pipeline for building and maintaining the **Raphael TTS voice dataset** — a collection of audio clips curated, cleaned, and prepared for fine-tuning a GPT-SoVITS voice model. The pipeline runs on the **orin-nano** host and is orchestrated via Ansible playbooks from the `homelab-iac` repository.

---

## 1. What Is Installed & Configured

| Component | Location | Purpose |
|-----------|----------|---------|
| Dataset root | `/opt/raphael-tts-dataset/` | Top-level directory for all dataset artifacts |
| Python venv | `/opt/raphael-tts-dataset/venv/` | Dedicated virtualenv for curation scripts |
| Raw audio | `/opt/raphael-tts-dataset/raw/` | Source `.wav` files before any processing |
| Isolated stems | `/opt/raphael-tts-dataset/isolated/` | Vocal stems extracted by MDX separation |
| Curated output | `/opt/raphael-tts-dataset/curated/` | Final cleaned clips ready for training |
| Pure Sage output | `/opt/raphael-tts-dataset/pure_sage/` | Character-specific "Great Sage" clips |
| Training set | `/opt/raphael-tts-dataset/train_sage/` | Prepared clips + `train.list` for GPT-SoVITS |
| STT service | `127.0.0.1:8001` | Local speech-to-text API (OpenAI-compatible `/v1/audio/transcriptions`) |
| GPT-SoVITS repo | `/opt/gpt-sovits/repo/` | Voice cloning / TTS fine-tuning framework |
| GPT-SoVITS venv | `/opt/gpt-sovits/venv/` | Python environment for training |
| Custom weights | `/opt/gpt-sovits/custom_weights/` | Exported fine-tuned model checkpoints |

---

## 2. What Each Script Does (Plain English)

### `curate_refs.py` — General Reference Clip Curator

1. **Pre-screens** all raw `.wav` files by duration (4–11 s) and signal-to-noise ratio (SNR), scoring each clip with a formula that penalizes durations far from 6.5 s.
2. **Shortlists** the top 25 highest-scoring clips.
3. **Isolates vocals** using the `UVR-MDX-NET-Inst_HQ_3` model via the `audio_separator` library, discarding instrumental stems.
4. **Transcribes** each isolated vocal clip by POSTing it to the local STT service on port **8001**.
5. Outputs curated clips to `/opt/raphael-tts-dataset/curated/`.

### `filter_pure_sage.py` — Great Sage Character Clip Filter

1. **Duration gate**: keeps only clips between 2.2–12.0 seconds.
2. **Local transcription** using `faster-whisper` (`small.en` model, CPU int8) with word-level timestamps and VAD filtering.
3. **Regex matching**: accepts clips whose transcript starts with Great Sage catchphrases (`notice`, `answer`, `confirmed`, `analysis`, etc.) and rejects clips containing casual/Rimuru-noise words (`gonna`, `dude`, `slime`, etc.).
4. **Vocal isolation** via the same MDX model, keeping only the vocal stem.
5. **Audio cleanup** via `ffmpeg`: highpass at 85 Hz, FFT denoise (`afftdn=nf=-25`), loudness normalization to −16 LUFS, resampled to **32 kHz mono PCM 16-bit**.
6. Writes a `pure_sage_manifest.json` with metadata (filename, duration, transcript) for each curated clip.

### `run_sage_finetune.py` — GPT-SoVITS Fine-Tuning Driver

1. **Prepares training clips**: takes pre-isolated vocal stems, applies highpass + 32 kHz mono normalization via ffmpeg, and writes a `train.list` file mapping each clip to its transcript.
2. **Runs the GPT-SoVITS pipeline** in 5 stages: phoneme/BERT feature extraction, S2 (semantic-to-mel) training, S2D (duration predictor) training, S1 (text-to-semantic) training, and weight export.
3. Uses pretrained v2 models (`s2G2333k.pth`, `s2D2333k.pth`, `s1bert25hz` checkpoint) as initialization.
4. Exports final weights to `/opt/gpt-sovits/custom_weights/`.

### `mine-sage-dataset.yml` — Autonomous Dataset Miner

An Ansible playbook that deploys `mine_and_align_sage.py` to orin-nano and executes it. This script handles ongoing mining of new source material and strict transcript alignment.

---

## 3. How It's Deployed & Wired Together

### Ansible Playbooks

| Playbook | Target Host | What It Does |
|----------|-------------|--------------|
| `curate-raphael-refs.yml` | orin-nano | Copies `curate_refs.py` to dataset root, runs it in the curator venv, displays top-5 results |
| `mine-sage-dataset.yml` | orin-nano | Copies `mine_and_align_sage.py`, executes mining + alignment |
| `inspect-tts-env.yml` | orin-nano | Fetches curation scripts back to the control node for review |

### Data Flow Diagram

```
raw/*.wav
    │
    ├─► curate_refs.py ──► SNR scoring ──► MDX isolation ──► STT (port 8001) ──► curated/
    │
    ├─► filter_pure_sage.py ──► faster-whisper ──► regex filter ──► MDX isolation ──► ffmpeg cleanup ──► pure_sage/
    │
    └─► run_sage_finetune.py ──► ffmpeg prep ──► train.list ──► GPT-SoVITS 5-stage training ──► custom_weights/
```

### Key Ports & Services

| Service | Address | Role |
|---------|---------|------|
| STT transcription API | `127.0.0.1:8001` | OpenAI-compatible `/v1/audio/transcriptions` endpoint used by `curate_refs.py` |

### Key Models & Dependencies

| Model | Used By | Purpose |
|-------|---------|---------|
| `UVR-MDX-NET-Inst_HQ_3.onnx` | Both curation scripts | Vocal/instrumental stem separation |
| `faster-whisper small.en` (int8, CPU) | `filter_pure_sage.py` | Local transcription with word timestamps |
| GPT-SoVITS v2 pretrained models | `run_sage_finetune.py` | Base weights for fine-tuning |
| `chinese-roberta-wwm-ext-large` | GPT-SoVITS | BERT feature extraction |
| `chinese-hubert-base` | GPT-SoVITS | HuBERT audio features |

### Execution Pattern

All curation scripts are **not** systemd services — they are one-shot jobs invoked by Ansible via `ansible.builtin.command`. The playbooks run as `maynard` user (non-root) with `become: false`, ensuring dataset files are owned by the correct user. The `inspect-tts-env.yml` playbook provides a reverse path: pulling scripts from orin-nano back to the control node for auditing or version control.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 11:48 UTC.*
