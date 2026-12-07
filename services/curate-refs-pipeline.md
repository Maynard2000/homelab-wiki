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
3. **STT transcription** — Sends each isolated vocal clip to the local STT service at `127.0.0.1:8001` via a multipart HTTP POST to `/v1/audio/transcriptions`. The returned text is used for quality validation and content tagging.

Output directories: `/opt/raphael-tts-dataset/isolated/` (stem-separated files) and `/opt/raphael-tts-dataset/curated/` (final reference clips).

### `filter_pure_sage.py` — Character-Aware Content Filter

This script applies semantic filtering to ensure only clips matching the "Great Sage" character voice are retained:

- **Duration gate** — Discards clips shorter than 2.2s or longer than 12.0s.
- **Transcription** — Uses Faster-Whisper (`small.en`, CPU/int8) with word-level timestamps and VAD filtering.
- **Regex matching** — Applies `SAGE_START_RE` (matches canonical Great Sage opening phrases like "notice", "affirmative", "unique skill", "announcement") and `RIMURU_NOISE_RE` (rejects casual/human phrases like "gonna", "dude", "slime", "heck").
- **Post-filter processing** — Matched clips undergo vocal isolation, then `ffmpeg` processing: highpass at 85 Hz, FFT denoise (`nf=-25`), loudness normalization (`I=-16, TP=-1.5, LRA=7`), resampled to 32 kHz mono PCM S16LE.
- **Manifest output** — Writes `pure_sage_manifest.json` with file paths, durations, and transcripts.

### `curate-raphael-refs.yml` — Ansible Orchestration

The playbook runs end-to-end on `orin-nano`:

1. Installs system dependencies (`ffmpeg`, `libsndfile1`, `python3-venv`).
2. Creates directory structure under `/opt/raphael-tts-dataset/`.
3. Streams WAV files from `pi4-worker-01` and `z170n` via `scp -3` (direct node-to-node transfer).
4. Creates a Python venv and installs `numpy<2`, `onnxruntime`, `audio-separator[cpu]`.
5. Deploys `curate_refs.py` and executes it.
6. Displays top 5 curated clips from stdout.

### `curate_wiki.py` — Wiki Page Synthesis

Runs on `agx-orin` and synthesizes documentation pages by combining Git commit history with RAG knowledge hits. It acquires a work lock, generates Markdown content with a timestamped footer, publishes via `wiki_write_run`, and maintains state (last curated timestamps, pending files). Supports pause/resume/prune/reorganize actions.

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
                                          ┌──────────┴──────────┐
                                          ▼                     ▼
                                   isolated/ (stems)     STT @ 127.0.0.1:8001
                                          │                     │
                                          ▼                     ▼
                                    curated/ (final)      transcript text
```

### Ports and Endpoints

| Service | Port | Protocol | Role |
|---------|------|----------|------|
| STT API | `8001` | HTTP (multipart POST) | Whisper-compatible transcription |
| SCP | `22` | SSH | Node-to-node file streaming |

### Deployment Mechanism

Everything is deployed via the `curate-raphael-refs.yml` Ansible playbook targeting `orin-nano`. The playbook uses `become: true` for system package installation, then drops privilege (`become: false`) for user-space operations. The venv is created idempotently (guarded by `creates: {{ curator_venv }}/bin/audio-separator`). Scripts are copied from `homelab-iac/files/` into the dataset root with mode `0755`, owned by user `maynard`.

### Key Design Decisions

- **Pre-screening before isolation** — SNR scoring runs on all raw WAVs first; only the top 25 proceed to the expensive MDX model inference, saving compute on `orin-nano`.
- **Two-stage filtering** — `curate_refs.py` handles quality (SNR, duration); `filter_pure_sage.py` handles content (character voice matching). They can run independently.
- **Local STT** — The Whisper endpoint runs on the same node (`127.0.0.1:8001`), avoiding network latency for short clips.
- **`numpy<2` pin** — Prevents ABI incompatibility with `onnxruntime` and `audio-separator` which were built against numpy 1.x.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 01:30 AM EST.*
