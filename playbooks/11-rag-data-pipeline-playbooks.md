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

This playbook creates the directory tree under `/opt/raphael-tts/dataset/` with subdirectories `raw/` and `wavs/`. It then populates a `sources.txt` file containing base64-encoded YouTube URLs paired with comma-separated timestamp ranges (e.g., `00:03:25-00:04:45`). These ranges pinpoint Great Sage dialogue segments from multiple anime episodes and clips. The base64 encoding keeps raw URLs out of plain-text logs and inventory.

The playbook also deploys `harvest_dataset.py` inline via `ansible.builtin.copy`. This script:

- Parses `sources.txt` for URL + timestamp pairs.
- Maintains a `.sliced_raw.log` for incremental runs (skips already-processed clips).
- Assigns sequential clip indices (`raphael_0001.wav`, `raphael_0002.wav`, …) by scanning existing files.
- Calls `yt-dlp` (or equivalent) to download each segment, then uses `ffmpeg` to silence-slice the raw audio into individual utterance-sized WAV files written to `wavs/`.

### 2. Curation & Scoring (`curate_refs.py`)

**Target:** `orin-nano`, dataset root at `/opt/raphael-tts-dataset/`.

The curation playbook (`curate-raphael-refs.yml`) sets up a Python virtualenv at `{{ curator_venv }}`, installs `numpy<2`, `onnxruntime`, and `audio-separator[cpu]`, then copies `curate_refs.py` into the dataset root.

`curate_refs.py` implements a three-pass quality funnel:

1. **Pre-screening** — Reads all WAVs from `raw/`, computes duration, RMS energy, and SNR (signal-to-noise ratio in dB) using frame-level RMS analysis. Clips must be 4–11 seconds long. A scoring formula penalizes durations far from the 6.5-second sweet spot. The top 25 clips by score are shortlisted.
2. **Vocal stem isolation** — Runs the UVR-MDX-NET-Inst_HQ_3 ONNX model via `audio-separator` to strip instrumental noise, keeping only the vocal stem. Output goes to `isolated/`.
3. **STT transcription** — Sends each isolated clip to a local Whisper-compatible STT endpoint at `127.0.0.1:8001` (`/v1/audio/transcriptions`) via multipart HTTP POST. Transcribed text is used to validate that the clip contains the expected dialogue.

Final curated clips land in `curated/`.

### 3. Fine-Tuning (`run_sage_finetune.py`)

**Target:** `orin-nano`, GPT-SoVITS v2 repo at `/opt/gpt-sovits/repo`.

This script takes the curated vocal isolates and produces a fine-tuned TTS model:

- **Audio prep** — Each clip is re-encoded via `ffmpeg` to 32 kHz mono PCM with an 80 Hz highpass filter, then written to `train_sage/wavs/` with a `train.list` manifest mapping file paths to speaker name (`raphael_sage`), language (`en`), and ground-truth text.
- **5-phase training** — The script orchestrates GPT-SoVITS v2's pipeline:
  1. Phoneme & BERT feature extraction (using `chinese-roberta-wwm-ext-large` and `chinese-hubert-base` pretrained models).
  2. S2 (semantic) model training from `s2G2333k.pth` / `s2D2333k.pth` pretrained weights.
  3. S1 (duration/prosody) model training from `s1bert25hz` checkpoint.
  4. VITS vocoder fine-tuning.
  5. Weight export to `/opt/gpt-sovits/custom_weights/`.

All steps run on `CUDA_VISIBLE_DEVICES=0` (single GPU on `orin-nano`).

### 4. Inspection Playbook (`inspect-tts-env.yml`)

A lightweight read-only playbook that uses `ansible.builtin.fetch` to pull `curate_refs.py` and `filter_pure_sage.py` from `orin-nano`'s `/opt/raphael-tts-dataset/` to the control node's `/tmp/orin-tts-inspect/`. Useful for code review without SSH-ing into the node.

---

## Data Flow Summary

```
worker-01                          orin-nano
─────────                          ─────────
sources.txt (YouTube URLs)
    │
    ▼
harvest_dataset.py ──WAVs──► /opt/raphael-tts-dataset/raw/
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
| **RAG** | Retrieval-Augmented Generation | The pipeline's name; this wiki page documents the data pipeline that feeds RAG knowledge bases with curated voice/text data. |
| **TTS** | Text-to-Speech | The end goal — producing a custom voice model of Raphael/Great Sage. |
| **STT** | Speech-to-Text | Used in curation to transcribe isolated vocal clips and verify dialogue accuracy via Whisper at `:8001`. |
| **SNR** | Signal-to-Noise Ratio | Key quality metric in `curate_refs.py`; clips with low SNR (noisy) are filtered out before isolation. |
| **RMS** | Root Mean Square | Measures audio energy per frame; used to compute SNR and detect silence. |
| **ONNX** | Open Neural Network Exchange | Portable model format; the UVR-MDX-NET isolation model runs as an

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 12:02 AM EST.*
