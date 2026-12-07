# Data Curation & Dataset Playbooks

## Overview

This page documents the automated pipeline for building and maintaining the **Raphael TTS voice dataset** — a collection of audio clips curated, cleaned, and prepared for fine-tuning a GPT-SoVITS voice model. The pipeline runs on the **orin-nano** host and is orchestrated via Ansible playbooks from the `homelab-iac` repository.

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
| GPT-SoVITS venv | `/opt/gpt-sovits/venv/bin/python3` | Python environment for training |
| Custom weights | `/opt/gpt-sovits/custom_weights/` | Exported fine-tuned model checkpoints |

---

## 2. What Each Script Does (Plain English)

### `curate_refs.py` — General Reference Clip Curator

1. **Pre-screens** all raw `.wav` files by duration (4–11 s) and signal-to-noise ratio (SNR), scoring each clip with a formula that penalizes durations far from 6.5 s (`score = snr_db − dur_penalty`).
2. **Shortlists** the top 25 highest-scoring clips.
3. **Isolates vocals** using the `UVR-MDX-NET-Inst_HQ_3` model via the `audio_separator` library, discarding instrumental stems.
4. **Transcribes** each isolated vocal clip by POSTing it to the local STT service on port **8001** using a hand-built multipart/form-data request.
5. Outputs curated clips to `/opt/raphael-tts-dataset/curated/`.

### `filter_pure_sage.py` — Great Sage Character Clip Filter

1. **Duration gate**: keeps only clips between 2.2–12.0 seconds.
2. **Local transcription** using `faster-whisper` (`small.en` model, CPU int8) with word-level timestamps.
3. **Regex matching**: transcripts must start with a "Great Sage" phrase (matched by `SAGE_START_RE` — e.g., *"notice"*, *"confirmed"*, *"analysis"*, *"unique skill"*) and must **not** contain casual/Rimuru-style language (blocked by `RIMURU_NOISE_RE` — e.g., *"gonna"*, *"dude"*, *"slime"*).
4. **Vocal isolation** via the same `UVR-MDX-NET-Inst_HQ_3` MDX model.
5. **Audio cleanup** via `ffmpeg`: highpass at 85 Hz, FFT denoise (`afftdn=nf=-25`), loudness normalization (`loudnorm=I=-16:TP=-1.5:LRA=7`), resampled to 32 kHz mono PCM S16LE.
6. Outputs cleaned clips to `/opt/raphael-tts-dataset/pure_sage/` and writes a `pure_sage_manifest.json` with filenames, durations, and transcripts.

### `run_sage_finetune.py` — GPT-SoVITS Fine-Tuning Driver

1. **Prepares training data**: copies 8 hand-picked isolated vocal clips into `train_sage/wavs/`, applies a highpass filter at 80 Hz, resamples to 32 kHz mono, and generates a `train.list` file in GPT-SoVITS format (`path|speaker|language|transcript`).
2. **Runs a 5-step training pipeline** inside the GPT-SoVITS repo using the dedicated venv:
   - **[1/5]** Extract phonemes & BERT features (using `chinese-roberta-wwm-ext-large` and `chinese-hubert-base` pretrained models).
   - **[2/5]** Train the semantic (S2) model, initialized from `s2G2333k.pth` pretrained weights.
   - **[3/5]** Train the acoustic (S1) model, initialized from `s1bert25hz-5kh-longer-epoch=12-step=369668.ckpt`.
   - **[4/5]** Export the GPT checkpoint.
   - **[5/5]** Export final weights to `/opt/gpt-sovits/custom_weights/`.
3. All steps run with `CUDA_VISIBLE_DEVICES=0`, full precision (`is_half=False`), version `v2`.

### `mine_and_align_sage.py` — Autonomous Dataset Miner

Deployed and executed via the `mine-sage-dataset.yml` playbook. This script autonomously mines additional Great Sage clips from raw audio and performs strict transcript alignment, expanding the dataset beyond the hand-picked clips.

---

## 3. How It Is Deployed & Wired Together

### Ansible Playbooks

| Playbook | Target Host | What It Does |
|----------|-------------|--------------|
| `curate-raphael-refs.yml` | `orin-nano` | Copies `curate_refs.py` to the dataset root (owned by `maynard`, mode `0755`), then runs it via the curator venv. Displays top 5 curated clips from stdout. |
| `mine-sage-dataset.yml` | `orin-nano` | Copies `mine_and_align_sage.py` to the dataset root, runs it with the dataset venv, and prints the mining summary. |
| `inspect-tts-env.yml` | `orin-nano` | **Read-only inspection** — fetches `curate_refs.py` and `filter_pure_sage.py` from the host to `/tmp/orin-tts-inspect/` for local review. |

### Data Flow

```
raw/*.wav
    │
    ├──► curate_refs.py ──► pre-screen (SNR + duration) ──► top 25
    │         │
    │         ▼
    │    MDX vocal isolation ──► isolated/*(Vocals)*.wav
    │         │
    │         ▼
    │    STT @ 127.0.0.1:8001 ──► curated/ (clean clips + transcripts)
    │
    ├──► filter_pure_sage.py ──► duration gate (2.2–12s)
    │         │
    │         ▼
    │    faster-whisper (small.en, CPU) ──► regex match (SAGE vs. RIMURU)
    │         │
    │         ▼
    │    MDX vocal isolation ──► ffmpeg cleanup ──► pure_sage/ + manifest.json
    │
    └──► run_sage_finetune.py ──► train_sage/wavs/ + train.list
              │
              ▼
         GPT-SoVITS 5-step training ──► custom_weights/
```

### Key Ports & Services

- **STT API** on `127.0.0.1:8001` — OpenAI-compatible `/v1/audio/transcriptions` endpoint. Used by `curate_refs.py` via `urllib.request` with a hand-crafted multipart boundary. The `filter_pure_sage.py` script bypasses this and uses `faster-whisper` directly on CPU instead.

### Shared Dependencies

- **`audio_separator`** library with the `UVR-MDX-NET-Inst_HQ_3.onnx` model — used by both `curate_refs.py` and `filter_pure_sage.py` for vocal/instrumental stem separation.
- **`ffmpeg`** — invoked as a subprocess for audio normalization and format conversion.
- **`numpy`** — used for SNR analysis in `curate_refs.py`.
- **`wave`** (stdlib) — used for reading raw WAV headers to extract duration without full decode.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 03:17 AM EST.*
