# RAG Reference Curation Pipeline

## Overview

The RAG Reference Curation Pipeline is an automated audio-processing workflow that takes raw voice recordings, isolates clean vocal stems, scores and filters them by quality and content relevance, and produces curated datasets of reference clips suitable for TTS training and retrieval-augmented generation. It operates across multiple homelab nodes—pulling audio from `pi4-worker-01` and `z170n`, processing on `orin-nano`, and writing wiki pages via `agx-orin`.

---

## 1. What Is Installed and Configured

| Component | Location | Purpose |
|-----------|----------|---------|
| `curate_refs.py` | `/opt/raphael-tts-dataset/curate_refs.py` | Main curation script: SNR scoring, vocal isolation, STT transcription |
| `filter_pure_sage.py` | `/opt/raphael-tts-dataset/` (deployed via `homelab-iac/files/`) | Content-aware filter that selects only "Great Sage" character lines |
| `curate-raphael-refs.yml` | `homelab-iac/playbooks/` | Ansible playbook orchestrating the full pipeline on `orin-nano` |
| `curate_wiki.py` | `lab-runner/tools/` | Wiki-side curation: synthesizes Markdown pages from Git diffs + RAG hits |
| Python venv | `/opt/raphael-tts-dataset/venv` | Isolated environment with `numpy<2`, `onnxruntime`, `audio-separator[cpu]` |
| System packages | `orin-nano` (apt) | `ffmpeg`, `libsndfile1`, `python3-venv` |
| UVR-MDX-NET model | `UVR-MDX-NET-Inst_HQ_3.onnx` | ONNX model for vocal/instrument stem separation |
| STT endpoint | `127.0.0.1:8001` | Local Whisper-compatible speech-to-text API |
| Faster-Whisper | `small.en` model, CPU/int8 | Used by `filter_pure_sage.py` for word-level transcription |

---

## 2. What Each Service/Component Does

### `curate_refs.py` — Quality-First Audio Curation

This script processes raw WAV files through a multi-stage pipeline:

1. **Pre-screening** — Reads each WAV, computes RMS energy, frame-level noise floor (15th percentile), speech level (85th percentile), and derives an SNR score in dB. Clips are penalized if duration deviates from the ideal ~6.5 seconds. The top 25 scoring clips are shortlisted.
2. **Vocal stem isolation** — Runs the `audio-separator` library with the UVR-MDX-NET-Inst_HQ_3 model to split each shortlisted clip into vocal and instrumental stems. Only the vocal stem is kept.
3. **STT transcription** — Sends each isolated vocal clip to the local STT service at `127.0.0.1:8001` via a multipart HTTP POST to `/v1/audio/transcriptions`. The returned text is used for content validation.

Output directories:
- `/opt/raphael-tts-dataset/raw/` — input WAVs
- `/opt/raphael-tts-dataset/isolated/` — separated vocal stems
- `/opt/raphael-tts-dataset/curated/` — final reference clips

### `filter_pure_sage.py` — Character-Aware Content Filter

This script applies semantic filtering to ensure only clips matching the "Great Sage" voice persona survive:

1. **Duration gate** — Discards clips outside 2.2–12.0 seconds.
2. **Transcription** — Uses Faster-Whisper (`small.en`, CPU/int8) with word timestamps and VAD filtering.
3. **Regex matching** — Applies `SAGE_START_RE` (matches canonical Great Sage opening phrases like "notice", "affirmative", "unique skill") and `RIMURU_NOISE_RE` (rejects casual/noise words like "gonna", "dude", "slime").
4. **Vocal isolation + normalization** — Runs UVR-MDX-NET separation, then applies `ffmpeg` with highpass at 85 Hz, FFT denoising (`afftdn=nf=-25`), and loudness normalization (`loudnorm=I=-16:TP=-1.5:LRA=7`) at 32 kHz mono PCM.
5. **Manifest output** — Writes `pure_sage_manifest.json` with file paths, durations, and transcripts.

### `curate-raphael-refs.yml` — Ansible Orchestration

The playbook automates the full deployment and execution on `orin-nano`:

1. Installs system dependencies (`ffmpeg`, `libsndfile1`, `python3-venv`).
2. Creates dataset directory structure under `/opt/raphael-tts-dataset/`.
3. Streams WAV files from `pi4-worker-01` and `z170n` via `scp -3` (direct host-to-host transfer).
4. Creates a Python venv and installs `numpy<2`, `onnxruntime`, `audio-separator[cpu]`.
5. Deploys `curate_refs.py` and executes it.
6. Displays top 5 curated clips from stdout.

### `curate_wiki.py` — Wiki Page Synthesis

Runs on `agx-orin` and synthesizes Markdown wiki pages by combining Git commit diffs with RAG knowledge hits. It supports actions: `pause`, `resume`, `prune` (deletes orphan pages), and `reorganize` (optimizes taxonomy). Each curated page is stamped with a timestamp footer and published via `wiki_write_run`.

---

## 3. How It Is Deployed and Wired Together

### Data Flow

```
pi4-worker-01:/opt/raphael-tts/dataset/wavs/*.wav ──┐
                                                     ├── scp -3 ──▶ orin-nano:/opt/raphael-tts-dataset/raw/
z170n:/opt/raphael-train/work/refs/raphael_ref_predator.wav ──┘
                                                     │
                                                     ▼
                                          curate_refs.py (SNR scoring)
                                                     │
                                                     ▼
                                          UVR-MDX-NET vocal isolation
                                                     │
                                                     ▼
                                          STT @ 127.0.0.1:8001
                                                     │
                                                     ▼
                                    /opt/raphael-tts-dataset/curated/
```

### Ports and Endpoints

| Service | Port | Protocol | Role |
|---------|------|----------|------|
| STT API | `8001` | HTTP (multipart POST) | Whisper-compatible transcription |
| SSH/SCP | `22` | SSH | Host-to-host audio streaming (`scp -3`) |

### Deployment Details

- **User/ownership**: All files owned by `maynard:maynard`, mode `0755` for scripts.
- **Venv isolation**: `/opt/raphael-tts-dataset/venv` — created idempotently (skips if `bin/audio-separator` exists).
- **Ansible execution**: `become: true` for system tasks; `become: false` for user-space operations (venv, script execution).
- **Idempotency**: The `creates` guard on the venv task prevents redundant pip installs. Directory creation uses `state: directory` which is inherently idempotent.
- **Wiki curation lock**: `curate_wiki.py` uses a `_WORK_LOCK` (non-blocking acquire) to prevent concurrent wiki writes, yielding automatically when interactive chat is active.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 10:10 AM EST.*
