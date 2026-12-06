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
2. **Local transcription** using `faster-whisper` (`small.en` model, CPU int8) with word-level timestamps and VAD filtering.
3. **Regex matching**: accepts clips whose transcript starts with Great Sage keywords (`notice`, `answer`, `confirmed`, `analysis`, `unique skill`, etc.) via `SAGE_START_RE`, while rejecting clips containing casual/Rimuru-style language (`gonna`, `dude`, `slime`, etc.) via `RIMURU_NOISE_RE`.
4. **Vocal isolation** using the same `UVR-MDX-NET-Inst_HQ_3` model.
5. **Audio cleanup** via ffmpeg: highpass at 85 Hz, FFT denoise (`afftdn=nf=-25`), loudness normalization (`loudnorm=I=-16:TP=-1.5:LRA=7`), resampled to 32 kHz mono PCM S16LE.
6. Outputs cleaned clips to `/opt/raphael-tts-dataset/pure_sage/` prefixed with `sage_`, plus a `pure_sage_manifest.json` with metadata.

### `run_sage_finetune.py` — GPT-SoVITS Fine-Tuning Driver

1. **Prepares training data**: takes 8 hand-picked clip IDs from the isolated directory, applies ffmpeg highpass/resample, and writes a `train.list` file in GPT-SoVITS format (`path|speaker|language|transcript`).
2. **Runs a 5-step training pipeline** using GPT-SoVITS pretrained models (s2G, s2D, s1bert, Chinese-RoBERTa, HuBERT):
   - Extract phonemes & BERT features
   - Train semantic token model (s2)
   - Train GPT (s1)
   - Export weights
3. Saves checkpoints to `/opt/gpt-sovits/custom_weights/`.

### `mine_and_align_sage.py` — Autonomous Dataset Miner

Deployed and executed via the `mine-sage-dataset.yml` playbook. Mines additional Great Sage clips from raw audio and performs strict transcript alignment.

---

## 3. How It Is Deployed & Wired Together

### Ansible Playbooks

| Playbook | Target Host | What It Does |
|----------|-------------|--------------|
| `curate-raphael-refs.yml` | `orin-nano` | Copies `curate_refs.py` to the dataset root (owner: `maynard`, mode `0755`), then runs it via the curator venv. Displays top 5 curated clips from stdout. |
| `mine-sage-dataset.yml` | `orin-nano` | Copies `mine_and_align_sage.py` from the playbook's `scripts/` directory, runs it with the dataset venv, and prints the mining summary. |
| `inspect-tts-env.yml` | `orin-nano` | Fetches `curate_refs.py` and `filter_pure_sage.py` from the host to `/tmp/orin-tts-inspect/` for local inspection. |

### Data Flow

```
raw/*.wav
    │
    ├─► curate_refs.py ──► pre-screen (SNR + duration) ──► top 25
    │       │                                                    │
    │       │         MDX vocal isolation ◄─────────────────────┘
    │       │                 │
    │       │    isolated/*_(Vocals)_*.wav
    │       │                 │
    │       │    STT transcription (127.0.0.1:8001)
    │       │                 │
    │       └────────► curated/
    │
    ├─► filter_pure_sage.py ──► duration gate (2.2–12s)
    │       │                         │
    │       │    faster-whisper transcription
    │       │                         │
    │       │    regex match (SAGE_START_RE / RIMURU_NOISE_RE)
    │       │                         │
    │       │    MDX isolation + ffmpeg cleanup
    │       │                         │
    │       └────────► pure_sage/ + pure_sage_manifest.json
    │
    └─► run_sage_finetune.py ──► selected clips from isolated/
            │
            │    ffmpeg prep → train_sage/wavs/ + train.list
            │
            │    GPT-SoVITS 5-step training
            │
            └────────► /opt/gpt-sovits/custom_weights/
```

### Key Ports & Services

- **STT API** at `127.0.0.1:8001` — OpenAI-compatible `/v1/audio/transcriptions` endpoint used by `curate_refs.py` for transcription. `filter_pure_sage.py` bypasses this and uses `faster-whisper` locally instead.

### Shared Dependencies

- **`audio_separator`** library with `UVR-MDX-NET-Inst_HQ_3.onnx` model — used by both curation scripts for vocal stem extraction.
- **`ffmpeg`** — invoked via `subprocess.run` for audio normalization, resampling, and format conversion.
- **`numpy`** — signal analysis (RMS, SNR computation) in `curate_refs.py`.
- **`faster-whisper`** — local CPU inference for transcription in `filter_pure_sage.py`.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 11:57 UTC.*
