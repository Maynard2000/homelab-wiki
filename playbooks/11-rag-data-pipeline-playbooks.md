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

**Phase A — Pre-screening.** All `*.wav` files in `/opt/raphael-tts-dataset/raw/` are analyzed for duration and signal-to-noise ratio (SNR). The SNR is computed by comparing the 85th-percentile frame RMS (speech level) against the 15th-percentile frame RMS (noise floor) over 50 ms windows. A duration penalty is applied: clips between 4.5–9.5 s are penalized linearly from the ideal 6.5 s target; clips outside that range receive a flat penalty of 15.0. The top 25 scoring clips are shortlisted.

**Phase B — Vocal stem isolation.** The shortlisted clips are passed through the `audio_separator` library using the `UVR-MDX-NET-Inst_HQ_3.onnx` model. This produces instrument/accompaniment stems and a vocal-only stem. The vocal stem is written to `/opt/raphael-tts-dataset/isolated/` with a filename pattern like `raphael_NNNN_(Vocals)_UVR-MDX-NET-Inst_HQ_3.wav`.

**Phase C — STT transcription.** Each isolated vocal clip is sent via multipart HTTP POST to a local speech-to-text service at `127.0.0.1:8001` (`/v1/audio/transcriptions`). The returned transcript text is used downstream for content filtering.

After execution, the playbook prints the top 5 curated reference clips via `ansible.builtin.debug`.

### 3. Great Sage Filtering (`filter_pure_sage.py`)

**Target:** `orin-nano`, lives at `/opt/raphael-tts-dataset/filter_pure_sage.py`.

This script applies two regex filters to the transcribed text of each isolated clip:

- **`SAGE_START_RE`** — matches clips that *begin* with Great Sage–specific phrases: `"notice"`, `"answer"`, `"confirmed"`, `"understood"`, `"report"`, `"warning"`, `"affirmative"`, `"unique skill"`, `"deletion of data"`, `"receiving thought"`, etc.
- **`RIMURU_NOISE_RE`** — rejects clips containing casual/human speech markers: `"gonna"`, `"wanna"`, `"dude"`, `"slime"`, `"heck"`, `"awesome"`, `"freaking"`, etc.

Clips that pass both filters are copied to `/opt/raphael-tts-dataset/pure_sage/`. This ensures only clips with authentic Great Sage dialogue — not Rimuru's casual narration — feed into training.

### 4. Model Fine-Tuning (`run_sage_finetune.py`)

**Target:** `orin-nano`, runs from `/opt/gpt-sovits/repo/` using the venv at `/opt/gpt-sovits/venv/bin/python3`.

This script drives a five-step GPT-SoVITS v2 fine-tuning pipeline on a hardcoded set of eight curated clips (IDs `0008`, `0009`, `0021`, `0026`, `0038`, `0113`, `0134`, `0161`), each paired with its known Great Sage transcript.

**Step 1 — Audio preparation.** Each source clip from `/opt/raphael-tts-dataset/isolated/` is re-encoded via ffmpeg: highpass at 80 Hz, resampled to 32 kHz mono, PCM 16-bit LE. Output goes to `/opt/raphael-tts-dataset/train_sage/wavs/sage_NNNN.wav`. A `train.list` file is written mapping each WAV to the experiment name `raphael_sage`, language `en`, and the reference transcript.

**Step 2 — Feature extraction.** Phonemes and BERT features are extracted using pretrained models: `chinese-roberta-wwm-ext-large` (BERT) and `chinese-hubert-base` (HuBERT). The S2G and S2D pretrained weights (`s2G2333k.pth`, `s2D2333k.pth`) and the S1 BERT checkpoint are loaded from `pretrained_models/gsv-v2final-pretrained/`.

**Steps 3–5** continue through the GPT-SoVITS v2 training stages (S1 training, S2 training, inference setup). Final weights are deposited to `/opt/gpt-sovits/custom_weights/`.

---

## Inspection & Review (`inspect-tts-env.yml`)

A lightweight playbook targeting `orin-nano` that uses `ansible.builtin.fetch` to pull `curate_refs.py` and `filter_pure_sage.py` from `/opt/raphael-tts-dataset/` into `/tmp/orin-tts-inspect/` on the control node. This enables code review without SSH-ing into the worker.

---

## Data Flow Summary

```
pi4-worker-01                          orin-nano
─────────────                          ─────────
sources.txt (URLs+timestamps)
    │
    ▼
harvest_dataset.py ──► wavs/ ──► raw/ ──► curate_refs.py
    (yt-dlp + ffmpeg)              │         (SNR screen → MDX isolate → STT)
                                   │              │
                                   ▼              ▼
                               isolated/     transcripts
                                   │              │
                                   ▼              ▼
                            filter_pure_sage.py
                                   │
                                   ▼
                              pure_sage/
                                   │
                                   ▼
                           run_sage_finetune.py
                          (GPT-SoVITS v2, 5-step)
                                   │
                                   ▼
                          custom_weights/
```

The pipeline is fully idempotent at the harvester stage (incremental log) and deterministic at the fine-tuning stage (hardcoded clip list). All orchestration is declarative via Ansible; no cron jobs or daemons are involved.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 11:44 AM EST.*
