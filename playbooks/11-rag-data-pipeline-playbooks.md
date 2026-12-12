# RAG Data Pipeline Playbooks

## Overview

The RAG Data Pipeline is a multi-stage, Ansible-orchestrated system for harvesting, curating, and fine-tuning voice data to produce a custom TTS model of the Great Sage / Raphael character. It spans two worker nodes — an Alpine-based `worker-01` for raw audio harvesting and `orin-nano` for GPU-accelerated vocal isolation, scoring, and model training. The entire pipeline is driven by Ansible playbooks stored in `homelab-iac/playbooks/` and supporting Python scripts in `homelab-iac/files/`.

> **Note:** The node formerly named `pi4-worker-01` was renamed to `worker-01`. All references in inventory, telemetry, and playbooks now use `worker-01`. IP addresses for `worker-01` and `orin-nano` are not present in the provided Canonical Git Files — consult `inventory.ini` for exact IPv4 assignments.

---

## What Is Installed & Configured

| Component | Node | Purpose |
|---|---|---|
| `deploy_raphael_harvester.yml` | `worker-01` | Deploys harvester scripts & sources |
| `harvest_dataset.py` | `worker-01` | Downloads & silence-slices audio |
| `curate_refs.py` | `orin-nano` | Scores, isolates, transcribes clips |
| `run_sage_finetune.py` | `orin-nano` | Fine-tunes GPT-SoVITS v2 |
| `inspect-tts-env.yml` | `orin-nano` | Fetches curation scripts for inspection |

---

## Stage-by-Stage Breakdown

### 1. Harvester Deployment (`deploy_raphael_harvester.yml`)

**Target:** `worker-01` (Alpine Linux), runs as `maynard` with `become: true`.

This playbook creates the directory tree under `/opt/raphael-tts/dataset/` with subdirectories `raw/` and `wavs/`. It then populates a `sources.txt` file containing base64-encoded YouTube URLs paired with comma-separated timestamp ranges (e.g., `00:03:25-00:04:45`). These ranges pinpoint Great Sage dialogue segments across four source videos:

- **EP1** — five dialogue ranges
- **S2 clip** — one continuous 2:15 segment
- **EP2** — one 7-minute range
- **S1 full** — five ranges spanning multiple episodes

The playbook then deploys `harvest_dataset.py` inline via `ansible.builtin.copy`. This script:

1. Parses `sources.txt` for URL + timestamp pairs.
2. Uses `yt-dlp` (or equivalent) to download each source.
3. Runs `ffmpeg` silence-detection to slice audio into individual clips.
4. Writes numbered clips as `raphael_0001.wav`, `raphael_0002.wav`, etc. into `wavs/`.
5. Maintains a `.sliced_raw.log` for incremental re-runs (idempotent harvesting).

### 2. Curation & Vocal Isolation (`curate_refs.py`)

**Target:** `orin-nano`, dataset root at `/opt/raphael-tts-dataset/`.

The `curate-raphael-refs.yml` playbook sets up a Python virtualenv (`curator_venv`) on `orin-nano`, installing `numpy<2`, `onnxruntime`, and `audio-separator[cpu]`. It then copies `curate_refs.py` into the dataset root and executes it.

The curation script operates in three phases:

- **Pre-screening:** Reads all `.wav` files from `raw/`, computes duration, RMS energy, and SNR (signal-to-noise ratio) using frame-level analysis. Clips must be 4–11 seconds long. A composite score (`SNR − duration penalty`) ranks them.
- **Shortlisting:** Top 25 clips advance to the next stage.
- **MDX vocal stem isolation:** Uses the `UVR-MDX-NET-Inst_HQ_3.onnx` model via `audio-separator` to strip instrumental noise, keeping only the vocal stem. Output lands in `isolated/`.
- **STT transcription:** Each isolated clip is sent to a local Whisper-compatible STT endpoint at `127.0.0.1:8001` (`/v1/audio/transcriptions`) for text extraction. Transcripts are used for quality validation.

### 3. Fine-Tuning (`run_sage_finetune.py`)

**Target:** `orin-nano`, using GPT-SoVITS v2 at `/opt/gpt-sovits/repo`.

This script takes curated vocal clips from `isolated/`, resamples them to 32 kHz mono PCM via `ffmpeg` (with an 80 Hz highpass filter), and writes a `train.list` manifest. It then runs a 5-step GPT-SoVITS v2 fine-tuning pipeline:

1. **Phoneme & BERT feature extraction** — uses `chinese-roberta-wwm-ext-large` and `chinese-hubert-base` pretrained models.
2. **S2 model training** — starts from `s2G2333k.pth` / `s2D2333k.pth` pretrained weights.
3. **S1 model training** — starts from `s1bert25hz-5kh-longer` checkpoint.
4. **Inference & export** — generates test samples.
5. **Weight packaging** — copies final weights to `/opt/gpt-sovits/custom_weights/`.

All training runs on CUDA device 0 with `is_half: False` (full precision).

### 4. Environment Inspection (`inspect-tts-env.yml`)

A lightweight diagnostic playbook that uses `ansible.builtin.fetch` to pull `curate_refs.py` and `filter_pure_sage.py` from `orin-nano`'s `/opt/raphael-tts-dataset/` to the control node's `/tmp/orin-tts-inspect/` for offline review.

---

## Data Flow Summary

```
worker-01 (Alpine)          orin-nano (GPU)
──────────────────          ─────────────────
sources.txt (URLs)
    │
    ▼
harvest_dataset.py
    │  yt-dlp + ffmpeg
    ▼
raw/*.wav ──────────────►  curate_refs.py
                               │  SNR scoring + MDX isolation
                               ▼
                            isolated/*.wav
                               │  STT @ :8001
                               ▼
                            curated/ + transcripts
                               │
                               ▼
                            run_sage_finetune.py
                               │  GPT-SoVITS v2
                               ▼
                            custom_weights/
```

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **TTS** | Text-to-Speech | The end goal — a custom voice model for Raphael |
| **STT** | Speech-to-Text | Used to transcribe isolated clips for quality validation |
| **SNR** | Signal-to-Noise Ratio | Key metric for pre-screening raw audio clips |
| **RMS** | Root Mean Square | Measures audio energy; used in clip scoring |
| **MDX** | Music Demixing (UVR) | Model family that separates vocals from instruments |
| **BERT** | Bidirectional Encoder Representations from Transformers | Feature extractor in GPT-SoVITS pipeline |
| **PCM** | Pulse-Code Modulation | Raw audio format; clips are converted to `pcm_s16le` |
| **IaC** | Infrastructure as Code | The entire pipeline is declarative Ansible playbooks |
| **RAG** | Retrieval-Augmented Generation | This wiki page lives in the RAG knowledge base |
| **CUDA** | Compute Unified Device Architecture | NVIDIA GPU compute platform used for training |
| **ONNX** | Open

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 08:13 PM EST.*
