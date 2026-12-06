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

The playbook copies `curate_refs.py` to `{{ dataset_root }}/curate_refs.py` (owned by `maynard`, mode `0755`), then executes it using a dedicated virtualenv at `{{ curator_venv }}/bin/python3`. The script runs in three phases:

**Phase A — Pre-screening.** All `.wav` files in `/opt/raphael-tts-dataset/raw/` are analyzed for duration and SNR. Clips must be between 4.0 and 11.0 seconds. A scoring formula combines SNR (in dB) with a duration penalty centered around 6.5 seconds (the ideal TTS clip length). The top 25 clips by score are shortlisted.

**Phase B — Vocal stem isolation.** Using the `audio_separator` library with the `UVR-MDX-NET-Inst_HQ_3.onnx` model, each shortlisted clip is run through MDX-Net to extract the vocal stem. Output lands in `/opt/raphael-tts-dataset/isolated/`.

**Phase C — STT transcription.** Isolated vocal clips are sent to a local speech-to-text service at `127.0.0.1:8001` via a multipart HTTP POST to `/v1/audio/transcriptions`. Transcribed text is used for downstream filtering.

### 3. Sage Speech Filtering (`filter_pure_sage.py`)

This script reads from `/opt/raphael-tts-dataset/raw/` and `/opt/raphael-tts-dataset/isolated/`, then applies two regex filters:

- **`SAGE_START_RE`** — matches clips that begin with Great Sage's characteristic speech patterns ("notice", "answer", "confirmed", "understood", "report", "warning", "affirmative", etc.)
- **`RIMURU_NOISE_RE`** — rejects clips containing casual/human speech markers ("gonna", "wanna", "dude", "slime", "heck", etc.)

Clips passing both filters are copied to `/opt/raphael-tts-dataset/pure_sage/`.

### 4. Fine-Tuning (`run_sage_finetune.py`)

**Target:** `orin-nano`, runs under `/opt/gpt-sovits/venv/bin/python3`.

This script fine-tunes **GPT-SoVITS v2** on the curated Great Sage clips. It operates in five steps:

1. **Prepare training data** — Copies isolated vocal clips from `/opt/raphael-tts-dataset/isolated/` into `/opt/gpt-sovits/dataset/train_sage/wavs/`, applying ffmpeg post-processing (highpass at 80 Hz, resample to 32 kHz mono, PCM S16LE). Builds a `train.list` manifest mapping each clip to its transcript text.
2. **Extract phonemes & BERT features** — Uses Chinese RoBERTa and HuBERT pretrained models for feature extraction.
3. **Train S2 (semantic) model** — Fine-tunes from `s2G2333k.pth` pretrained weights.
4. **Train S1 (acoustic) model** — Fine-tunes from `s1bert25hz-5kh-longer-epoch=12-step=369668.ckpt`.
5. **Export weights** — Final model weights are saved to `/opt/gpt-sovits/custom_weights/`.

The experiment name is `raphael_sage`, with logs under `train_sage/logs/raphael_sage/`.

### 5. Inspection Playbook (`inspect-tts-env.yml`)

A lightweight diagnostic playbook targeting `orin-nano`. It uses `ansible.builtin.fetch` to pull `curate_refs.py` and `filter_pure_sage.py` from `/opt/raphael-tts-dataset/` into `/tmp/orin-tts-inspect/` on the control node for offline review.

---

## Data Flow Summary

```
pi4-worker-01                          orin-nano
─────────────                          ─────────
sources.txt (URLs+timestamps)
    │
    ▼
harvest_dataset.py ──► wavs/ ──────────► raw/
(ffmpeg silence-slice)                     │
                                           ▼
                                    curate_refs.py
                                    (SNR score → MDX-Net → STT)
                                           │
                                           ▼
                                    isolated/ ──► filter_pure_sage.py
                                                       │
                                                       ▼
                                                 pure_sage/
                                                       │
                                                       ▼
                                              run_sage_finetune.py
                                              (GPT-SoVITS v2 training)
                                                       │
                                                       ▼
                                              custom_weights/
```

---

## Key Ports & Services

| Service | Host | Port | Role |
|---|---|---|---|
| STT (speech-to-text) | `orin-nano` | `8001` | Whisper-compatible transcription API |
| GPT-SoVITS training | `orin-nano` | — | GPU-accelerated model fine-tuning (CUDA device 0) |

---

## Deployment Mechanics

All playbooks are idempotent and use `become: true` where root access is needed. Scripts are deployed via `ansible.builtin.copy` with inline content or from `files/` directory sources. The pipeline is re-runnable at every stage — the harvester uses `.sliced_raw.log` for deduplication, and the curator re-scores from scratch on each invocation.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 19:17 UTC.*
