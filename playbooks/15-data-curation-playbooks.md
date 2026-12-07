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
3. **Regex matching**: clips must start with a "Great Sage" keyword (e.g., *notice*, *confirmed*, *analysis*, *announcement*) and must **not** contain casual/Rimuru-style language (*gonna*, *dude*, *slime*, etc.).
4. **Vocal isolation** via the same `UVR-MDX-NET-Inst_HQ_3` model.
5. **Audio cleanup** with ffmpeg: highpass at 85 Hz, FFT denoise (`afftdn=nf=-25`), loudness normalization (`loudnorm=I=-16:TP=-1.5:LRA=7`), resampled to 32 kHz mono PCM s16le.
6. Writes a `pure_sage_manifest.json` with clip metadata and transcripts.

### `run_sage_finetune.py` — GPT-SoVITS Fine-Tuning Driver

1. **Prepares training clips**: copies isolated vocal stems for a hardcoded list of 8 Great Sage clips, applies highpass at 80 Hz, resamples to 32 kHz mono.
2. **Generates `train.list`**: a pipe-delimited manifest (`wav_path|experiment_name|language|transcript`) consumed by GPT-SoVITS.
3. **Runs the 5-stage training pipeline** inside `/opt/gpt-sovits/repo/GPT_SoVITS/`:
   - **[1/5]** Extract phonemes & BERT features (using `chinese-roberta-wwm-ext-large` and `chinese-hubert-base` pretrained models).
   - **[2/5]** Train the semantic (S2) model from `s2G2333k.pth` pretrained weights.
   - **[3/5]** Train the acoustic (S2-D) model from `s2D2333k.pth`.
   - **[4/5]** Train the BERT text encoder (S1).
   - **[5/5]** Export final weights to `/opt/gpt-sovits/custom_weights/`.
4. All steps run with `CUDA_VISIBLE_DEVICES=0`, `is_half=False` (full precision), targeting experiment name `raphael_sage`.

### `mine_and_align_sage.py` — Autonomous Dataset Miner

Deployed and executed via the `mine-sage-dataset.yml` playbook. This script mines additional Great Sage clips from raw audio and performs strict transcript alignment, expanding the training set over time.

---

## 3. How It Is Deployed & Wired Together

### Ansible Playbooks

| Playbook | Target Host | What It Does |
|----------|-------------|--------------|
| `curate-raphael-refs.yml` | `orin-nano` | Copies `curate_refs.py` to the dataset root (owned by `maynard`, mode `0755`), then executes it via the curator venv. Displays top 5 curated clips from stdout. |
| `mine-sage-dataset.yml` | `orin-nano` | Copies `mine_and_align_sage.py` from the playbook's `scripts/` directory, runs it with the dataset venv, and prints the mining summary. |
| `inspect-tts-env.yml` | `orin-nano` | **Fetches** (pulls back) `curate_refs.py` and `filter_pure_sage.py` from orin-nano to `/tmp/orin-tts-inspect/` on the control node for inspection — a read-only diagnostic playbook. |

### Data Flow Diagram

```
raw/*.wav
    │
    ├─► curate_refs.py ──► pre-screen (SNR + duration)
    │       │                    │
    │       │              top 25 shortlist
    │       │                    │
    │       ▼                    ▼
    │   MDX vocal isolation ──► isolated/*(Vocals)*.wav
    │       │
    │       ▼
    │   STT @ 127.0.0.1:8001 ──► transcribed text
    │       │
    │       ▼
    │   curated/ (final clips)
    │
    ├─► filter_pure_sage.py ──► duration gate (2.2–12s)
    │       │
    │       ▼
    │   faster-whisper (local, CPU) ──► regex match (SAGE vs RIMURU)
    │       │
    │       ▼
    │   MDX vocal isolation ──► ffmpeg cleanup ──► pure_sage/
    │
    └─► run_sage_finetune.py ──► train_sage/wavs/ + train.list
            │
            ▼
        GPT-SoVITS 5-stage training ──► custom_weights/
```

### Key Ports & Services

- **STT service** listens on `127.0.0.1:8001` — only `curate_refs.py` uses it (via `urllib.request`). The `filter_pure_sage.py` script bypasses this and runs `faster-whisper` locally instead.
- **No external network calls** — all processing is local to orin-nano.

### Ownership & Permissions

Scripts are deployed with `owner: maynard`, `group: maynard`, `mode: "0755"`. The Ansible tasks run with `become: false`, meaning they execute as the connecting user without privilege escalation.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 01:10 AM EST.*
