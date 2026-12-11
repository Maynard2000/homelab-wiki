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

---

## 2. What Each Script Does (Plain English)

### `curate_refs.py` — General Reference Clip Curator

1. **Pre-screens** all raw `.wav` files by duration (4–11 s) and SNR score. SNR is estimated by comparing the 85th-percentile frame RMS against the 15th-percentile noise floor.
2. **Shortlists** the top 25 clips by composite score (SNR minus a duration penalty centred on 6.5 s).
3. **Vocal stem isolation** via `audio-separator` using the `UVR-MDX-NET-Inst_HQ_3.onnx` model — strips music/background, keeps voice only.
4. **Transcription** by POSTing each clip to the local STT service at `127.0.0.1:8001/v1/audio/transcriptions` (OpenAI-compatible API).
5. **Outputs** cleaned clips to `/opt/raphael-tts-dataset/curated/`.

### `filter_pure_sage.py` — Character-Specific Clip Filter

1. **Transcribes** every raw clip using a local `faster-whisper` model (`small.en`, int8 on CPU) with word-level timestamps and VAD filtering.
2. **Regex matching**: keeps clips whose transcript starts with a Great Sage phrase (`notice`, `answer`, `confirmed`, `analysis`, etc.) and **rejects** clips containing Rimuru noise words (`gonna`, `dude`, `slime`, `baldi`, etc.).
3. **Vocal isolation** (same MDX model) then **ffmpeg cleanup**: highpass at 85 Hz, FFT denoise, loudness normalisation to −16 LUFS, resampled to 32 kHz mono PCM.
4. Writes `pure_sage_manifest.json` with clip metadata and transcripts.

### `run_sage_finetune.py` — GPT-SoVITS Fine-Tuning Driver

1. **Assembles** a `train.list` from a hardcoded set of Great Sage clips (IDs 0008, 0009, 0021, etc.), each ffmpeg-normalised to 32 kHz mono.
2. **Runs the 5-stage GPT-SoVITS pipeline**: phoneme/BERT extraction → S2 semantic fine-tune → S2 acoustic fine-tune → S1 duration predictor → export.
3. **Exports** final weights to `/opt/gpt-sovits/custom_weights/`.

### `mine_and_align_sage.py` — Autonomous Dataset Miner

Deployed and executed via the `mine-sage-dataset.yml` Ansible playbook. Mines additional Great Sage clips from source material and aligns transcripts to audio for training readiness.

---

## 3. Ansible Playbooks & Deployment

| Playbook | Target Host | Action |
|----------|-------------|--------|
| `curate-raphael-refs.yml` | `orin-nano` | Installs venv, deps, deploys & runs `curate_refs.py` |
| `mine-sage-dataset.yml` | `orin-nano` | Deploys & runs `mine_and_align_sage.py` |
| `inspect-tts-env.yml` | `orin-nano` | Fetches curation scripts to `/tmp/` for review |

**Key dependencies installed by `curate-raphael-refs.yml`:**

- `numpy<2`, `onnxruntime`, `audio-separator[cpu]` — for stem separation
- `faster-whisper` — for local STT in `filter_pure_sage.py`
- `ffmpeg` — system-level for audio normalisation

**Data flow:**

```
raw/*.wav → pre-screen (SNR/duration) → MDX vocal isolation
  → isolated/*(Vocals)*.wav → ffmpeg denoise+normalise
  → curated/ or pure_sage/ → train_sage/train.list
  → GPT-SoVITS fine-tune → custom_weights/
```

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **TTS** | Text-to-Speech | The end goal — training a voice model that speaks as Raphael |
| **STT** | Speech-to-Text | Used to transcribe raw clips for filtering and alignment |
| **SNR** | Signal-to-Noise Ratio | Primary quality metric for pre-screening audio clips |
| **RMS** | Root Mean Square | Measures audio amplitude; used to compute SNR |
| **MDX** | Music Demixing (model family) | `UVR-MDX-NET-Inst_HQ_3` separates vocals from background |
| **VAD** | Voice Activity Detection | `faster-whisper` uses VAD to skip silence in transcription |
| **LUFS** | Loudness Units relative to Full Scale | Target loudness (−16 LUFS) for consistent training volume |
| **BERT** | Bidirectional Encoder Representations from Transformers | GPT-SoVITS extracts BERT features for phoneme alignment |
| **Venv** | Virtual Environment | Isolates Python deps per project to avoid conflicts |
| **IaC** | Infrastructure as Code | Ansible playbooks make dataset pipeline reproducible |
| **PCM** | Pulse Code Modulation | Raw audio format (`pcm_s16le`) used for final training clips |
| **FFT** | Fast Fourier Transform | `afftdn` filter uses FFT-based denoising on vocal stems |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 05:21 AM EST.*
