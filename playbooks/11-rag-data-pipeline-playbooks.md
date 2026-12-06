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

**Target:** `orin-nano`, deployed via the `curate-raphael-refs.yml` playbook into `/opt/raphael-tts-dataset/`.

This script operates on raw WAVs in `/opt/raphael-tts-dataset/raw/` and performs three passes:

1. **Pre-screening** — Each WAV is analyzed for duration (must be 4.0–11.0s) and signal-to-noise ratio. SNR is computed by comparing the 85th-percentile frame RMS against the 15th-percentile noise floor. A duration penalty penalizes clips far from the ideal 6.5s target. The top 25 scoring clips are shortlisted.

2. **Vocal stem isolation** — Using the `audio_separator` library with the `UVR-MDX-NET-Inst_HQ_3.onnx` model, each shortlisted clip is split into vocal and instrumental stems. Only the vocal stem is retained, output to `/opt/raphael-tts-dataset/isolated/`.

3. **STT transcription** — Isolated vocals are sent to a local speech-to-text service at `127.0.0.1:8001` via a multipart POST to `/v1/audio/transcriptions`. The returned text is used for quality validation and metadata.

Final curated clips land in `/opt/raphael-tts-dataset/curated/`.

### 3. Content Filtering (`filter_pure_sage.py`)

This script applies regex-based content filtering to separate Great Sage speech from Rimuru (the protagonist) dialogue:

- **`SAGE_START_RE`** — Matches Great Sage characteristic phrases: "notice", "answer", "confirmed", "understood", "analysis", "unique skill", etc.
- **`RIMURU_NOISE_RE`** — Rejects clips containing Rimuru's casual speech patterns: "gonna", "wanna", "dude", "slime", "heck", etc.

Clips that match Sage patterns without Rimuru noise are moved to `/opt/raphael-tts-dataset/pure_sage/`.

### 4. Fine-Tuning (`run_sage_finetune.py`)

**Target:** `orin-nano` GPU, using `/opt/gpt-sovits/venv/bin/python3`.

This script orchestrates a 5-step GPT-SoVITS v2 fine-tune on 8 hand-picked Great Sage clips (IDs 0008, 0009, 0021, 0026, 0038, 0113, 0134, 0161). For each clip:

- The isolated vocal WAV is processed through ffmpeg: highpass at 80 Hz, resampled to 32 kHz mono, PCM 16-bit.
- A `train.list` file is generated mapping each WAV to its transcript text.

The fine-tune pipeline uses pretrained models from `gsv-v2final-pretrained/` (s2G, s2D, s1bert checkpoints) along with Chinese-RoBERTa and Chinese-HuBERT feature extractors. Training runs on CUDA device 0 in half-precision-disabled mode (`is_half: False`). Output weights are saved to `/opt/gpt-sovits/custom_weights/`.

---

## Data Flow Summary

```
YouTube Sources
    │
    ▼ [harvest_dataset.py on pi4-worker-01]
/opt/raphael-tts/dataset/wavs/raphael_NNNN.wav
    │
    ▼ [copy to orin-nano]
/opt/raphael-tts-dataset/raw/
    │
    ▼ [curate_refs.py: pre-screen → MDX isolate → STT]
/opt/raphael-tts-dataset/isolated/  +  curated/
    │
    ▼ [filter_pure_sage.py: regex content filter]
/opt/raphael-tts-dataset/pure_sage/
    │
    ▼ [run_sage_finetune.py: ffmpeg prep → GPT-SoVITS v2 train]
/opt/gpt-sovits/custom_weights/raphael_sage/
```

---

## Key Ports & Services

| Service | Host | Port | Role |
|---|---|---|---|
| STT (speech-to-text) | `orin-nano` | `8001` | Transcribes isolated vocals for quality scoring |
| GPT-SoVITS inference | `orin-nano` | (post-training) | Serves the fine-tuned Raphael voice model |

The pipeline is entirely Ansible-managed — no systemd units are explicitly defined in these playbooks; execution is triggered manually or via periodic review cycles.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 11:16 UTC.*
