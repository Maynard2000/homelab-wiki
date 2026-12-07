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

The playbook copies `curate_refs.py` to `{{ dataset_root }}/curate_refs.py` (owned by `maynard`, mode `0755`), then executes it using a dedicated curator virtualenv (`{{ curator_venv }}/bin/python3`). The script runs with `become: false` — no root privileges needed.

**Pre-screening phase:** The script scans all `.wav` files in `/opt/raphael-tts-dataset/raw/` and computes per-clip metrics:

- **Duration** — clips shorter than 3.5 s are discarded outright; only clips between 4.0–11.0 s advance.
- **SNR (signal-to-noise ratio)** — calculated by comparing the 85th-percentile frame RMS (speech level) against the 15th-percentile frame RMS (noise floor) over 50 ms frames.
- **Duration penalty** — clips closest to 6.5 s score best; the penalty is `|duration − 6.5| × 1.2` for clips in the 4.5–9.5 s sweet spot, or a flat 15.0 penalty outside it.

The top 25 clips by composite score are shortlisted for the expensive GPU work.

**Vocal stem isolation:** Using the `audio_separator` library with the `UVR-MDX-NET-Inst_HQ_3.onnx` model, each shortlisted clip is run through MDX-Net vocal separation. Only the vocal stem (files matching `*Vocals*`) is kept; instrumental bleed is discarded. Output goes to `/opt/raphael-tts-dataset/isolated/`.

**STT transcription:** Each isolated clip is sent via multipart HTTP POST to a local speech-to-text service at `127.0.0.1:8001` (`/v1/audio/transcriptions`). The returned transcript text is used downstream for content filtering.

### 3. Content Filtering (`filter_pure_sage.py`)

**Target:** `orin-nano`, same `dataset_root`.

This script applies two regex filters to the transcribed text to separate Great Sage dialogue from Rimuru's casual speech:

- **`SAGE_START_RE`** — matches lines beginning with Great Sage's characteristic phrases: *"notice"*, *"answer"*, *"confirmed"*, *"understood"*, *"report"*, *"warning"*, *"affirmative"*, *"unique skill"*, *"analysis"*, etc.
- **`RIMURU_NOISE_RE`** — rejects clips containing casual/human speech markers: *"gonna"*, *"wanna"*, *"dude"*, *"slime"*, *"heck"*, *"crap"*, and similar colloquialisms.

Clips that pass both filters are moved to `/opt/raphael-tts-dataset/pure_sage/`. The script also reads from `/opt/raphael-tts-dataset/isolated/` and uses `wave` + `numpy` for any additional audio-level checks.

### 4. Model Fine-Tuning (`run_sage_finetune.py`)

**Target:** `orin-nano`, runs from `/opt/gpt-sovits/repo/` using the GPT-SoVITS v2 virtualenv at `/opt/gpt-sovits/venv/bin/python3`.

This script fine-tunes a GPT-SoVITS v2 model on a hand-curated set of 8 confirmed Great Sage clips (IDs `0008`, `0009`, `0021`, `0026`, `0038`, `0113`, `0134`, `0161`), each paired with its exact transcript text.

**Data preparation:** Each source clip from `/opt/raphael-tts-dataset/isolated/` is re-processed through ffmpeg with an 80 Hz highpass filter, resampled to 32 kHz mono PCM S16LE, and written to `/opt/raphael-tts-dataset/train_sage/wavs/` as `sage_NNNN.wav`. A `train.list` file is generated mapping each clip to its transcript.

**Training pipeline (5 steps):** The script orchestrates GPT-SoVITS v2 training using pretrained weights:

| Pretrained Model | Path |
|---|---|
| S2 Generator | `gsv-v2final-pretrained/s2G2333k.pth` |
| S2 Discriminator | `gsv-v2final-pretrained/s2D2333k.pth` |
| S1 BERT | `gsv-v2final-pretrained/s1bert25hz-5kh-longer-epoch=12-step=369668.ckpt` |
| BERT features | `chinese-roberta-wwm-ext-large` |
| HuBERT features | `chinese-hubert-base` |

Training runs on CUDA device 0 in full precision (`is_half: False`), version `v2`. Experiment logs land in `/opt/raphael-tts-dataset/train_sage/logs/raphael_sage/`. Final weights are copied to `/opt/gpt-sovits/custom_weights/`.

### 5. Inspection Playbook (`inspect-tts-env.yml`)

A lightweight read-only playbook targeting `orin-nano` that uses `ansible.builtin.fetch` to pull `curate_refs.py` and `filter_pure_sage.py` from `/opt/raphael-tts-dataset/` down to `/tmp/orin-tts-inspect/` on the control node. This enables code review without SSH-ing into the worker.

---

## Data Flow Summary

```
pi4-worker-01                          orin-nano
─────────────                          ─────────
sources.txt (YouTube URLs + timestamps)
        │
        ▼
harvest_dataset.py ──► wavs/raphael_NNNN.wav
        │
        ▼ (transfer to orin-nano)
        └────────────► /opt/raphael-tts-dataset/raw/
                              │
                              ▼
                        curate_refs.py
                        ├─ SNR pre-screen (top 25)
                        ├─ MDX-Net vocal isolation → isolated/
                        └─ STT @ 127.0.0.1:8001
                              │
                              ▼
                        filter_pure_sage.py
                        ├─ SAGE_START_RE match
                        └─ RIMURU_NOISE_RE reject → pure_sage/
                              │
                              ▼
                        run_sage_finetune.py
                        ├─ ffmpeg normalize → train_sage/wavs/
                        ├─ GPT-SoVITS v2 fine-tune (5 steps)
                        └─ custom_weights/raphael_sage
```

The pipeline is fully idempotent at the harvester stage (incremental log), and the curation stage is re-runnable since it re-scans all raw wavs on each invocation. The fine-tuning step uses a fixed clip list, making it deterministic.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 05:11 AM EST.*
