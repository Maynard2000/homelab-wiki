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
3. **STT transcription** — Sends each isolated vocal clip to the local STT service at `127.0.0.1:8001` via a multipart HTTP POST to `/v1/audio/transcriptions`. The returned text is used for content validation and metadata.

Output directories: `/opt/raphael-tts-dataset/isolated/` (stem-separated files) and `/opt/raphael-tts-dataset/curated/` (final reference clips).

### `filter_pure_sage.py` — Character-Aware Content Filter

This script applies semantic filtering to ensure only clips matching the "Great Sage" voice persona are retained:

- **Duration gate** — Discards clips shorter than 2.2s or longer than 12.0s.
- **Transcription** — Uses Faster-Whisper (`small.en`, CPU/int8) with word timestamps and VAD filtering to produce text.
- **Regex matching** — Applies `SAGE_START_RE` (matches canonical Great Sage opening phrases like "notice", "affirmative", "unique skill") and `RIMURU_NOISE_RE` (rejects casual/noise words like "dude", "gonna", "slime").
- **Post-filter isolation** — Runs vocal separation on matched clips, then applies `ffmpeg` with highpass at 85 Hz, FFT denoising (`afftdn=nf=-25`), loudness normalization (`loudnorm=I=-16:TP=-1.5:LRA=7`), resampling to 32 kHz mono PCM.
- **Manifest output** — Writes `pure_sage_manifest.json` with file paths, durations, and transcripts.

### `curate-raphael-refs.yml` — Ansible Orchestration

The playbook handles end-to-end deployment and execution:

1. Installs system dependencies (`ffmpeg`, `libsndfile1`, `python3-venv`).
2. Creates directory structure under `/opt/raphael-tts-dataset/`.
3. Streams WAV files from `pi4-worker-01` and `z170n` via `scp -3` (direct node-to-node transfer).
4. Creates a Python venv and installs `numpy<2`, `onnxruntime`, `audio-separator[cpu]`.
5. Copies `curate_refs.py` to the target and executes it.
6. Displays the top 5 curated clips from stdout.

### `curate_wiki.py` — Wiki Page Synthesis

A background worker on `agx-orin` that:

- Accepts actions: `pause`, `resume`, `prune`, `reorganize`.
- Synthesizes Markdown pages by combining Git commit diffs with RAG knowledge hits.
- Writes pages via `wiki_write_run()`, stamps a footer with timestamp and origin.
- Maintains state (`last_curated`, `pending_files`) and updates `home.md`.
- Uses a work lock (`_WORK_LOCK`) to prevent concurrent curation.

---

## 3. How It Is Deployed and Wired Together

### Data Flow

```
pi4-worker-01:/opt/raphael-tts/dataset/wavs/*.wav ──┐
                                                     ├── scp -3 ──▶ orin-nano:/opt/raphael-tts-dataset/raw/
z170n:/opt/raphael-train/work/refs/raphael_ref_predator.wav ──┘
                                                     │
                                                     ▼
                                          curate_refs.py (SNR pre-screen)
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
| SCP | `22` | SSH | Node-to-node file streaming |

### Deployment Mechanism

- **Ansible playbook** (`curate-raphael-refs.yml`) targets `orin-nano` with `become: true` for apt installs, then drops privileges (`become: false`) for user-space operations.
- **File transfer** uses `scp -3` delegated to `localhost`, enabling direct SSH between `pi4-worker-01`/`z170n` and `orin-nano` without routing through the control node.
- **Python venv** is created idempotently (`creates: "{{ curator_venv }}/bin/audio-separator"`), ensuring re-runs don't reinstall.
- **Script execution** is registered as `curate_out` and displayed via `ansible.builtin.debug`.

### Key Design Decisions

- **Pre-screening before isolation** — MDX separation is GPU/CPU-intensive; scoring all raw clips first avoids wasting compute on low-quality audio.
- **`numpy<2` pin** — Ensures compatibility with `onnxruntime` and `audio-separator` which haven't migrated to NumPy 2.x APIs.
- **Dual STT paths** — `curate_refs.py` uses the external STT service (port 8001) for speed; `filter_pure_sage.py` uses local Faster-Whisper for word-level timestamps needed by regex matching.
- **Loudness normalization** — The `loudnorm` filter targets EBU R128 at −16 LUFS with true-peak limiting at −1.5 dBTP, standardizing output for consistent TTS training.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 02:56 PM EST.*
