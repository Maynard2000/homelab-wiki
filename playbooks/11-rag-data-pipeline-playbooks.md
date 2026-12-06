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

The playbook copies `curate_refs.py` from `homelab-iac/files/` to `/opt/raphael-tts-dataset/curate_refs.py` (owned by `maynard`, mode `0755`), then executes it inside a dedicated virtualenv (`{{ curator_venv }}/bin/python3`). The script runs with `become: false` — no root privileges needed.

**How it works internally:**

1. **Pre-screening:** Scans all `.wav` files in `/opt/raphael-tts-dataset/raw/`. Each clip is analyzed for duration and SNR (signal-to-noise ratio). Clips must be 4.0–11.0 seconds long. A scoring formula combines SNR with a duration penalty (optimal around 6.5 seconds). The top 25 clips are shortlisted.

2. **Vocal stem isolation:** Uses the `audio_separator` library with the `UVR-MDX-NET-Inst_HQ_3.onnx` model to strip instrumental/background audio, leaving only the vocal track. Output goes to `/opt/raphael-tts-dataset/isolated/`.

3. **STT transcription:** Each isolated clip is sent via HTTP multipart POST to a local speech-to-text service at `127.0.0.1:8001` (`/v1/audio/transcriptions` endpoint, Whisper-compatible API). The returned text is used for downstream filtering.

4. **Output:** Final candidates land in `/opt/raphael-tts-dataset/curated/` with associated metadata.

The playbook then displays the top 5 curated clips via `ansible.builtin.debug`.

### 3. Great Sage Filtering (`filter_pure_sage.py`)

**Location:** `/opt/raphael-tts-dataset/filter_pure_sage.py` on `orin-nano`.

This script applies two regex filters to transcribed text:

- **`SAGE_START_RE`** — matches clips that *begin* with Great Sage–style speech patterns: `"notice"`, `"answer"`, `"confirmed"`, `"understood"`, `"report"`, `"warning"`, `"affirmative"`, `"acquisition"`, `"analysis"`, `"unique skill"`, `"deletion of data"`, etc.
- **`RIMURU_NOISE_RE`** — rejects clips containing casual human speech markers: `"gonna"`, `"wanna"`, `"dude"`, `"heck"`, `"slime"`, `"baldi"`, `"shabam"`, etc.

Clips that pass both filters are moved from `raw/` or `isolated/` into `/opt/raphael-tts-dataset/pure_sage/`. This ensures only authentic Great Sage dialogue — never Rimuru's casual narration — enters the training set.

### 4. Model Fine-Tuning (`run_sage_finetune.py`)

**Target:** `orin-nano`, runs from `/opt/gpt-sovits/repo/` using the GPT-SoVITS v2 framework.

This script orchestrates a 5-step fine-tuning process:

| Step | Action |
|---|---|
| 1 | Extract phonemes & BERT features (Chinese-RoBERTa-wwm-ext-large) |
| 2 | Train S2G (semantic-to-phoneme) model |
| 3 | Train S2D (duration predictor) |
| 4 | Train S1 BERT model |
| 5 | Export final weights to `/opt/gpt-sovits/custom_weights/` |

It uses a hardcoded `CLIPS` list of 8 curated clips with their exact transcribed text (e.g., `"0008"` → *"Attainment of both heat resistance and cold resistance has resulted in a new skill, thermal fluctuation resistance."*). Each clip is preprocessed with ffmpeg: highpass at 80 Hz, resampled to 32 kHz mono, PCM 16-bit.

Pretrained model weights are sourced from `GPT_SoVITS/pretrained_models/gsv-v2final-pretrained/` (S2G, S2D, S1 BERT checkpoints). Training runs on CUDA device 0, full precision (`is_half: False`), version `v2`.

### 5. Inspection Playbook (`inspect-tts-env.yml`)

A lightweight read-only playbook targeting `orin-nano` that uses `ansible.builtin.fetch` to pull `curate_refs.py` and `filter_pure_sage.py` from `/opt/raphael-tts-dataset/` into `/tmp/orin-tts-inspect/` on the control node. This enables periodic review of the curation logic without SSH-ing into the worker.

---

## Data Flow Summary

```
pi4-worker-01                          orin-nano
─────────────                          ─────────
sources.txt (YouTube URLs)
    │
    ▼
harvest_dataset.py ──► wavs/ ──────► /opt/raphael-tts-dataset/raw/
(ffmpeg silence-slice)                    │
                                          ▼
                                    curate_refs.py
                                    (SNR scoring → MDX isolation → STT)
                                          │
                                          ▼
                                    filter_pure_sage.py
                                    (regex: Sage speech only)
                                          │
                                          ▼
                                    pure_sage/ → train_sage/wavs/
                                          │
                                          ▼
                                    run_sage_finetune.py
                                    (GPT-SoVITS v2, 5-stage training)
                                          │
                                          ▼
                                    /opt/gpt-sovits/custom_weights/
```

---

## Key Ports & Services

| Service | Host | Port | Role |
|---|---|---|---|
| STT (Whisper-compatible) | `orin-nano` | `8001` | Transcribes isolated vocal clips |
| GPT-SoVITS training | `orin-nano` | — (offline) | Fine-tunes TTS model on GPU |

---

## Deployment Mechanics

- **All playbooks** live in `homelab-iac/playbooks/` and are invoked via `ansible-playbook`.
- **Python scripts** are either copied inline (harvester) or sourced from `homelab-iac/files/` (curation scripts).
- **Idempotency** is maintained via the `.sliced_raw.log` file on the harvester and the pre-screening logic in `curate_refs.py`.
- **User context:** Everything runs as `maynard`; only the harvester playbook uses `become: true` for directory creation under `/opt/`.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 11:25 UTC.*
