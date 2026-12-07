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

This script applies semantic filtering to ensure only in-character "Great Sage" lines are selected:

1. **Duration gate** — Discards clips outside 2.2–12.0 seconds.
2. **Transcription** — Uses Faster-Whisper (`small.en`, CPU, int8) with word timestamps and VAD filtering to transcribe each WAV.
3. **Regex matching** — Applies two regex patterns:
   - `SAGE_START_RE`: Matches canonical Great Sage opening phrases ("notice", "answer", "confirmed", "unique skill", etc.)
   - `RIMURU_NOISE_RE`: Rejects clips containing casual/human speech patterns ("gonna", "dude", "slime", etc.)
4. **Vocal isolation + normalization** — Matched clips go through the same UVR-MDX-NET separation, then are processed with `ffmpeg`: highpass at 85 Hz, FFT denoising (`nf=-25`), loudness normalization to -16 LUFS with -1.5 dBTP ceiling, resampled to 32 kHz mono PCM S16LE.

Output: `/opt/raphael-tts-dataset/pure_sage/` with a `pure_sage_manifest.json` containing file paths, durations, and transcripts.

### `curate_wiki.py` — Wiki Page Synthesis

Runs on `agx-orin` and synthesizes documentation pages by combining Git commit history with RAG knowledge hits. It acquires a work lock, generates Markdown content with a timestamped footer, publishes via `wiki_write_run()`, and updates a state file tracking `last_curated` timestamps and pending files. Supports pause/resume/prune/reorganize actions.

---

## 3. How It Is Deployed and Wired Together

### Deployment via Ansible

The `curate-raphael-refs.yml` playbook targets `orin-nano` and executes in sequence:

| Step | Action | Details |
|------|--------|---------|
| 1 | Install system deps | `ffmpeg`, `libsndfile1`, `python3-venv` via apt |
| 2 | Create directories | `raw/`, `isolated/`, `curated/` under `/opt/raphael-tts-dataset/` |
| 3 | Stream audio from `pi4-worker-01` | `scp -3` pulls `*.wav` from `/opt/raphael-tts/dataset/wavs/` |
| 4 | Stream reference from `z170n` | `scp -3` pulls `raphael_ref_predator.wav` from `/opt/raphael-train/work/refs/` |
| 5 | Create Python venv | Installs `numpy<2`, `onnxruntime`, `audio-separator[cpu]` |
| 6 | Deploy script | Copies `curate_refs.py` to dataset root, mode 0755, owned by `maynard` |
| 7 | Execute pipeline | Runs `curate_refs.py` via the venv Python, captures stdout |
| 8 | Display results | Prints top 5 curated clips from stdout |

### Data Flow

```
pi4-worker-01 ──scp -3──▶ orin-nano:/opt/raphael-tts-dataset/raw/
z170n ──────────scp -3──▶ orin-nano:/opt/raphael-tts-dataset/raw/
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

### Key Ports and Interfaces

| Interface | Port | Protocol | Role |
|-----------|------|----------|------|
| STT API | `8001` | HTTP multipart POST | Whisper-compatible transcription |
| SCP transfer | 22 | SSH | Inter-node audio streaming |

### Ownership and Permissions

All dataset files are owned by user `maynard` (group `maynard`, mode `0755`). The Ansible playbook uses `become: true` for system-level tasks (apt, directory creation) but drops to the unprivileged user for venv creation and script execution (`become: false`).

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 11:07 PM EST.*
