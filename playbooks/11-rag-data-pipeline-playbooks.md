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

This playbook creates the directory tree under `/opt/raphael-tts/dataset/` with subdirectories `raw/` and `wavs/`. It then populates a `sources.txt` file containing base64-encoded YouTube URLs paired with comma-separated timestamp ranges (e.g., `00:03:25-00:04:45`). These ranges pinpoint Great Sage dialogue segments across four source videos (EP1, EP2, a Season 2 clip, and a full Season 1 episode).

The playbook also deploys `harvest_dataset.py` — an incremental batch harvester that:

- Reads `sources.txt`, parses URLs and timestamp ranges
- Uses `yt-dlp` (or similar) to download audio segments
- Runs `ffmpeg` silence-slicing to split long recordings into individual clips
- Names clips sequentially as `raphael_NNN.wav`
- Tracks progress via a `.sliced_raw.log` dedup file so re-runs skip already-processed sources

### 2. Curation & Scoring (`curate_refs.py`)

**Target:** `orin-nano`, dataset root at `/opt/raphael-tts-dataset/`.

This script performs a three-pass quality funnel:

1. **Pre-screening** — Reads all `.wav` files from `raw/`, computes duration, RMS energy, frame-level noise floor (15th percentile), speech level (85th percentile), and SNR in dB. Clips must be 4–11 seconds; a duration penalty is applied for deviation from the ideal ~6.5s target. The top 25 clips by score advance.

2. **Vocal stem isolation** — Uses the `audio-separator` library with the `UVR-MDX-NET-Inst_HQ_3.onnx` model to strip instrumental noise, outputting vocal-only WAVs to `isolated/`.

3. **STT transcription** — Sends each isolated clip to a local Whisper-compatible STT endpoint at `127.0.0.1:8001` via the `/v1/audio/transcriptions` API. Transcribed text is used to validate that the clip contains actual Raphael dialogue (not background music or narration).

Final candidates land in `curated/` with metadata.

### 3. Fine-Tuning (`run_sage_finetune.py`)

**Target:** `orin-nano`, using GPT-SoVITS v2 at `/opt/gpt-sovits/repo`.

This script orchestrates a five-stage training pipeline:

- **Preparation** — Selects 8 hand-picked clips from `isolated/`, resamples them to 32 kHz mono PCM via `ffmpeg` (highpass at 80 Hz), and writes a `train.list` manifest mapping each WAV to its transcript text.
- **Feature extraction** — Runs BERT phoneme extraction and HuBERT feature extraction using pretrained models (`chinese-roberta-wwm-ext-large`, `chinese-hubert-base`).
- **S2 model training** — Fine-tunes the SoVITS S2 (semantic-to-spectral) model starting from `s2G2333k.pth` / `s2D2333k.pth` pretrained weights.
- **S1 model training** — Fine-tunes the S1 (text-to-semantic) model from `s1bert25hz-5kh-longer` checkpoint.
- **Export** — Copies final weights to `/opt/gpt-sovits/custom_weights/`.

All GPU work targets `CUDA_VISIBLE_DEVICES=0` on `orin-nano`.

### 4. Inspection Playbook (`inspect-tts-env.yml`)

A lightweight Ansible playbook that uses `ansible.builtin.fetch` to pull `curate_refs.py` and `filter_pure_sage.py` from `orin-nano:/opt/raphael-tts-dataset/` to the control node's `/tmp/orin-tts-inspect/` for offline review.

---

## Data Flow Summary

```
worker-01                          orin-nano
─────────                          ─────────
sources.txt → harvest_dataset.py  →  raw/*.wav
                                         ↓
                                    curate_refs.py (pre-screen → isolate → STT)
                                         ↓
                                    isolated/*.wav → curated/
                                         ↓
                                    run_sage_finetune.py
                                         ↓
                                    custom_weights/ (deployable TTS model)
```

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **RAG** | Retrieval-Augmented Generation | The pipeline name; this dataset feeds Raphael's knowledge retrieval system |
| **TTS** | Text-to-Speech | The end goal — a custom voice model that sounds like Raphael |
| **SNR** | Signal-to-Noise Ratio | Quality metric used to pre-screen audio clips; higher = cleaner speech |
| **RMS** | Root Mean Square | Measures average audio energy; helps distinguish speech from silence |
| **STT** | Speech-to-Text | Whisper endpoint transcribes clips to verify dialogue content |
| **MDX** | Music Demixing (UVR MDX-NET) | Neural model that separates vocals from instruments in audio |
| **BERT** | Bidirectional Encoder Representations from Transformers | Extracts phoneme/linguistic features for the TTS model |
| **HuBERT** | Hidden-Unit BERT | Self-supervised speech representation model used for feature extraction |
| **PCM** | Pulse-Code Modulation | Raw uncompressed audio format; target output is 16-bit PCM at 32 kHz |
| **IaC** | Infrastructure as Code | Ansible playbooks in `homelab-iac/` make the entire pipeline reproducible |
| **GPU** | Graphics Processing Unit | `orin-nano` uses CUDA GPU acceleration for model training |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's GPU computing platform; training targets device 0 |
| **WAV** | Waveform Audio File Format | Container format for all audio clips in the pipeline |
| **Venv** | Virtual Environment | Python isolation (`curator_venv`) prevents dependency conflicts on `orin-nano` |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 03:52 AM EST.*
