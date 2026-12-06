# RAG Reference Curation Pipeline

## Overview

The RAG Reference Curation Pipeline is an automated audio-processing workflow that takes raw voice recordings, isolates clean vocal stems, scores and filters them by quality and content relevance, and produces a curated dataset of reference clips suitable for TTS training and retrieval-augmented generation. It operates across multiple homelab nodes—pulling audio from `pi4-worker-01` and `z170n`, processing on `orin-nano`, and writing wiki pages via `agx-orin`.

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

Output directories: `/opt/raphael-tts-dataset/isolated/` (stem-separated files) and `/opt/raphael-tts-dataset/curated/` (final reference clips).

### `filter_pure_sage.py` — Character-Aware Content Filter

This script applies a semantic filter to ensure only clips matching the "Great Sage" persona are retained:

- **Duration gate** — Discards clips outside 2.2–12.0 seconds.
- **Transcription** — Uses Faster-Whisper (`small.en`, CPU/int8) with word timestamps and VAD filtering.
- **Regex matching** — `SAGE_START_RE` matches canonical Great Sage opening phrases (e.g., "Notice", "Answer", "Confirmed", "Unique Skill"). `RIMURU_NOISE_RE` rejects clips containing casual/human speech patterns ("gonna", "dude", "slime", etc.).
- **Post-filter processing** — Matched clips undergo vocal isolation, then `ffmpeg` applies highpass at 85 Hz, FFT denoising (`afftdn=nf=-25`), loudness normalization (`loudnorm=I=-16:TP=-1.5:LRA=7`), resampling to 32 kHz mono PCM S16LE.
- **Manifest output** — Writes `pure_sage_manifest.json` with file paths, durations, and transcripts.

### `curate-raphael-refs.yml` — Ansible Orchestration

The playbook automates the full deployment and execution on `orin-nano`:

1. Installs system dependencies (`ffmpeg`, `libsndfile1`, `python3-venv`).
2. Creates dataset directory structure (`raw/`, `isolated/`, `curated/`).
3. Streams WAV files from `pi4-worker-01` and a reference clip from `z170n` via `scp -3` (host-to-host transfer through localhost).
4. Creates the Python venv and installs pinned dependencies.
5. Deploys `curate_refs.py` and executes it.
6. Displays the top curated clips from stdout.

### `curate_wiki.py` — Wiki Page Synthesis

Runs on `agx-orin` and synthesizes Markdown wiki pages from Git commit history and RAG knowledge hits. It acquires a work lock, generates content with a timestamp footer, publishes via `wiki_write_run`, and maintains state (last curated timestamps, pending files). Supports pause/resume/prune/reorganize actions for background management.

---

## 3. How It Is Deployed and Wired Together

### Data Flow

```
pi4-worker-01:/opt/raphael-tts/dataset/wavs/*.wav ──┐
                                                     ├── scp -3 ──▶ orin-nano:/opt/raphael-tts-dataset/raw/
z170n:/opt/raphael-train/work/refs/raphael_ref_predator.wav ──┘
                                                     │
                                                     ▼
                                          curate_refs.py (SNR pre-screen → top 25)
                                                     │
                                                     ▼
                                          UVR-MDX-NET vocal isolation → /isolated/
                                                     │
                                                     ▼
                                          STT @ 127.0.0.1:8001 → transcription
                                                     │
                                                     ▼
                                          /curated/ (final TTS reference clips)
```

### Ports and Endpoints

| Service | Port | Protocol | Role |
|---------|------|----------|------|
| STT API | `8001` | HTTP (multipart POST) | Whisper-compatible transcription |
| SSH/SCP | `22` | SSH | Host-to-host audio streaming (`scp -3`) |

### Deployment Mechanism

Everything is deployed via the Ansible playbook `curate-raphael-refs.yml` targeting `orin-nano`. The playbook uses `become: true` for system package installation and directory creation, then drops privilege (`become: false`) for venv creation and script execution. The Python venv is idempotent—guarded by a `creates:` check on the `audio-separator` binary. Scripts are copied from `homelab-iac/files/` to the dataset root with mode `0755`, owned by user `maynard`.

### Wiki Curation Loop

`curate_wiki.py` on `agx-orin` operates independently, pulling Git diffs and RAG hits to produce documentation pages. It uses a file-based lock (`_WORK_LOCK`) to prevent concurrent writes, maintains persistent state via `_save_state()`, and updates the wiki home page after each successful curation cycle.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 15:45 UTC.*
