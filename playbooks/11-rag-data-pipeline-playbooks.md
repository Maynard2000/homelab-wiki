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

The playbook copies `curate_refs.py` from the local `files/` directory to `{{ dataset_root }}/curate_refs.py` (owned by `maynard`, mode `0755`), then executes it inside a dedicated virtualenv (`{{ curator_venv }}/bin/python3`). The script runs in three phases:

**Phase A — Pre-screening.** All `.wav` files in `/opt/raphael-tts-dataset/raw/` are analyzed for duration and signal-to-noise ratio (SNR). The SNR is computed by comparing the 85th-percentile frame RMS (speech level) against the 15th-percentile frame RMS (noise floor) across 50 ms windows. A duration penalty is applied: clips between 4.5–9.5 s are penalized linearly from the ideal 6.5 s target; clips outside that range receive a flat penalty of 15.0. The top 25 scoring clips are shortlisted.

**Phase B — Vocal stem isolation.** The shortlisted clips are fed through the `audio_separator` library using the `UVR-MDX-NET-Inst_HQ_3.onnx` model. This performs MDX-based vocal/instrument separation, outputting isolated vocal stems to `/opt/raphael-tts-dataset/isolated/`. Each output file is normalized to 32 kHz.

**Phase C — STT transcription.** Each isolated vocal clip is sent via multipart HTTP POST to a local Whisper-compatible speech-to-text service at `127.0.0.1:8001` (`/v1/audio/transcriptions`). The returned transcript text is used downstream for content filtering.

After execution, the playbook prints the top 5 curated reference clips via `ansible.builtin.debug`.

### 3. Great Sage Content Filtering (`filter_pure_sage.py`)

This script operates on the isolated clips in `/opt/raphael-tts-dataset/isolated/` and applies two regex filters:

- **`SAGE_START_RE`** — matches transcripts that begin with Great Sage's characteristic speech patterns: `"notice"`, `"answer"`, `"confirmed"`, `"understood"`, `"report"`, `"warning"`, `"affirmative"`, `"acquisition"`, `"analysis"`, `"unique skill"`, `"deletion of data"`, etc.
- **`RIMURU_NOISE_RE`** — rejects clips containing casual/human speech markers: `"gonna"`, `"wanna"`, `"dude"`, `"slime"`, `"heck"`, `"crap"`, `"awesome"`, etc.

Clips that pass both filters are moved to `/opt/raphael-tts-dataset/pure_sage/`. This ensures only clips where the Great Sage character is speaking (not Rimuru or other characters) proceed to training.

### 4. Model Fine-Tuning (`run_sage_finetune.py`)

**Target:** `orin-nano`, runs from `/opt/gpt-sovits/repo/` using the venv at `/opt/gpt-sovits/venv/bin/python3`.

This script fine-tunes **GPT-SoVITS v2** on a hand-curated set of 8 Great Sage clips (identified by clip IDs like `0008`, `0009`, `0021`, etc., with their exact expected transcripts hardcoded). The pipeline:

1. **Prepares training data** — copies each isolated vocal WAV from `/opt/raphael-tts-dataset/isolated/`, applies an 80 Hz highpass filter via ffmpeg, resamples to 32 kHz mono PCM s16le, and writes them to `/opt/raphael-tts-dataset/train_sage/wavs/`.
2. **Builds `train.list`** — a pipe-delimited manifest mapping each WAV to the experiment name `raphael_sage`, language `en`, and the expected transcript text.
3. **Runs GPT-SoVITS v2 training** in 5 steps using pretrained models:
   - **S2G** (`s2G2333k.pth`) and **S2D** (`s2D2333k.pth`) for the semantic-to-acoustic model
   - **S1 BERT** (`s1bert25hz-5kh-longer-epoch=12-step=369668.ckpt`) for text encoding
   - **Chinese RoBERTa** (`chinese-roberta-wwm-ext-large`) for BERT features
   - **Chinese HuBERT** (`chinese-hubert-base`) for phoneme extraction
4. **Outputs weights** to `/opt/gpt-sovits/custom_weights/`.

All GPU work runs on CUDA device 0 (`_CUDA_VISIBLE_DEVICES=0`).

---

## Inspection & Review (`inspect-tts-env.yml`)

A lightweight playbook targeting `orin-nano` that uses `ansible.builtin.fetch` to pull `curate_refs.py` and `filter_pure_sage.py` from `/opt/raphael-tts-dataset/` down to `/tmp/orin-tts-inspect/` on the control node. This enables offline code review without SSH-ing into the worker.

---

## Data Flow Summary

```
pi4-worker-01                          orin-nano
─────────────                          ─────────
sources.txt (YouTube URLs)
    │
    ▼
harvest_dataset.py ──► raw/*.wav ──────► /opt/raphael-tts-dataset/raw/
                                              │
                                              ▼
                                        curate_refs.py
                                          ├─ SNR scoring & shortlist
                                          ├─ MDX vocal isolation → isolated/
                                          └─ Whisper STT @ :8001
                                              │
                                              ▼
                                        filter_pure_sage.py
                                          ├─ SAGE regex match
                                          └─ RIMURU noise reject → pure_sage/
                                              │
                                              ▼
                                        run_sage_finetune.py
                                          ├─ ffmpeg prep (highpass, 32kHz)
                                          ├─ GPT-SoVITS v2 training
                                          └─ custom_weights/
```

The pipeline is fully idempotent at the harvester stage (incremental log) and manually gated at the curation and training stages, where clip selection and transcript verification require human review before proceeding.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 03:03 AM EST.*
