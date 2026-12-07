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
3. **STT transcription** — Sends each isolated vocal clip to the local STT service at `127.0.0.1:8001` via a multipart HTTP POST to `/v1/audio/transcriptions`. The returned text is used for quality validation and metadata.

Output directories:
- `/opt/raphael-tts-dataset/raw/` — input WAVs
- `/opt/raphael-tts-dataset/isolated/` — separated vocal stems
- `/opt/raphael-tts-dataset/curated/` — final cleaned clips

### `filter_pure_sage.py` — Content-Aware Character Filter

This script adds a semantic layer on top of raw audio. It:

1. **Duration gate** — Discards clips outside 2.2–12.0 seconds.
2. **Transcription** — Uses Faster-Whisper (`small.en`, CPU/int8) with word timestamps and VAD filtering to get text.
3. **Regex matching** — Applies `SAGE_START_RE` (matches canonical Great Sage line openers like "Notice", "Answer", "Confirmed", "Unique Skill", etc.) and `RIMURU_NOISE_RE` (rejects clips containing casual/human speech markers like "gonna", "dude", "slime", etc.).
4. **Vocal isolation + normalization** — For matched clips, runs UVR-MDX-NET separation, then applies `ffmpeg` with a highpass at 85 Hz, FFT denoising (`afftdn=nf=-25`), loudness normalization (`loudnorm=I=-16:TP=-1.5:LRA=7`), resamples to 32 kHz mono PCM S16LE.
5. **Manifest output** — Writes `pure_sage_manifest.json` with file paths, durations, and transcripts.

### `curate-raphael-refs.yml` — Ansible Orchestration

The playbook runs end-to-end on `orin-nano`:

1. Installs system dependencies (`ffmpeg`, `libsndfile1`, `python3-venv`).
2. Creates dataset directory structure owned by user `maynard`.
3. Streams WAV files from `pi4-worker-01` and a reference clip from `z170n` via `scp -3` (direct node-to-node transfer).
4. Creates the Python venv and installs `numpy<2`, `onnxruntime`, `audio-separator[cpu]`.
5. Copies `curate_refs.py` to the dataset root.
6. Executes the curation script and displays the top 5 results.

### `curate_wiki.py` — Wiki Page Synthesis

Runs on `agx-orin` and synthesizes Markdown wiki pages from Git commit diffs and RAG knowledge hits. It acquires a work lock, generates content via `synthesize_subject()`, publishes via `wiki_write_run()`, and maintains state (timestamps, pending files). Supports pause/resume/prune/reorganize actions for background management.

---

## 3. How It Is Deployed and Wired Together

### Data Flow

```
pi4-worker-01:/opt/raphael-tts/dataset/wavs/*.wav ──scp -3──┐
                                                              ▼
z170n:/opt/raphael-train/work/refs/raphael_ref_predator.wav ─┘
                                                              │
                                                              ▼
                                              orin-nano:/opt/raphael-tts-dataset/raw/
                                                              │
                                              ┌───────────────┼───────────────┐
                                              ▼               ▼               ▼
                                       curate_refs.py   filter_pure_sage.py
                                              │               │
                                              ▼               ▼
                                         /curated/       /pure_sage/
                                                          + manifest.json
```

### Ports and Endpoints

| Service | Address | Protocol |
|---------|---------|----------|
| STT API | `127.0.0.1:8001` | HTTP multipart POST (`/v1/audio/transcriptions`) |
| SSH (scp -3) | `pi4-worker-01`, `z170n` | BatchMode, StrictHostKeyChecking=no |

### Deployment Mechanism

Everything is driven by the Ansible playbook `curate-raphael-refs.yml`. The playbook uses `become: true` for system-level tasks (apt, directory creation) and `become: false` for user-space operations (venv, script execution). The venv is created idempotently via the `creates` guard on `{{ curator_venv }}/bin/audio-separator`. Scripts are deployed via `ansible.builtin.copy` from `homelab-iac/files/` with mode `0755`.

### Key Design Decisions

- **Pre-screening before expensive separation**: SNR scoring filters out low-quality clips before running the GPU/CPU-intensive MDX model, saving compute on the Orin Nano.
- **Two complementary filters**: `curate_refs.py` optimizes for audio quality (SNR); `filter_pure_sage.py` optimizes for content relevance (character voice lines only).
- **32 kHz mono normalization**: Final output is standardized for TTS training pipelines that expect consistent sample rates.
- **Wiki curation is separate**: `curate_wiki.py` runs on `agx-orin` and handles documentation generation independently from the audio pipeline, using a lock file to prevent concurrent writes.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 05:44 AM EST.*
