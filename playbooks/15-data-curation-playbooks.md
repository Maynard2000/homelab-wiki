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
3. **Regex matching**: clips must start with a Great Sage phrase (matched by `SAGE_START_RE` — e.g., "notice", "confirmed", "analysis", "unique skill") and must **not** contain casual/Rimuru-style language (filtered by `RIMURU_NOISE_RE` — e.g., "gonna", "dude", "slime").
4. **Vocal isolation** via the same `UVR-MDX-NET-Inst_HQ_3` model.
5. **Audio cleanup** via `ffmpeg`: highpass at 85 Hz, FFT denoise (`afftdn=nf=-25`), loudness normalization (`loudnorm=I=-16:TP=-1.5:LRA=7`), resampled to 32 kHz mono PCM 16-bit.
6. Outputs cleaned clips to `/opt/raphael-tts-dataset/pure_sage/` with a `pure_sage_manifest.json` index.

### `run_sage_finetune.py` — GPT-SoVITS Fine-Tuning Orchestrator

1. **Prepares training data**: copies isolated vocal stems for 8 hardcoded Great Sage clips, applies highpass at 80 Hz, resamples to 32 kHz mono, and writes a `train.list` file in GPT-SoVITS format (`path|speaker|language|text`).
2. **Runs a 5-step training pipeline** inside the GPT-SoVITS repo using the dedicated venv (`/opt/gpt-sovits/venv/bin/python3`):
   - Step 1: Extract phonemes & BERT features
   - Steps 2–4: S2 data preparation, S2 training, S1 training (using pretrained v2 models as starting weights)
   - Step 5: Export fine-tuned weights to `/opt/gpt-sovits/custom_weights/`
3. Uses pretrained models from `gsv-v2final-pretrained/` (s2G, s2D, s1bert checkpoints) plus `chinese-roberta-wwm-ext-large` and `chinese-hubert-base` as feature extractors.

### `mine_and_align_sage.py` — Autonomous Dataset Miner

Deployed and executed via the `mine-sage-dataset.yml` playbook. Mines additional Great Sage clips from raw audio and performs strict transcript alignment. Output feeds back into the dataset root.

---

## 3. How It Is Deployed & Wired Together

### Ansible Playbooks

| Playbook | Target Host | What It Does |
|----------|-------------|--------------|
| `curate-raphael-refs.yml` | `orin-nano` | Copies `curate_refs.py` to the dataset root (owned by `maynard`, mode `0755`), then executes it via the curator venv. Displays top 5 curated clips from stdout. |
| `mine-sage-dataset.yml` | `orin-nano` | Copies `mine_and_align_sage.py` from the playbook's `scripts/` directory, then runs it with the dataset venv. Shows mining summary. |
| `inspect-tts-env.yml` | `orin-nano` | Fetches `curate_refs.py` and `filter_pure_sage.py` from the host to `/tmp/orin-tts-inspect/` for local inspection — a diagnostic/audit playbook. |

### Data Flow

```
raw/*.wav
    │
    ├─► curate_refs.py ──► pre-screen (duration + SNR)
    │                         │
    │                         ▼ top 25
    │                    MDX vocal isolation ──► isolated/
    │                         │
    │                         ▼
    │                    STT transcription (port 8001)
    │                         │
    │                         ▼
    │                    curated/
    │
    ├─► filter_pure_sage.py ──► duration gate (2.2–12s)
    │                             │
    │                             ▼
    │                        faster-whisper transcription
    │                             │
    │                             ▼ regex match (SAGE_START_RE / RIMURU_NOISE_RE)
    │                        MDX vocal isolation ──► isolated/
    │                             │
    │                             ▼
    │                        ffmpeg cleanup ──► pure_sage/
    │
    └─► run_sage_finetune.py ──► select 8 hardcoded clips
                                  │
                                  ▼ ffmpeg prep ──► train_sage/wavs/
                                  │
                                  ▼ train.list
                                  │
                                  ▼ GPT-SoVITS 5-step pipeline
                                  │
                                  ▼ custom_weights/
```

### Key Ports & Services

- **STT on `127.0.0.1:8001`**: `curate_refs.py` communicates with a local OpenAI-compatible speech-to-text endpoint. It builds a raw multipart/form-data HTTP request (no external library dependency) and POSTs to `/v1/audio/transcriptions` with a 30-second timeout.
- **No external network calls**: All processing — MDX separation, whisper transcription, ffmpeg cleanup, GPT-SoVITS training — runs locally on the orin-nano GPU/CPU.

### Ownership & Permissions

Scripts are deployed as user `maynard` with mode `0755`. The Ansible tasks use `become: false` for script execution, meaning they run unprivileged under the SSH user context.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 19:29 UTC.*
