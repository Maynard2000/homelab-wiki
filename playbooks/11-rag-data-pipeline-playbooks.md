# RAG Data Pipeline Playbooks

## Overview

The RAG Data Pipeline is a multi-stage, Ansible-orchestrated system for harvesting, curating, and fine-tuning voice data to produce a custom TTS model of the Great Sage / Raphael character. It spans two worker nodes — an Alpine-based `pi4-worker-01` for raw audio harvesting and an `orin-nano` for GPU-accelerated vocal isolation, scoring, and model training. The entire pipeline is driven by Ansible playbooks stored in `homelab-iac/playbooks/` and supporting Python scripts in `homelab-iac/files/`.

---

## What Is Installed & Configured

| Component | Node | Purpose |
|---|---|---|
| `deploy_raphael_harvester.yml` | `pi4-worker-01` | Deploys harvester scripts |
| `harvest_dataset.py` | `pi4-worker-01` | Downloads & silence-slices audio |
| `curate_refs.py` | `orin-nano` | Scores, isolates, transcribes clips |
| `run_sage_finetune.py` | `orin-nano` | Fine-tunes GPT-SoVITS v2 |

---

## Stage-by-Stage Breakdown

### 1. Harvester Deployment (`deploy_raphael_harvester.yml`)

**Target:** `pi4-worker-01` (Alpine Linux), runs as `maynard` with `become: true`.

This playbook creates the directory tree under `/opt/raphael-tts/dataset/` with subdirectories `raw/` and `wavs/`. It then populates a `sources.txt` file containing base64-encoded YouTube URLs paired with comma-separated timestamp ranges (e.g., `00:03:25-00:04:45`). These ranges pinpoint Great Sage dialogue segments across multiple episodes.

The inline `harvest_dataset.py` script parses `sources.txt`, downloads each source via `yt-dlp`, and uses `ffmpeg` to silence-slice the audio into individual clips. It maintains an incremental `.sliced_raw.log` to avoid re-processing already-harvested segments. Clips are numbered sequentially (`raphael_0001.wav`, `raphael_0002.wav`, …) by scanning existing filenames and picking the next index.

**Key paths on `pi4-worker-01`:**

- `/opt/raphael-tts/dataset/` — root dataset directory
- `/opt/raphael-tts/dataset/raw/` — raw sliced clips
- `/opt/raphael-tts/dataset/wavs/` — final numbered WAVs
- `/opt/raphael-tts/dataset/sources.txt` — URL + timestamp manifest
- `/opt/raphael-tts/dataset/.sliced_raw.log` — incremental progress log
- `/opt/raphael-tts/scripts/harvest_dataset.py` — harvester script

---

### 2. Curation & Scoring (`curate_refs.py`)

**Target:** `orin-nano` (GPU node)

This script processes raw WAV clips through a multi-stage quality funnel:

1. **Pre-screening** — Each WAV in `/opt/raphael-tts-dataset/raw/` is analyzed for duration (must be 4–11 s) and SNR. A composite score (`snr_db − duration_penalty`) ranks clips; the top 25 are shortlisted.
2. **Vocal stem isolation** — The shortlisted clips are passed through `audio_separator` using the `UVR-MDX-NET-Inst_HQ_3.onnx` model to extract clean vocal stems. Output lands in `/opt/raphael-tts-dataset/isolated/`.
3. **Transcription** — Isolated vocals are sent to a local STT service at `127.0.0.1:8001` via the `/v1/audio/transcriptions` endpoint (multipart form-data POST). Transcribed text is stored alongside the clip in `/opt/raphael-tts-dataset/curated/`.

**Key paths on `orin-nano`:**

- `/opt/raphael-tts-dataset/raw/` — input raw clips
- `/opt/raphael-tts-dataset/isolated/` — vocal-isolated stems
- `/opt/raphael-tts-dataset/curated/` — final scored + transcribed clips

---

### 3. Fine-Tuning (`run_sage_finetune.py`)

**Target:** `orin-nano` (GPU node)

This script drives a full GPT-SoVITS v2 fine-tuning run for the `raphael_sage` experiment. It operates in five sequential steps:

1. **Audio preparation** — Selected isolated clips are re-encoded via `ffmpeg` (highpass 80 Hz, 32 kHz mono PCM) into `/opt/raphael-tts-dataset/train_sage/wavs/`.
2. **Feature extraction** — Phonemes and BERT features are extracted using the GPT-SoVITS pipeline with `chinese-roberta-wwm-ext-large` and `chinese-hubert-base` pretrained models.
3. **S2 training** — The semantic-to-mel decoder is fine-tuned from pretrained weights (`s2G2333k.pth`, `s2D2333k.pth`).
4. **S1 training** — The BERT-to-semantic model is fine-tuned from `s1bert25hz-5kh-longer-epoch=12-step=369668.ckpt`.
5. **Weight export** — Final weights are saved to `/opt/gpt-sovits/custom_weights/`.

**Key paths on `orin-nano`:**

- `/opt/gpt-sovits/repo/` — GPT-SoVITS source tree
- `/opt/gpt-sovits/venv/bin/python3` — dedicated Python venv
- `/opt/gpt-sovits/custom_weights/` — exported model weights
- `/opt/raphael-tts-dataset/train_sage/` — training data + logs

---

## Data Flow Summary

```
pi4-worker-01                          orin-nano
─────────────                          ─────────
sources.txt → yt-dlp → ffmpeg          raw/ → curate_refs.py
  → raw/ (sliced clips)                  → isolated/ → curated/
       │                                      │
       └──── rsync/copy ─────────────────────┘
                                               │
                                        run_sage_finetune.py
                                               │
                                        custom_weights/ (TTS model)
```

The pipeline is entirely Ansible-driven: `deploy_raphael_harvester.yml` bootstraps the harvester on `pi4-worker-01`, while `curate_refs.py` and `run_sage_finetune.py` execute on `orin-nano` once raw clips are available. All scripts are idempotent and use incremental logging to support re-runs without duplication.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 11:37 AM EST.*
