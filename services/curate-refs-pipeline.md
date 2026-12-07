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

This script applies semantic filtering to ensure only in-character "Great Sage" lines are selected for the TTS dataset:

- **Duration gate** — Discards clips shorter than 2.2s or longer than 12.0s.
- **Transcription** — Uses Faster-Whisper (`small.en`, CPU/int8) with word-level timestamps and VAD filtering.
- **Regex matching** — Applies `SAGE_START_RE` (matches canonical Great Sage opening phrases like "notice", "affirmative", "unique skill", "announcement") and rejects clips matching `RIMURU_NOISE_RE` (casual/contemporary language like "gonna", "dude", "slime", "heck").
- **Post-filter processing** — Matched clips undergo vocal isolation, then `ffmpeg` processing: highpass at 85 Hz, FFT denoising (`afftdn=nf=-25`), loudness normalization (`loudnorm=I=-16:TP=-1.5:LRA=7`), resampled to 32 kHz mono PCM.
- **Manifest output** — Writes `pure_sage_manifest.json` with file paths, durations, and transcripts.

### `curate_wiki.py` — Automated Wiki Page Synthesis

A background worker on `agx-orin` that synthesizes wiki documentation by combining Git commit history with RAG knowledge hits. It supports pause/resume, pruning of orphan pages, and taxonomy reorganization. Each curated page is stamped with a UTC timestamp and published via `wiki_write_run()`.

---

## 3. How It Is Deployed and Wired Together

### Deployment via Ansible

The `curate-raphael-refs.yml` playbook targets `orin-nano` and executes these stages in order:

| Stage | Mechanism | Details |
|-------|-----------|---------|
| System deps | `apt` | Installs `ffmpeg`, `libsndfile1`, `python3-venv` |
| Directory setup | `file` module | Creates `raw/`, `isolated/`, `curated/` under `/opt/raphael-tts-dataset/` |
| Audio ingestion | `scp -3` (delegated) | Streams WAVs from `pi4-worker-01:/opt/raphael-tts/dataset/wavs/` and `z170n:/opt/raphael-train/work/refs/raphael_ref_predator.wav` directly to `orin-nano` |
| Venv creation | `shell` | Creates `/opt/raphael-tts-dataset/venv`, installs `numpy<2`, `onnxruntime`, `audio-separator[cpu]` |
| Script deploy | `copy` | Pushes `curate_refs.py` from `homelab-iac/files/` to the dataset root |
| Execution | `command` | Runs the curation script as user `maynard` (no `become`) |
| Output | `debug` | Prints top 5 curated clips from stdout |

### Data Flow

```
pi4-worker-01 ──scp -3──▶ orin-nano:/opt/raphael-tts-dataset/raw/
z170n ──────────scp -3──▶ orin-nano:/opt/raphael-tts-dataset/raw/
                                    │
                                    ▼
                          curate_refs.py (SNR pre-screen → top 25)
                                    │
                                    ▼
                          UVR-MDX-NET vocal isolation → isolated/
                                    │
                                    ▼
                          STT @ 127.0.0.1:8001 → transcription
                                    │
                                    ▼
                          curated/ (final TTS reference clips)
```

### Key Ports and Interfaces

| Interface | Port | Protocol | Role |
|-----------|------|----------|------|
| STT service | `8001` | HTTP (multipart POST) | Whisper-compatible transcription |
| SCP transfer | `22` | SSH | Direct host-to-host audio streaming |

### Wiki Curation Loop

`curate_wiki.py` runs independently on `agx-orin`. It acquires a work lock, loads a manifest of watched subjects, matches recent Git commits against RAG hits, synthesizes Markdown, and publishes via the wiki API. State (last curated timestamps, pending files) is persisted between runs. The worker yields automatically when interactive chat is active and can be paused/resumed via control actions.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 07:52 AM EST.*
