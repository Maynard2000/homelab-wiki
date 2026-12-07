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

The playbook copies `curate_refs.py` from `homelab-iac/files/` to `/opt/raphael-tts-dataset/curate_refs.py` (mode `0755`, owned by `maynard`), then executes it using a dedicated virtualenv at `{{ curator_venv }}/bin/python3`. The script runs in three phases:

**Phase A — Pre-screening.** All `.wav` files in `/opt/raphael-tts-dataset/raw/` are analyzed for duration and signal-to-noise ratio (SNR). The SNR is computed by comparing the 85th-percentile frame RMS (speech level) against the 15th-percentile frame RMS (noise floor) over 50 ms frames. A duration penalty is applied: clips between 4.5–9.5 s are penalized proportionally to their distance from 6.5 s; clips outside that range receive a flat penalty of 15.0. The top 25 clips by score are shortlisted.

**Phase B — Vocal stem isolation.** The shortlisted clips are passed through the `audio_separator` library using the `UVR-MDX-NET-Inst_HQ_3.onnx` model. This separates vocals from background music/effects, writing isolated vocal stems to `/opt/raphael-tts-dataset/isolated/`.

**Phase C — STT transcription.** Each isolated clip is sent via multipart HTTP POST to a local speech-to-text service at `127.0.0.1:8001` (`/v1/audio/transcriptions`). The returned transcript text is used downstream for content filtering. Final curated clips land in `/opt/raphael-tts-dataset/curated/`.

After execution, the playbook prints the top 5 curated reference clips via `ansible.builtin.debug`.

### 3. Great Sage Filtering (`filter_pure_sage.py`)

**Location:** `/opt/raphael-tts-dataset/filter_pure_sage.py` on `orin-nano`.

This script applies two regex filters to the transcribed clips:

- **`SAGE_START_RE`** — matches transcripts that begin with Great Sage–specific phrases: *"notice"*, *"answer"*, *"confirmed"*, *"understood"*, *"report"*, *"warning"*, *"affirmative"*, *"unique skill"*, *"deletion of data"*, *"receiving thought"*, etc.
- **`RIMURU_NOISE_RE`** — rejects clips containing casual/human speech markers: *"gonna"*, *"wanna"*, *"dude"*, *"slime"*, *"heck"*, *"crap"*, *"awesome"*, *"freaking"*, etc.

Clips that pass both filters are moved to `/opt/raphael-tts-dataset/pure_sage/`. This ensures only in-character Great Sage dialogue survives for training.

### 4. Model Fine-Tuning (`run_sage_finetune.py`)

**Target:** `orin-nano`, runs from `/opt/gpt-sovits/repo/` using the venv at `/opt/gpt-sovits/venv/bin/python3`.

This script fine-tunes **GPT-SoVITS v2** on a hand-picked set of 8 Great Sage clips (IDs `0008`, `0009`, `0021`, `0026`, `0038`, `0113`, `0134`, `0161`). Each clip's isolated vocal stem is:

1. High-passed at 80 Hz, resampled to 32 kHz mono PCM S16LE via ffmpeg
2. Copied to `/opt/raphael-tts-dataset/train_sage/wavs/` as `sage_NNNN.wav`
3. Registered in a `train.list` file with the format `path|experiment_name|language|transcript_text`

The training pipeline runs five steps using GPT-SoVITS pretrained models:

| Step | Purpose | Key Pretrained Model |
|---|---|---|
| 1 | Extract phonemes & BERT features | `chinese-roberta-wwm-ext-large` |
| 2 | Extract HuBERT features | `chinese-hubert-base` |
| 3 | Fine-tune S2 (semantic) model | `s2G2333k.pth` |
| 4 | Fine-tune S2D (discriminator) | `s2D2333k.pth` |
| 5 | Fine-tune S1 (BERT) model | `s1bert25hz-5kh-longer-epoch=12-step=369668.ckpt` |

All training runs on CUDA device 0, with experiment logs written to `/opt/raphael-tts-dataset/train_sage/logs/raphael_sage/`. Final weights are saved to `/opt/gpt-sovits/custom_weights/`.

---

## Inspection & Review (`inspect-tts-env.yml`)

This lightweight playbook targets `orin-nano` and uses `ansible.builtin.fetch` to pull `curate_refs.py` and `filter_pure_sage.py` from `/opt/raphael-tts-dataset/` into `/tmp/orin-tts-inspect/` on the control node. This enables offline review of the curation logic without SSH-ing into the worker.

---

## Data Flow Summary

```
pi4-worker-01                          orin-nano
─────────────                          ─────────
sources.txt (YouTube URLs + timestamps)
        │
        ▼
harvest_dataset.py ──► wavs/ (raw clips)
        │
        │  [transfer to orin-nano]
        ▼
curate_refs.py ──► isolated/ (vocal stems)
        │              │
        │         STT @ 127.0.0.1:8001
        ▼              ▼
filter_pure_sage.py ──► pure_sage/ (Great Sage only)
        │
        ▼
run_sage_finetune.py ──► train_sage/wavs/ + train.list
        │
        ▼
GPT-SoVITS v2 fine-tune ──► custom_weights/
```

The pipeline is fully idempotent at the harvester stage (incremental log) and uses Ansible's `fetch` module for audit-friendly script inspection. All GPU work is isolated to `orin-nano`; the Pi 4 handles only lightweight audio downloading and slicing.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 10:34 PM EST.*
