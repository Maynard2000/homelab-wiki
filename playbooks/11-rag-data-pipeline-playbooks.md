# RAG Data Pipeline Playbooks

## Overview

The RAG Data Pipeline is a multi-stage, Ansible-orchestrated system for harvesting, curating, and fine-tuning voice data to produce a custom TTS model of the Great Sage / Raphael character. It spans two worker nodes — an Alpine-based `worker-01` for raw audio harvesting and an `orin-nano` for GPU-accelerated vocal isolation, scoring, and model training. The entire pipeline is driven by Ansible playbooks stored in `homelab-iac/playbooks/` and supporting Python scripts in `homelab-iac/files/`.

> **Note:** The node formerly named `pi4-worker-01` was renamed to `worker-01` (commit `da25942`). All references in inventory, telemetry, and playbooks now use `worker-01`. IP addresses for `worker-01` and `orin-nano` are not present in the provided Canonical Git Files — consult `inventory.ini` for exact IPv4 assignments.

---

## What Is Installed & Configured

| Component | Node | Purpose |
|---|---|---|
| `deploy_raphael_harvester.yml` | `worker-01` | Deploys harvester scripts & sources |
| `harvest_dataset.py` | `worker-01` | Downloads & silence-slices audio |
| `curate_refs.py` | `orin-nano` | Scores, isolates, transcribes clips |
| `run_sage_finetune.py` | `orin-nano` | Fine-tunes GPT-SoVITS v2 |

---

## Stage-by-Stage Breakdown

### 1. Harvester Deployment (`deploy_raphael_harvester.yml`)

**Target:** `worker-01` (Alpine Linux), runs as `maynard` with `become: true`.

This playbook creates the directory tree under `/opt/raphael-tts/dataset/` with subdirectories `raw/` and `wavs/`. It then populates a `sources.txt` file containing base64-encoded YouTube URLs paired with comma-separated timestamp ranges (e.g., `00:03:25-00:04:45`). These ranges pinpoint Great Sage dialogue segments across multiple episodes — Episode 1, Episode 2, a Season 2 clip, and a full Season 1 episode.

The playbook also deploys `harvest_dataset.py` inline via `ansible.builtin.copy`. This script:

- Parses `sources.txt` for URL + timestamp pairs
- Uses `yt-dlp` (or equivalent) to download each source
- Runs `ffmpeg` silence-slicing to cut clips into individual WAV files
- Names outputs sequentially as `raphael_0001.wav`, `raphael_0002.wav`, etc.
- Maintains a `.sliced_raw.log` for incremental re-runs without re-downloading

### 2. Curation & Vocal Isolation (`curate-raphael-refs.yml`)

**Target:** `orin-nano`, runs as `maynard` with `become: true`.

This playbook installs `ffmpeg`, `libsndfile1`, and `python3-venv` via `apt`, then copies `curate_refs.py` into `/opt/raphael-tts-dataset/`. The script executes inside a dedicated virtualenv at `/opt/raphael-tts-dataset/venv`.

**`curate_refs.py` pipeline:**

1. **Pre-screening** — Scans all WAVs in `/opt/raphael-tts-dataset/raw/`, computes duration, RMS, and SNR (signal-to-noise ratio in dB). Clips must be 4–11 seconds long. A composite score (`snr_db − duration_penalty`) ranks them; the top 25 are shortlisted.
2. **Vocal stem isolation** — Uses `audio_separator` with the `UVR-MDX-NET-Inst_HQ_3.onnx` model to strip instrumental bleed, outputting vocal-only WAVs to `/opt/raphael-tts-dataset/isolated/`.
3. **STT transcription** — Sends each isolated clip to a local Whisper-compatible endpoint at `127.0.0.1:8001` via `POST /v1/audio/transcriptions` (multipart form-data). Transcribed text is stored alongside the audio.
4. **Final curation** — Writes top-scoring clips to `/opt/raphael-tts-dataset/curated/` with metadata.

The playbook then prints the top 5 curated reference clips via `ansible.builtin.debug`.

### 3. Fine-Tuning (`run_sage_finetune.py`)

**Target:** `orin-nano`, GPU-accelerated.

This script fine-tunes **GPT-SoVITS v2** using curated vocal clips. It:

- Reads from `/opt/raphael-tts-dataset/isolated/` for source audio
- Normalizes each clip via `ffmpeg` (highpass 80 Hz, 32 kHz mono, PCM S16LE) into `/opt/raphael-tts-dataset/train_sage/wavs/`
- Builds a `train.list` manifest mapping WAV paths → experiment name → language → transcript text
- Runs a 5-step training sequence using pretrained models:
  - **BERT features** from `chinese-roberta-wwm-ext-large`
  - **HuBERT** from `chinese-hubert-base`
  - **S2G/S2D** pretrained weights (`s2G2333k.pth`, `s2D2333k.pth`)
  - **S1 BERT** checkpoint (`s1bert25hz-5kh-longer-epoch=12-step=369668.ckpt`)
- Outputs experiment logs to `/opt/raphael-tts-dataset/train_sage/logs/raphael_sage/`
- Saves final weights to `/opt/gpt-sovits/custom_weights/`

The script hardcodes 8 specific Great Sage dialogue lines (e.g., *"Attainment of both heat resistance and cold resistance…"*) as ground-truth transcripts for supervised fine-tuning.

---

## Data Flow Summary

```
worker-01                          orin-nano
─────────                          ─────────
sources.txt (YouTube URLs)
    │
    ▼
harvest_dataset.py
    │  yt-dlp + ffmpeg slice
    ▼
/opt/raphael-tts/dataset/raw/  ──►  /opt/raphael-tts-dataset/raw/
                                        │
                                        ▼
                                   curate_refs.py
                                   (SNR score → MDX isolate → STT)
                                        │
                                        ▼
                                   /opt/raphael-tts-dataset/curated/
                                        │
                                        ▼
                                   run_sage_finetune.py
                                   (GPT-SoVITS v2 fine-tune)
                                        │
                                        ▼
                                   /opt/gpt-sovits/custom_weights/
```

---

## Key Ports & Endpoints

| Service | Host | Port |
|---|---|---|
| Whisper STT API | `orin-nano` (`127.0.0.1`) | `8001` |

The STT endpoint is local-only on `orin-nano`; `curate_refs.py` communicates with it via HTTP multipart POST. No external network calls are made during curation or training.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 08:16 PM EST.*
