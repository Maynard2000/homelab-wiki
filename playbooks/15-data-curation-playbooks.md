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

### `curate_refs.py` — General Curation Pipeline

1. **Pre-screening:** Scans all `.wav` files in `raw/`, computes duration, RMS energy, and SNR (signal-to-noise ratio) using frame-level analysis. Clips must be 4–11 seconds with a score that penalizes deviation from the ideal ~6.5s target.
2. **Shortlisting:** Top 25 clips by score advance to the next stage.
3. **Vocal stem isolation:** Runs **UVR-MDX-NET-Inst_HQ_3** (a high-quality music source separation model) via `audio-separator` to split vocals from background music/noise.
4. **Transcription:** Sends each isolated vocal stem to the local STT service at `127.0.0.1:8001` (OpenAI-compatible `/v1/audio/transcriptions` endpoint) to get a text transcript.
5. **Output:** Cleaned, denoised clips land in `curated/` ready for training.

### `filter_pure_sage.py` — Character-Specific Mining

1. **Transcription with word timestamps:** Uses `faster-whisper` (small.en model, int8 quantized, CPU) with VAD filtering to get word-level timing.
2. **Regex matching:** Filters clips that start with Great Sage–style phrases (e.g., "Notice", "Answer", "Confirmed", "Analysis complete") while excluding casual/Rimuru-noise words ("gonna", "dude", "slime").
3. **Stem isolation + cleanup:** Same MDX separation, then `ffmpeg` applies highpass at 85 Hz, FFT denoise, loudness normalization (−16 LUFS), resamples to 32 kHz mono PCM.
4. **Output:** Writes `pure_sage_manifest.json` with transcripts and file paths.

### `run_sage_finetune.py` — GPT-SoVITS Fine-Tuning

1. **Training list assembly:** Takes 8 hand-picked clips from `isolated/`, normalizes them (highpass 80 Hz, 32 kHz mono), and writes a `train.list` file mapping audio paths to transcripts.
2. **5-stage pipeline:** Extracts phonemes & BERT features → prepares HuBERT features → trains S2G (semantic-to-mel) → trains S2D (duration predictor) → trains S1 (text-to-semantic).
3. **Pretrained models:** Uses GPT-SoVITS v2 pretrained checkpoints (`s2G2333k.pth`, `s2D2333k.pth`, `s1bert25hz`), Chinese RoBERTa for BERT features, and Chinese HuBERT for audio features.
4. **Output:** Fine-tuned weights saved to `/opt/gpt-sovits/custom_weights/`.

---

## 3. How It's Wired Together

### Data Flow

```
raw/*.wav
  │
  ├─► curate_refs.py ──► isolated/ ──► curated/
  │         │
  │         └─► STT API (127.0.0.1:8001)
  │
  ├─► filter_pure_sage.py ──► pure_sage/ + manifest.json
  │         │
  │         └─► faster-whisper (local, CPU)
  │
  └─► run_sage_finetune.py ──► train_sage/ ──► custom_weights/
            │
            └─► GPT-SoVITS v2 (GPU, orin-nano)
```

### Deployment Details

- **Ansible** copies Python scripts to `orin-nano` and executes them via the dedicated venv.
- **Dependencies** installed by `curate-raphael-refs.yml`: `numpy<2`, `onnxruntime`, `audio-separator[cpu]`.
- **`inspect-tts-env.yml`** uses `ansible.builtin.fetch` to pull `curate_refs.py` and `filter_pure_sage.py` back to the control node for review — a read-only inspection workflow.
- **`mine-sage-dataset.yml`** deploys `mine_and_align_sage.py` and runs it, capturing stdout for a mining summary.
- **No systemd units** — these are on-demand playbooks, not daemons. The STT service at port 8001 is the only persistent service dependency.
- **GPU usage:** `run_sage_finetune.py` sets `_CUDA_VISIBLE_DEVICES=0` and `is_half=False` (full precision) for training on orin-nano's GPU.

### Key Ports & Endpoints

- **STT API:** `127.0.0.1:8001` — OpenAI-compatible transcription endpoint (multipart form-data upload, returns JSON with `text` field).
- **No external network calls** — all processing is local to orin-nano.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **TTS** | Text-to-Speech | The end goal — training a voice model that speaks like Raphael |
| **STT** | Speech-to-Text | Used to transcribe audio clips for alignment and filtering |
| **SNR** | Signal-to-Noise Ratio | Quality metric; higher SNR = cleaner audio for training |
| **RMS** | Root Mean Square | Measures audio energy/loudness per frame |
| **MDX** | Music Demixing (UVR-MDX-NET)

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 11:39 AM EST.*
