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

The inline `harvest_dataset.py` script parses `sources.txt`, downloads audio via yt-dlp (implied by URL handling), and uses ffmpeg to silence-slice the raw audio into individual clips. Key parameters:

- **`--noise-db`**: default `-26.0` dB threshold for silence detection
- **`--min-silence`**: `0.30` seconds of silence required to trigger a cut
- **`--min-len`** / **`--max-len`**: clips must be between 1.8 and 11.0 seconds

An incremental log (`.sliced_raw.log`) tracks which clips have already been processed, making the harvester idempotent across re-runs. Output lands in `/opt/raphael-tts/dataset/wavs/` as `raphael_NNNN.wav` files.

### 2. Curation & Vocal Isolation (`curate_refs.py`)

**Target:** `orin-nano`, deployed via the `curate-raphael-refs.yml` playbook.

The playbook copies `curate_refs.py` from `homelab-iac/files/` to `{{ dataset_root }}/curate_refs.py` (owned by `maynard`, mode `0755`), then executes it inside a dedicated virtualenv (`{{ curator_venv }}/bin/python3`). The script runs with `become: false` — no root privileges needed.

**How `curate_refs.py` works internally:**

1. **Pre-screening:** Scans all `.wav` files in `/opt/raphael-tts-dataset/raw/`, computes duration, RMS energy, and a frame-based SNR estimate (15th-percentile noise floor vs. 85th-percentile speech level). Clips must be 4.0–11.0 seconds. A composite score (`snr_db − duration_penalty`) ranks them; the top 25 are shortlisted.

2. **Vocal stem isolation:** Uses the `audio_separator` library with the `UVR-MDX-NET-Inst_HQ_3.onnx` model to separate vocals from background music/noise. Output goes to `/opt/raphael-tts-dataset/isolated/`.

3. **Speech-to-text transcription:** Sends each isolated vocal clip to a local STT service at `127.0.0.1:8001` via a multipart HTTP POST to `/v1/audio/transcriptions` (OpenAI Whisper-compatible API). The returned transcript text is used for downstream filtering.

4. **Output:** Curated clips land in `/opt/raphael-tts-dataset/curated/`.

After execution, the playbook prints the top 5 curated reference clips via `ansible.builtin.debug`.

### 3. Great Sage Filtering (`filter_pure_sage.py`)

**Location:** `/opt/raphael-tts-dataset/filter_pure_sage.py`

This script applies two regex filters to the transcribed clips:

- **`SAGE_START_RE`** — matches clips that *begin* with Great Sage's characteristic speech patterns: `"notice"`, `"answer"`, `"confirmed"`, `"understood"`, `"report"`, `"warning"`, `"affirmative"`, `"acquisition"`, `"analysis"`, `"unique skill"`, `"deletion of data"`, etc.
- **`RIMURU_NOISE_RE`** — rejects clips containing casual/human speech markers: `"gonna"`, `"wanna"`, `"dude"`, `"heck"`, `"slime"`, `"baldi"`, `"p-ha"`, `"shabam"`, etc.

Clips that pass both filters are moved to `/opt/raphael-tts-dataset/pure_sage/`. The script also re-transcribes using a local word-level STT function for verification.

### 4. Model Fine-Tuning (`run_sage_finetune.py`)

**Location:** `/opt/gpt-sovits/repo/`, runs on `orin-nano` with GPU access.

This script fine-tunes **GPT-SoVITS v2** on the curated Great Sage clips. It operates in five stages:

| Step | Action |
|---|---|
| 1/5 | Extract phonemes & BERT features (Chinese-RoBERTa-wwm-ext-large) |
| 2/5 | Train S2 (semantic token) model from `s2G2333k.pth` pretrained weights |
| 3/5 | Train S2D (discriminator) from `s2D2333k.pth` |
| 4/5 | Train S1 (BERT-based duration predictor) from `s1bert25hz` checkpoint |
| 5/5 | Export final weights to `/opt/gpt-sovits/custom_weights/` |

**Data preparation:** Each clip from the `CLIPS` list (8 hand-picked Great Sage lines with known IDs like `0008`, `0009`, `0021`) is sourced from the isolated vocals directory, then processed through ffmpeg with an 80 Hz highpass filter, resampled to 32 kHz mono PCM. A `train.list` file maps each WAV path to the experiment name `raphael_sage` with its English transcript.

**Key paths:**

- Pretrained models: `/opt/gpt-sovits/repo/GPT_SoVITS/pretrained_models/`
- Experiment logs: `/opt/raphael-tts-dataset/train_sage/logs/raphael_sage/`
- Final weights: `/opt/gpt-sovits/custom_weights/`
- Python binary: `/opt/gpt-sovits/venv/bin/python3`
- CUDA: pinned to device `0` via `_CUDA_VISIBLE_DEVICES`

### 5. Inspection Playbook (`inspect-tts-env.yml`)

**Target:** `orin-nano`, `gather_facts: false`.

A lightweight maintenance playbook that fetches `curate_refs.py` and `filter_pure_sage.py` from `/opt/raphael-tts-dataset/` on `orin-nano` back to the control node at `/tmp/orin-tts-inspect/`. Used for periodic code review without SSH-ing into the worker.

---

## Data Flow Summary

```
pi4-worker-01                          orin-nano
─────────────                          ─────────
sources.txt (YouTube URLs + timestamps)
        │
        ▼
harvest_dataset.py ──► raw/*.wav ──────► /opt/raphael-tts-dataset/raw/
                                               │
                                               ▼
                                         curate_refs.py
                                         (SNR scoring → top 25)
                                               │
                                               ▼
                                         UVR-MDX-NET vocal isolation
                                               │
                                               ▼
                                         isolated/*.wav
                                               │
                                               ▼
                                         STT @ 127.0.0.1:8001
                                               │
                                               ▼
                                         filter_pure_sage.py
                                         (regex: Sage speech only)
                                               │
                                               ▼
                                         pure_sage/ → train_sage/
                                               │
                                               ▼
                                         run_sage_finetune.py
                                         (GPT-SoVITS v2, 5-stage)
                                               │
                                               ▼
                                         custom_weights/raphael_sage
```

---

## Ports & Services

| Service | Host | Port | Role |
|---|---|---|---|
| STT (Whisper-compatible) | `orin-nano` | `8001` | Transcribes isolated vocal clips |
| GPT-SoVITS training | `orin-nano` | GPU 0 | Model fine-tuning (no network port; runs as subprocess) |

---

## Deployment Mechanics

All playbooks are idempotent and re-runnable. The harvester uses `.sliced_raw.log` to skip already-processed clips. The curation playbook copies scripts fresh each run (ensuring the latest version). The fine-tuning script creates output directories with `mkdir(parents=True, exist_ok=True)` and overwrites experiment logs on re-run. The `inspect-tts-env.yml` playbook uses `ansible.builtin.fetch` with `flat: true` to pull files without preserving directory structure, making review trivial.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 13:23 UTC.*
