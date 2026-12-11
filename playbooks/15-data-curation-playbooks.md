# Data Curation & Dataset Playbooks

## Overview

This page documents the automated pipeline for building and maintaining the **Raphael TTS voice dataset** — a collection of audio clips curated, cleaned, and prepared for fine-tuning a GPT-SoVITS voice model. The pipeline runs on **orin-nano** and is orchestrated via Ansible playbooks from the `homelab-iac` repository. Raw audio is processed through a multi-stage pipeline: pre-screening, vocal stem isolation, denoising, transcription, and final training-set assembly.

---

## 1. What Is Installed & Configured

| Component | Path / Endpoint | Purpose |
|-----------|----------------|---------|
| `orin-nano` | `/opt/raphael-tts-dataset/` | Dataset root on orin-nano |
| Python venv | `/opt/raphael-tts-dataset/venv/` | Dedicated virtualenv |
| Raw audio | `/opt/raphael-tts-dataset/raw/` | Source `.wav` files |
| Isolated stems | `/opt/raphael-tts-dataset/isolated/` | Vocal stems from MDX |
| Curated output | `/opt/raphael-tts-dataset/curated/` | Cleaned clips for training |
| Pure Sage output | `/opt/raphael-tts-dataset/pure_sage/` | Character-specific clips |
| Training set | `/opt/raphael-tts-dataset/train_sage/` | Prepared clips + `train.list` |
| STT service | `127.0.0.1:8001` | Local speech-to-text API |
| GPT-SoVITS repo | `/opt/gpt-sovits/repo/` | Voice cloning framework |
| GPT-SoVITS venv | `/opt/gpt-sovits/venv/bin/python3` | Training Python env |
| Custom weights | `/opt/gpt-sovits/custom_weights/` | Fine-tuned checkpoints |

### Ansible Playbooks

| Playbook | Role |
|----------|------|
| `curate-raphael-refs.yml` | Deploys venv, installs deps, runs `curate_refs.py` |
| `mine-sage-dataset.yml` | Deploys & runs `mine_and_align_sage.py` |
| `inspect-tts-env.yml` | Fetches curation scripts from orin-nano for review |

---

## 2. What Each Script Does (Plain English)

### `curate_refs.py` — General Reference Clip Curator

1. **Pre-screens** all raw `.wav` files by duration (4–11 s) and SNR score. SNR is estimated by comparing the 85th-percentile frame RMS against the 15th-percentile noise floor.
2. **Shortlists** the top 25 clips by composite score (SNR minus a duration penalty centered on 6.5 s).
3. **Vocal stem isolation** via `audio-separator` using the `UVR-MDX-NET-Inst_HQ_3.onnx` model — strips instrumental/background audio, keeping only the voice.
4. **Transcription** via the local STT service at `127.0.0.1:8001` using a multipart POST to `/v1/audio/transcriptions`.
5. **Final cleanup** with `ffmpeg`: highpass filter, FFT denoise, loudness normalization to −16 LUFS, resampled to 32 kHz mono PCM.
6. Outputs cleaned clips to `/opt/raphael-tts-dataset/curated/` with a JSON manifest.

### `filter_pure_sage.py` — Great Sage Character Clip Filter

1. **Duration gate**: keeps clips between 2.2–12 s.
2. **Transcription** using `faster-whisper` (`small.en` model, CPU int8) with word-level timestamps and VAD filtering.
3. **Regex matching**: clips must start with a Great Sage phrase (e.g., "Notice", "Answer", "Confirmed", "Report") AND must NOT contain Rimuru-era casual speech patterns ("gonna", "dude", "awesome", etc.).
4. **Vocal isolation** (same MDX model) followed by `ffmpeg` cleanup identical to `curate_refs.py`.
5. Outputs to `/opt/raphael-tts-dataset/pure_sage/` with `pure_sage_manifest.json`.

### `run_sage_finetune.py` — GPT-SoVITS Fine-Tuning Driver

1. **Assembles training set**: copies 8 hand-picked isolated clips into `train_sage/wavs/`, applies highpass + 32 kHz resample, and writes `train.list` (pipe-delimited: path | experiment name | language | transcript).
2. **5-stage training pipeline** using GPT-SoVITS v2 pretrained models:
   - Extract phonemes & BERT features
   - Stage 1 (semantic token prediction)
   - Stage 2 (acoustic model / mel-spectrogram generation)
   - VITS training
   - Export final checkpoint to `/opt/gpt-sovits/custom_weights/`

### `mine_and_align_sage.py` — Autonomous Dataset Miner

Deployed via `mine-sage-dataset.yml`. Scans raw audio for additional Great Sage clips and aligns transcripts automatically.

---

## 3. How It's Wired Together

### Data Flow

```
raw/*.wav
  ├─→ curate_refs.py ──→ isolated/ ──→ curated/ (general refs)
  ├─→ filter_pure_sage.py ──→ pure_sage/ (character clips)
  └─→ mine_and_align_sage.py ──→ aligned dataset
                                    │
                                    ▼
                          train_sage/train.list
                                    │
                                    ▼
                          run_sage_finetune.py
                                    │
                                    ▼
                    /opt/gpt-sovits/custom_weights/
```

### Deployment Mechanism

- **Ansible playbooks** in `homelab-iac/playbooks/` push scripts to orin-nano via `ansible.builtin.copy`, then execute them with `ansible.builtin.command`.
- The venv is bootstrapped with `numpy<2`, `onnxruntime`, and `audio-separator[cpu]` (idempotent — guarded by a `creates:` check).
- `inspect-tts-env.yml` uses `ansible.builtin.fetch` to pull scripts back to the control node for code review without SSH-ing in.

### Key Ports & Services

- **STT API** (`127.0.0.1:8001`): OpenAI-compatible `/v1/audio/transcriptions` endpoint used by `curate_refs.py` for remote transcription.
- **faster-whisper** (in-process): Used locally by `filter_pure_sage.py` — no network call, runs `small.en` on CPU with int8 quantization.

### Audio Processing Chain (ffmpeg)

All final clips pass through:
- `highpass=f=85` (or `f=80` for finetune clips) — removes rumble
- `afftdn=nf=-25` — FFT-based noise reduction
- `loudnorm=I=-16:TP=-1.5:LRA=7` — EBU R128 loudness normalization
- `-ar 32000 -ac 1 -c:a pcm_s16le` — 32 kHz mono 16-bit PCM output

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **TTS** | Text-to-Speech | The end goal — training a voice model that speaks as Raphael |
| **STT** | Speech-to-Text | Used to transcribe raw clips for quality filtering and alignment |
| **SNR** | Signal-to-Noise Ratio | Primary quality metric; clips with low SNR are rejected |
| **RMS** | Root Mean Square | Measures audio amplitude; used to compute SNR from frame energy |
|

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 09:06 AM EST.*
