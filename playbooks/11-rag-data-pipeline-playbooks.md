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

The playbook copies `curate_refs.py` to `{{ dataset_root }}/curate_refs.py` (owned by `maynard`, mode `0755`), then executes it using a dedicated virtualenv at `{{ curator_venv }}/bin/python3`. The script performs three major operations:

**Pre-screening:** All `.wav` files in `/opt/raphael-tts-dataset/raw/` are analyzed for duration and signal-to-noise ratio (SNR). The SNR is computed by comparing the 85th-percentile frame RMS (speech level) against the 15th-percentile frame RMS (noise floor) over 50 ms frames. A duration penalty is applied — clips closest to 6.5 seconds score highest. Only the top 25 clips (duration 4.0–11.0 s) are shortlisted.

**Vocal stem isolation:** The shortlisted clips are passed through the `audio_separator` library using the `UVR-MDX-NET-Inst_HQ_3.onnx` model. This separates vocals from background music/effects, writing isolated vocal stems to `/opt/raphael-tts-dataset/isolated/`.

**Speech-to-text transcription:** Each isolated clip is sent via HTTP multipart POST to a local STT service at `127.0.0.1:8001` (`/v1/audio/transcriptions`). The resulting transcript text is used downstream for content filtering.

The playbook then prints the top 5 curated reference clips from the script's stdout for quick operator review.

### 3. Great Sage Filtering (`filter_pure_sage.py`)

This script reads from `/opt/raphael-tts-dataset/raw/` and `/opt/raphael-tts-dataset/isolated/`, then applies two regex filters to separate Great Sage dialogue from other character speech:

- **`SAGE_START_RE`** — matches canonical Great Sage phrases: *"notice"*, *"answer"*, *"confirmed"*, *"understood"*, *"report"*, *"warning"*, *"affirmative"*, *"unique skill"*, *"deletion of data"*, etc.
- **`RIMURU_NOISE_RE`** — rejects clips containing casual/human speech markers: *"gonna"*, *"wanna"*, *"dude"*, *"heck"*, *"slime"*, *"baldi"*, etc.

Clips that match the Sage pattern and contain no noise words are copied to `/opt/raphael-tts-dataset/pure_sage/`. The script also uses `wave` and `numpy` for audio-level validation.

### 4. Model Fine-Tuning (`run_sage_finetune.py`)

**Target:** `orin-nano`, runs from `/opt/gpt-sovits/repo/` using the venv at `/opt/gpt-sovits/venv/bin/python3`.

This script fine-tunes **GPT-SoVITS v2** on a curated set of 8 Great Sage clips (hardcoded by clip ID and expected transcript). The pipeline:

1. **Audio preparation** — Each isolated vocal stem is re-encoded via ffmpeg: highpass at 80 Hz, resampled to 32 kHz mono, PCM 16-bit. Files are written to `/opt/raphael-tts-dataset/train_sage/wavs/` as `sage_NNNN.wav`.
2. **Training list generation** — A `train.list` file maps each WAV to the experiment name `raphael_sage`, language `en`, and the expected transcript text.
3. **GPT-SoVITS training** — Uses pretrained models from `gsv-v2final-pretrained/` (S2G, S2D discriminators, S1 BERT checkpoint) along with `chinese-roberta-wwm-ext-large` for BERT features and `chinese-hubert-base` for HuBERT features. Training runs on CUDA device 0 in full precision (`is_half: False`).
4. **Output** — Trained weights land in `/opt/gpt-sovits/custom_weights/`.

---

## How It All Wires Together

```
pi4-worker-01                          orin-nano
┌─────────────────────┐               ┌──────────────────────────────────┐
│ harvest_dataset.py  │               │ curate_refs.py                   │
│  yt-dlp → ffmpeg    │─── wavs ───▶│  pre-screen → MDX isolate → STT  │
│  silence-slice      │   (rsync)    │         ↓                        │
│  /opt/raphael-tts/  │               │ filter_pure_sage.py             │
│  dataset/wavs/      │               │  regex filter → pure_sage/      │
└─────────────────────┘               │         ↓                        │
                                      │ run_sage_finetune.py            │
                                      │  ffmpeg prep → GPT-SoVITS v2    │
                                      │  /opt/gpt-sovits/custom_weights │
                                      └──────────────────────────────────┘
```

| Data Flow | Path | Format |
|---|---|---|
| Harvester output | `/opt/raphael-tts/dataset/wavs/raphael_NNNN.wav` | 16-bit PCM WAV |
| Curation input | `/opt/raphael-tts-dataset/raw/` | Copied WAVs |
| Isolated vocals | `/opt/raphael-tts-dataset/isolated/` | MDX-separated vocal stems |
| Pure Sage clips | `/opt/raphael-tts-dataset/pure_sage/` | Filtered by regex |
| Training audio | `/opt/raphael-tts-dataset/train_sage/wavs/` | 32 kHz mono, highpass 80 Hz |
| Trained model | `/opt/gpt-sovits/custom_weights/` | GPT-SoVITS v2 weights |

The `inspect-tts-env.yml` playbook provides a read-only inspection path — it fetches `curate_refs.py` and `filter_pure_sage.py` from `orin-nano` to `/tmp/orin-tts-inspect/` on the control node for code review without modifying the worker.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 21:13 UTC.*
