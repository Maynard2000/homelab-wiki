# RAG Data Pipeline Playbooks

## Overview

The RAG Data Pipeline is a multi-stage, Ansible-orchestrated system for harvesting, curating, and fine-tuning voice data to produce a custom TTS model of the Great Sage / Raphael character. It spans two worker nodes — an Alpine-based `pi4-worker-01` for raw audio harvesting and an `orin-nano` for GPU-accelerated vocal isolation, scoring, and model training. The entire pipeline is driven by Ansible playbooks stored in `homelab-iac/playbooks/` and supporting Python scripts in `homelab-iac/files/`.

---

## What Is Installed & Configured

| Component | Location | Purpose |
|---|---|---|
| `deploy_raphael_harvester.yml` | `playbooks/` | Deploys harvester scripts to `pi4-worker-01` |
| `harvest_dataset.py` | `/opt/raphael-tts/scripts/` | Downloads & silence-slices source audio |
| `curate_refs.py` | `/opt/raphael-tts-dataset/` | Scores, isolates vocals, transcribes clips |
| `filter_pure_sage.py` | `/opt/raphael-tts-dataset/` | Filters clips to Great Sage speech only |
| `run_sage_finetune.py` | `/opt/gpt-sovits/repo/` | Fine-tunes GPT-SoVITS v2 on curated clips |
| `inspect-tts-env.yml` | `playbooks/` | Fetches curation scripts from `orin-nano` for review |

---

## Stage-by-Stage Breakdown

### 1. Harvester Deployment (`deploy_raphael_harvester.yml`)

**Target:** `pi4-worker-01` (Alpine Linux), runs as `maynard` with `become: true`.

This playbook creates the directory tree under `/opt/raphael-tts/dataset/` with subdirectories `raw/` and `wavs/`. It then populates a `sources.txt` file containing base64-encoded YouTube URLs paired with comma-separated timestamp ranges (e.g., `00:03:25-00:04:45`). These ranges pinpoint Great Sage dialogue segments across multiple episodes.

The inline `harvest_dataset.py` script parses `sources.txt`, downloads audio via yt-dlp, and uses ffmpeg to silence-slice the raw audio into individual clips. Key parameters:

- **`--noise-db`**: default `-26.0` dB threshold for silence detection
- **`--min-silence`**: `0.30` seconds of silence required to trigger a cut
- **`--min-len`** / **`--max-len`**: clips must be between 1.8 and 11.0 seconds

An incremental log (`.sliced_raw.log`) tracks which clips have already been processed, making the harvester idempotent across re-runs. Output lands in `/opt/raphael-tts/dataset/wavs/` as `raphael_NNNN.wav` files.

### 2. Curation & Vocal Isolation (`curate_refs.py`)

**Target:** `orin-nano`, deployed via `curate-raphael-refs.yml`.

The playbook copies `curate_refs.py` from `homelab-iac/files/` to `/opt/raphael-tts-dataset/curate_refs.py` (owned by `maynard`, mode `0755`), then executes it inside a dedicated virtualenv (`{{ curator_venv }}/bin/python3`).

The script operates in three phases:

1. **Pre-screening:** Scans all `*.wav` files in `/opt/raphael-tts-dataset/raw/`, computes RMS energy, frame-level SNR (speech level at 85th percentile vs. noise floor at 15th percentile), and a duration penalty centered on 6.5 seconds. Clips between 4.0–11.0 seconds are ranked by score; the top 25 are shortlisted.

2. **Vocal stem isolation:** Uses the `audio_separator` library with the `UVR-MDX-NET-Inst_HQ_3.onnx` model to extract the vocal stem from each shortlisted clip. Output goes to `/opt/raphael-tts-dataset/isolated/`.

3. **STT transcription:** Each isolated clip is sent via multipart HTTP POST to a local speech-to-text service at `127.0.0.1:8001` (`/v1/audio/transcriptions` endpoint). The returned transcript text is used for downstream filtering.

Final curated clips land in `/opt/raphael-tts-dataset/curated/`.

### 3. Great Sage Filtering (`filter_pure_sage.py`)

**Target:** `orin-nano`, lives at `/opt/raphael-tts-dataset/filter_pure_sage.py`.

This script applies two regex filters to separate Great Sage dialogue from Rimuru's casual speech:

- **`SAGE_START_RE`** — matches formal, system-like phrases: *"notice", "answer", "confirmed", "understood", "report", "warning", "affirmative", "unique skill", "deletion of data"*, etc.
- **`RIMURU_NOISE_RE`** — rejects clips containing casual contractions and exclamations: *"gonna", "wanna", "dude", "heck", "slime", "awesome"*, etc.

Clips that match the Sage pattern and contain no Rimuru noise markers are moved to `/opt/raphael-tts-dataset/pure_sage/`.

### 4. Model Fine-Tuning (`run_sage_finetune.py`)

**Target:** `orin-nano`, runs from `/opt/gpt-sovits/repo/` using the venv at `/opt/gpt-sovits/venv/bin/python3`.

This script fine-tunes **GPT-SoVITS v2** on a hardcoded set of 8 verified Great Sage clips (IDs `0008`, `0009`, `0021`, `0026`, `0038`, `0113`, `0134`, `0161`). For each clip it:

1. Copies the isolated vocal WAV from `/opt/raphael-tts-dataset/isolated/` into `/opt/raphael-tts-dataset/train_sage/wavs/`
2. Applies ffmpeg preprocessing: highpass at 80 Hz, resample to 32 kHz mono, PCM s16le encoding
3. Builds a `train.list` file mapping each WAV to its transcript text

The training pipeline runs five steps using GPT-SoVITS pretrained models:

| Step | Purpose |
|---|---|
| 1/5 | Extract phonemes & BERT features (Chinese RoBERTa WWM Ext Large) |
| 2/5 | Extract HuBERT features (Chinese HuBERT Base) |
| 3/5 | Train S2 (semantic) model from `s2G2333k.pth` |
| 4/5 | Train S2D (discriminator) from `s2D2333k.pth` |
| 5/5 | Export final weights to `/opt/gpt-sovits/custom_weights/` |

All training runs on CUDA device 0, experiment name `raphael_sage`, logs under `/opt/raphael-tts-dataset/train_sage/logs/raphael_sage/`.

### 5. Inspection Playbook (`inspect-tts-env.yml`)

A lightweight read-only playbook targeting `orin-nano` that uses `ansible.builtin.fetch` to pull `curate_refs.py` and `filter_pure_sage.py` from `/opt/raphael-tts-dataset/` into `/tmp/orin-tts-inspect/` on the control node. This enables offline review without SSH-ing into the worker.

---

## Data Flow Summary

```
pi4-worker-01                          orin-nano
─────────────                          ─────────
sources.txt (URLs+timestamps)
    │
    ▼
harvest_dataset.py ──► wavs/ ──► [transfer] ──► raw/
                                                      │
                                                      ▼
                                              curate_refs.py
                                              (SNR score → MDX isolate → STT)
                                                      │
                                                      ▼
                                              filter_pure_sage.py
                                              (regex → pure_sage/)
                                                      │
                                                      ▼
                                              run_sage_finetune.py
                                              (GPT-SoVITS v2 training)
                                                      │
                                                      ▼
                                              custom_weights/raphael_sage/
```

The pipeline is fully idempotent at the harvester stage (incremental log) and uses Ansible's `copy` + `command` pattern for deterministic deployment on the GPU node.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 12:57 AM EST.*
