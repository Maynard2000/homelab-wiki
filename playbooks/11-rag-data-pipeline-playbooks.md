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
- **S1 full** — five ranges spanning the full episode

The playbook then deploys `harvest_dataset.py` inline. This script:

1. Parses `sources.txt` for URL + timestamp pairs.
2. Uses `yt-dlp` (or equivalent) to download each source.
3. Applies an **ffmpeg silence-slicer** to cut audio at natural pauses.
4. Writes numbered clips (`raphael_0001.wav`, `raphael_0002.wav`, …) into `wavs/`.
5. Maintains a `.sliced_raw.log` for incremental re-runs — already-processed clips are skipped.

### 2. Curation & Vocal Isolation (`curate_refs.py`)

**Target:** `orin-nano`, dataset root `/opt/raphael-tts-dataset/`.

This is the quality gate. It operates in three phases:

- **Pre-screening:** Every raw WAV is analyzed for duration (4–11 s window) and SNR (signal-to-noise ratio in dB). Clips are scored as `snr_db − duration_penalty`, where the penalty grows linearly away from the ideal 6.5 s target. Only the **top 25** clips advance.
- **Vocal stem isolation:** The shortlisted clips are fed through **UVR-MDX-NET-Inst_HQ_3** (an ONNX-based music/vocal separator via `audio-separator`). Only the vocal stem is kept; instrumental bleed is discarded.
- **STT transcription:** Each isolated clip is sent to a local Whisper-compatible STT endpoint at `127.0.0.1:8001` (`/v1/audio/transcriptions`). The returned text is used for downstream alignment and quality verification.

Final curated clips land in `/opt/raphael-tts-dataset/curated/`.

### 3. Fine-Tuning (`run_sage_finetune.py`)

**Target:** `orin-nano`, GPT-SoVITS v2 repo at `/opt/gpt-sovits/repo`.

This script drives a **5-stage training pipeline**:

1. **Preparation** — Selected clips (8 hardcoded IDs with known dialogue text) are re-encoded via ffmpeg: highpass at 80 Hz, resampled to 32 kHz mono PCM S16LE. A `train.list` manifest is written mapping each WAV to its transcript.
2. **Phoneme & BERT feature extraction** — Uses Chinese-RoBERTa-wwm-ext-large for BERT features and Chinese-HuBERT-base for phoneme alignment.
3. **S2 model training** — Fine-tunes the S2G (generator) and S2D (discriminator) from pretrained checkpoints (`s2G2333k.pth`, `s2D2333k.pth`).
4. **S1 model training** — Fine-tunes the BERT-based text encoder from `s1bert25hz-5kh-longer` checkpoint.
5. **Weight export** — Final weights are saved to `/opt/gpt-sovits/custom_weights/`.

All training runs on CUDA device 0 with `is_half=False` (full precision).

### 4. Inspection Playbook (`inspect-tts-env.yml`)

A lightweight diagnostic playbook that uses `ansible.builtin.fetch` to pull `curate_refs.py` and `filter_pure_sage.py` from `orin-nano` to the control node at `/tmp/orin-tts-inspect/`. Useful for code review without SSH-ing into the node.

---

## Data Flow Summary

```
worker-01                          orin-nano
─────────                          ─────────
sources.txt (URLs+timestamps)
    │
    ▼
harvest_dataset.py ──raw WAVs──►  /opt/raphael-tts-dataset/raw/
                                       │
                                       ▼
                                  curate_refs.py
                                  (pre-screen → isolate → STT)
                                       │
                                       ▼
                                  /opt/raphael-tts-dataset/curated/
                                       │
                                       ▼
                                  run_sage_finetune.py
                                  (GPT-SoVITS v2 training)
                                       │
                                       ▼
                                  /opt/gpt-sovits/custom_weights/
```

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **TTS** | Text-to-Speech | The end goal — a custom voice model that speaks like Raphael |
| **STT** | Speech-to-Text | Used in curation to transcribe isolated clips for verification |
| **SNR** | Signal-to-Noise Ratio | Key quality metric; clips with low SNR are rejected pre-isolation |
| **RMS** | Root Mean Square | Measures audio loudness; used in SNR calculation |
| **ONNX** | Open Neural Network Exchange | Format for the UVR-MDX vocal separation model |
| **UVR** | Universal Voice Remover | The MDX-NET model family used for vocal/instrumental splitting |
| **BERT** | Bidirectional Encoder Representations from Transformers | Feature extractor in GPT-SoVITS S1 stage |
| **GPU** | Graphics Processing Unit | Required for GPT-SoVITS training on `orin-nano` |
| **IaC** | Infrastructure as Code | Ansible playbooks make the entire pipeline reproducible |
| **PCM** | Pulse Code Modulation | Raw audio format (S16LE = signed 16-bit little-endian) |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's GPU compute platform for training |
| **RAG**

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 05:05 AM EST.*
