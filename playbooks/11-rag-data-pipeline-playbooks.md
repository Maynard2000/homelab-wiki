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

The playbook copies `curate_refs.py` to `{{ dataset_root }}/curate_refs.py` (owned by `maynard`, mode `0755`), then executes it using a dedicated virtualenv at `{{ curator_venv }}/bin/python3`. The script runs with `become: false` (unprivileged).

**How `curate_refs.py` works internally:**

1. **Pre-screening:** Scans all `.wav` files in `/opt/raphael-tts-dataset/raw/`. Each clip is analyzed for duration, RMS energy, and SNR (signal-to-noise ratio computed from 50ms frame RMS percentiles at the 15th and 85th). Clips must be 4.0–11.0 seconds. A scoring formula penalizes deviation from an ideal 6.5-second duration. The top 25 clips by score are shortlisted.

2. **Vocal stem isolation:** Uses the `audio_separator` library with the `UVR-MDX-NET-Inst_HQ_3.onnx` model to separate vocals from background music/noise. Output goes to `/opt/raphael-tts-dataset/isolated/`.

3. **STT transcription:** Each isolated vocal clip is sent via multipart HTTP POST to a local Whisper-compatible STT service at `127.0.0.1:8001/v1/audio/transcriptions`. The returned text is used for downstream filtering.

After execution, the playbook prints the top 5 curated reference clips via `ansible.builtin.debug`.

### 3. Sage Speech Filtering (`filter_pure_sage.py`)

**Location:** `/opt/raphael-tts-dataset/filter_pure_sage.py`

This script applies two regex filters to transcribed clips:

- **`SAGE_START_RE`** — a positive whitelist matching Great Sage's characteristic speech patterns: `"notice"`, `"answer"`, `"confirmed"`, `"understood"`, `"report"`, `"warning"`, `"affirmative"`, `"acquisition"`, `"analysis"`, `"unique skill"`, `"deletion of data"`, etc.
- **`RIMURU_NOISE_RE`** — a negative blacklist catching casual/human speech: `"gonna"`, `"wanna"`, `"dude"`, `"heck"`, `"slime"`, `"baldi"`, `"shabam"`, etc.

Clips that match the Sage pattern AND do not match the noise pattern are moved to `/opt/raphael-tts-dataset/pure_sage/`. This ensures only in-character dialogue survives for training.

### 4. Model Fine-Tuning (`run_sage_finetune.py`)

**Target:** `orin-nano`, runs from `/opt/gpt-sovits/repo/` using the venv at `/opt/gpt-sovits/venv/bin/python3`.

This script fine-tunes **GPT-SoVITS v2** on the curated Great Sage clips. It operates in five stages:

| Step | Action |
|---|---|
| 1 | Extract phonemes & BERT features (using `chinese-roberta-wwm-ext-large` and `chinese-hubert-base`) |
| 2 | Train S2 (semantic token) model |
| 3 | Train S2D (duration predictor) |
| 4 | Train S1 (BERT-based) model |
| 5 | Export final weights to `/opt/gpt-sovits/custom_weights/` |

**Data preparation:** The script hardcodes 8 specific clip IDs (e.g., `0008`, `0009`, `0021`) with their exact transcribed text. Each source file from `isolated/` is re-processed through ffmpeg with an 80Hz highpass filter, resampled to 32kHz mono PCM, and written to `train_sage/wavs/`. A `train.list` file maps each WAV to the experiment name `raphael_sage`.

**Pretrained model paths:**

- S2G: `gsv-v2final-pretrained/s2G2333k.pth`
- S2D: `gsv-v2final-pretrained/s2D2333k.pth`
- S1: `gsv-v2final-pretrained/s1bert25hz-5kh-longer-epoch=12-step=369668.ckpt`
- BERT: `chinese-roberta-wwm-ext-large`
- HuBERT: `chinese-hubert-base`

All training runs on CUDA device 0 (`_CUDA_VISIBLE_DEVICES=0`), half-precision disabled (`is_half: False`).

---

## How It All Wires Together

```
pi4-worker-01                          orin-nano
─────────────                          ─────────
deploy_raphael_harvester.yml           curate-raphael-refs.yml
  │                                      │
  ├─ Creates /opt/raphael-tts/dataset/  ├─ Copies curate_refs.py
  ├─ Writes sources.txt                 ├─ Runs curate_refs.py
  └─ Runs harvest_dataset.py            │    ├─ Pre-scores raw wavs
       │                                │    ├─ MDX vocal isolation
       └─ Output: wavs/raphael_NNNN.wav│    └─ STT @ 127.0.0.1:8001
              │                         │
              ▼                         ├─ filter_pure_sage.py
       [audio transferred              │    └─ Regex → pure_sage/
        to orin-nano]                  │
                                       └─ run_sage_finetune.py
                                            ├─ ffmpeg prep (32kHz mono)
                                            ├─ GPT-SoVITS v2 training
                                            └─ custom_weights/raphael_sage
```

**Key ports & services:**

| Service | Host | Port | Role |
|---|---|---|---|
| Whisper STT API | `orin-nano` | `8001` | Transcription of isolated vocals |
| CUDA training | `orin-nano` | GPU 0 | GPT-SoVITS v2 fine-tuning |

**Inspection playbook** (`inspect-tts-env.yml`) targets `orin-nano` and uses `ansible.builtin.fetch` to pull `curate_refs.py` and `filter_pure_sage.py` from `/opt/raphael-tts-dataset/` into `/tmp/orin-tts-inspect/` on the control node — useful for code review without SSH-ing into the worker.

---

## Summary

The pipeline is a four-stage assembly line: **harvest → isolate → filter → train**. Ansible handles deployment and orchestration; Python scripts handle the heavy lifting at each stage. The design is idempotent (incremental logs, shortlisting), GPU-aware (CUDA on `orin-nano`), and tightly scoped to produce only Great Sage–character speech for the final TTS model.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 15:12 UTC.*
