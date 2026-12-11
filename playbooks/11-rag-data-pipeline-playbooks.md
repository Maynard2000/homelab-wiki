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
- **EP2** — a single 7-minute block
- **S1 full** — five ranges spanning the full episode

The playbook then deploys `harvest_dataset.py` inline. This script:

1. Parses `sources.txt` for URL + timestamp pairs.
2. Uses `yt-dlp` (or equivalent) to download each source video.
3. Runs `ffmpeg` to silence-slice the downloaded audio into individual clips, naming them sequentially (`raphael_0001.wav`, `raphael_0002.wav`, …).
4. Tracks progress via a `.sliced_raw.log` file so re-runs are incremental — already-processed clips are skipped.

Output lands in `/opt/raphael-tts/dataset/wavs/`.

---

### 2. Curation & Vocal Isolation (`curate_refs.py`)

**Target:** `orin-nano`, dataset root at `/opt/raphael-tts-dataset/`.

The `curate-raphael-refs.yml` playbook sets up a Python virtualenv (`curator_venv`) on `orin-nano`, installing `numpy<2`, `onnxruntime`, and `audio-separator[cpu]`. It then copies `curate_refs.py` into the dataset root and executes it.

The curation script runs a **two-pass filtering pipeline**:

**Pass 1 — Pre-screening (no GPU):**
- Scans all `.wav` files in `/opt/raphael-tts-dataset/raw/`.
- Computes per-clip **SNR** (signal-to-noise ratio in dB) using frame-level RMS analysis (50 ms frames, 15th/85th percentile split).
- Applies a **duration penalty**: clips between 4.5–9.5 s are preferred (penalty = `|duration − 6.5| × 1.2`); clips outside 4–11 s are discarded.
- Sorts by composite score and shortlists the **top 25 clips**.

**Pass 2 — MDX vocal stem isolation:**
- Loads the `UVR-MDX-NET-Inst_HQ_3.onnx` model via `audio-separator`.
- Separates each shortlisted clip into vocal and instrumental stems.
- Keeps only the vocal stem files (identified by `"Vocals"` in the filename).
- Writes isolated vocals to `/opt/raphael-tts-dataset/isolated/`.

**Transcription step:**
- Each isolated vocal clip is sent to a local **STT** (speech-to-text) service at `127.0.0.1:8001` via a multipart HTTP POST to `/v1/audio/transcriptions` (Whisper-compatible API).
- Transcribed text is used for downstream quality validation and training label generation.

Final curated candidates land in `/opt/raphael-tts-dataset/curated/`.

---

### 3. Model Fine-Tuning (`run_sage_finetune.py`)

**Target:** `orin-nano`, using the GPT-SoVITS v2 framework at `/opt/gpt-sovits/repo/GPT_SoVITS/`.

This script fine-tunes a custom voice model (`raphael_sage`) from a hardcoded set of **8 curated clips** (IDs `0008` through `0161`), each paired with its exact English dialogue text.

**Data preparation:**
- Each source clip from `isolated/` is re-processed with `ffmpeg`: highpass filter at 80 Hz, resampled to 32 kHz mono, PCM 16-bit.
- A `train.list` file is generated in GPT-SoVITS format: `path|experiment_name|language|text`.

**Training pipeline (5 stages):**

| Stage | What It Does |
|---|---|
| 1/5 | Extract phonemes & BERT features (Chinese RoBERTa + HuBERT) |
| 2/5 | Fine-tune S2 (semantic) model from pretrained `s2G2333k.pth` |
| 3/5 | Fine-tune S2D (duration predictor) from `s2D2333k.pth` |
| 4/5 | Fine-tune S1 (text-to-semantic) from `s1bert25hz` checkpoint |
| 5/5 | Export final weights to `/opt/gpt-sovits/custom_weights/` |

All stages run on CUDA device 0, with `PYTHONPATH` set to include both the repo root and `GPT_SoVITS/` directory.

---

### 4. Inspection Playbook (`inspect-tts-env.yml`)

A lightweight diagnostic playbook targeting `orin-nano`. It uses `ansible.builtin.fetch` to pull `curate_refs.py` and `filter_pure_sage.py` from `/opt/raphael-tts-dataset/` back to the control node at `/tmp/orin-tts-inspect/`. Useful for code review without SSH-ing into the node.

---

## Data Flow Summary

```
worker-01                          orin-nano
─────────                          ─────────
sources.txt (YouTube URLs)
    │
    ▼
harvest_dataset.py ──wavs/──►  raw/
                                   │
                              curate_refs.py
                              (SNR screen → MDX isolate → STT)
                                   │
                              isolated/ ──► curated/
                                   │
                              run_sage_finetune.py
                              (GPT-SoVITS v2 fine-tune)
                                   │
                              custom_weights/raphael_sage
```

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 12:37 PM EST.*
