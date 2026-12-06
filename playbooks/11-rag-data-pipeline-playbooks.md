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

The playbook copies `curate_refs.py` to `{{ dataset_root }}/curate_refs.py` (owned by `maynard`, mode `0755`) and executes it using a dedicated curator virtualenv (`{{ curator_venv }}/bin/python3`). The script runs with `become: false` — no root privileges needed.

**How it works internally:**

1. **Pre-screening:** Scans all `.wav` files in `/opt/raphael-tts-dataset/raw/`. Each clip is analyzed for duration, RMS energy, and SNR (signal-to-noise ratio computed from 50ms frame RMS percentiles at the 15th and 85th). Clips must be 4.0–11.0 seconds to pass. A composite score (`snr_db − duration_penalty`) ranks them; the top 25 are shortlisted.

2. **Vocal stem isolation:** Uses the `audio_separator` library with the `UVR-MDX-NET-Inst_HQ_3.onnx` model to extract the vocal track from each shortlisted clip. Output goes to `/opt/raphael-tts-dataset/isolated/`.

3. **STT transcription:** Each isolated clip is sent via multipart HTTP POST to a local Whisper-compatible STT service at `127.0.0.1:8001/v1/audio/transcriptions`. The returned text is used for downstream filtering.

The playbook then prints the top 5 curated clips from stdout for quick review.

### 3. Sage Speech Filtering (`filter_pure_sage.py`)

**Target:** `orin-nano`, lives at `/opt/raphael-tts-dataset/filter_pure_sage.py`.

This script separates Great Sage's formal, robotic speech from Rimuru's casual dialogue. It uses two regex patterns:

- **`SAGE_START_RE`** — matches canonical Great Sage phrases: *"notice", "answer", "confirmed", "understood", "report", "warning", "affirmative", "acquisition", "analysis", "unique skill", "extra skill"*, etc.
- **`RIMURU_NOISE_RE`** — flags casual/human speech markers: *"gonna", "wanna", "dude", "heck", "slime", "baldi", "shabam"*, etc.

Clips matching Sage patterns and lacking Rimuru noise are moved to `/opt/raphael-tts-dataset/pure_sage/`. The script also performs word-level transcription via subprocess for validation.

### 4. Model Fine-Tuning (`run_sage_finetune.py`)

**Target:** `orin-nano`, runs from `/opt/gpt-sovits/repo/` using the venv at `/opt/gpt-sovits/venv/bin/python3`.

This script fine-tunes **GPT-SoVITS v2** on a hand-curated set of 8 confirmed Great Sage clips (IDs `0008`, `0009`, `0021`, `0026`, `0038`, `0113`, `0134`, `0161`). Each clip's expected text is hardcoded alongside its ID.

**Pipeline steps:**

1. **Audio preparation:** Each isolated vocal WAV is re-encoded via ffmpeg — highpass at 80 Hz, resampled to 32 kHz mono, PCM S16LE — into `/opt/raphael-tts-dataset/train_sage/wavs/sage_NNNN.wav`.
2. **Training list generation:** A `train.list` file maps each WAV to the experiment name `raphael_sage`, language `en`, and its transcript.
3. **Pretrained model loading:** Uses GPT-SoVITS v2 pretrained weights (`s2G2333k.pth`, `s2D2333k.pth`, `s1bert25hz` checkpoint), Chinese RoBERTa BERT, and Chinese HuBERT for feature extraction.
4. **Training execution:** Runs in 5 stages (phoneme/BERT extraction → S2 training → S1 training → inference → export), all on CUDA device 0, with `PYTHONPATH` set to include both the repo root and `GPT_SoVITS/`.
5. **Output:** Final weights land in `/opt/gpt-sovits/custom_weights/`.

### 5. Inspection Playbook (`inspect-tts-env.yml`)

A lightweight read-only playbook targeting `orin-nano` that fetches `curate_refs.py` and `filter_pure_sage.py` from `/opt/raphael-tts-dataset/` into `/tmp/orin-tts-inspect/` on the control node. Used for periodic code review without SSH-ing into the worker.

---

## Data Flow Summary

```
pi4-worker-01                          orin-nano
─────────────                          ─────────
sources.txt → harvest_dataset.py       curate_refs.py
  ↓ (yt-dlp + ffmpeg)                   ↓ (pre-screen → MDX isolate → STT)
/opt/raphael-tts/dataset/wavs/         /opt/raphael-tts-dataset/isolated/
  ↓ (transfer)                           ↓
                                        filter_pure_sage.py
                                          ↓
                                        /opt/raphael-tts-dataset/pure_sage/
                                          ↓
                                        run_sage_finetune.py
                                          ↓
                                        /opt/gpt-sovits/custom_weights/
```

---

## Ports & Services

| Service | Host | Port | Role |
|---|---|---|---|
| STT (Whisper-compatible) | `orin-nano` | `8001` | Transcribes isolated vocal clips |
| CUDA training | `orin-nano` | GPU 0 | GPT-SoVITS v2 fine-tuning |

No systemd units are explicitly defined in these playbooks — all scripts are invoked ad-hoc via `ansible.builtin.command` or manual execution.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 17:10 UTC.*
