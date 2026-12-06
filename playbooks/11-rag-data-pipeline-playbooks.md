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

The playbook copies `curate_refs.py` from `homelab-iac/files/` to `/opt/raphael-tts-dataset/curate_refs.py` (owned by `maynard`, mode `0755`), then executes it inside a dedicated virtualenv (`{{ curator_venv }}/bin/python3`). The script runs in three phases:

**Phase A — Pre-screening:** All `*.wav` files in `/opt/raphael-tts-dataset/raw/` are analyzed. Each clip is scored on SNR (signal-to-noise ratio in dB) and duration penalty (ideal range 4.5–9.5 s, peaking at 6.5 s). Only clips scoring between 4.0 and 11.0 seconds in duration pass. The top 25 are shortlisted.

**Phase B — Vocal stem isolation:** The shortlisted clips are fed through the `audio_separator` library using the `UVR-MDX-NET-Inst_HQ_3.onnx` model. This separates vocals from background music/SFX, writing isolated vocal stems to `/opt/raphael-tts-dataset/isolated/`.

**Phase C — STT transcription:** Each isolated clip is sent to a local speech-to-text service at `127.0.0.1:8001` via a multipart HTTP POST to `/v1/audio/transcriptions` (OpenAI-compatible Whisper API). The transcribed text is used downstream for content filtering.

After execution, the playbook prints the top 5 curated reference clips via `ansible.builtin.debug`.

### 3. Content Filtering (`filter_pure_sage.py`)

**Target:** `orin-nano`, lives at `/opt/raphael-tts-dataset/filter_pure_sage.py`.

This script applies two regex filters to the transcribed text:

- **`SAGE_START_RE`** — matches clips that *begin* with Great Sage's characteristic speech patterns: `"notice"`, `"answer"`, `"confirmed"`, `"understood"`, `"report"`, `"warning"`, `"affirmative"`, `"acquisition"`, `"analysis"`, `"unique skill"`, etc.
- **`RIMURU_NOISE_RE`** — rejects clips containing casual/human speech markers: `"gonna"`, `"wanna"`, `"dude"`, `"slime"`, `"heck"`, `"crap"`, `"awesome"`, etc.

Clips that pass both filters are moved from `/opt/raphael-tts-dataset/isolated/` to `/opt/raphael-tts-dataset/pure_sage/`. This ensures only in-character Great Sage dialogue reaches training.

### 4. Model Fine-Tuning (`run_sage_finetune.py`)

**Target:** `orin-nano`, runs from `/opt/gpt-sovits/repo/` using the GPT-SoVITS v2 framework.

The script operates on a hardcoded list of 8 curated clip IDs with their verified transcriptions. For each clip it:

1. Locates the isolated vocal WAV in `/opt/raphael-tts-dataset/isolated/` (named `raphael_NNNN_(Vocals)_UVR-MDX-NET-Inst_HQ_3.wav`)
2. Re-encodes via ffmpeg: highpass at 80 Hz, resample to 32 kHz mono, PCM s16le → `/opt/raphael-tts-dataset/train_sage/wavs/sage_NNNN.wav`
3. Builds a `train.list` file in GPT-SoVITS format: `path|experiment_name|language|transcript`

Training proceeds in 5 steps using pretrained GPT-SoVITS v2 weights (`s2G2333k.pth`, `s2D2333k.pth`, `s1bert25hz` checkpoint), Chinese RoBERTa for BERT features, and Chinese HuBERT for phoneme extraction. All runs use CUDA device 0, full precision (`is_half: False`), experiment name `raphael_sage`. Final weights are saved to `/opt/gpt-sovits/custom_weights/`.

---

## How It All Wires Together

```
pi4-worker-01                          orin-nano
┌─────────────────────┐               ┌──────────────────────────────────┐
│ harvest_dataset.py  │               │ curate_refs.py                   │
│  yt-dlp download    │──raw wavs──▶│  pre-screen (SNR + duration)     │
│  ffmpeg silence-slice│              │  MDX-NET vocal isolation         │
│  → /opt/raphael-tts/│               │  → /opt/raphael-tts-dataset/     │
│    dataset/wavs/    │               │    isolated/                     │
└─────────────────────┘               │                                  │
                                      │ filter_pure_sage.py              │
                                      │  regex content filter            │
                                      │  → /opt/raphael-tts-dataset/     │
                                      │    pure_sage/                    │
                                      │                                  │
                                      │ run_sage_finetune.py             │
                                      │  GPT-SoVITS v2 fine-tune         │
                                      │  → /opt/gpt-sovits/              │
                                      │    custom_weights/               │
                                      └──────────────────────────────────┘
```

**Key ports & services:**

| Service | Host | Port | Role |
|---|---|---|---|
| Whisper STT API | `orin-nano` | `8001` | Transcribes isolated vocal clips |
| GPT-SoVITS training | `orin-nano` | GPU 0 | Fine-tunes TTS model |

**Ansible orchestration flow:**

1. `deploy_raphael_harvester.yml` → provisions `pi4-worker-01`, deploys harvester, runs it
2. `curate-raphael-refs.yml` → copies `curate_refs.py` to `orin-nano`, executes in curator venv
3. `inspect-tts-env.yml` → fetches `curate_refs.py` and `filter_pure_sage.py` from `orin-nano` to `/tmp/orin-tts-inspect/` for local review

The pipeline is fully idempotent at the harvester stage (incremental log) and manually gated at curation/training stages (operator reviews top clips before proceeding).

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 23:10 UTC.*
