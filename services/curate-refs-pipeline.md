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
- `/opt/raphael-tts-dataset/curated/` — final cleaned clips

### `filter_pure_sage.py` — Character-Aware Content Filter

This script applies semantic filtering to ensure only "Great Sage" character lines are selected:

1. **Duration gate** — Discards clips shorter than 2.2s or longer than 12.0s.
2. **Transcription** — Uses Faster-Whisper (`small.en`, CPU/int8) with word timestamps and VAD filtering.
3. **Regex matching** — Applies `SAGE_START_RE` (matches canonical Great Sage speech patterns like "notice", "affirmative", "unique skill") and `RIMURU_NOISE_RE` (rejects casual/human speech patterns like "gonna", "dude", "slime").
4. **Vocal isolation + cleanup** — Runs MDX separation, then applies ffmpeg post-processing: highpass at 85Hz, FFT denoising (`afftdn=nf=-25`), loudness normalization (`loudnorm=I=-16:TP=-1.5:LRA=7`), resampled to 32kHz mono PCM s16le.

Output: `/opt/raphael-tts-dataset/pure_sage/` with a `pure_sage_manifest.json` containing file paths, durations, and transcripts.

### `curate-raphael-refs.yml` — Ansible Orchestration

The playbook automates the full deployment and execution:

1. Installs system dependencies (`ffmpeg`, `libsndfile1`, `python3-venv`)
2. Creates dataset directory structure
3. Streams WAV files from `pi4-worker-01` and `z170n` via `scp -3` (direct node-to-node transfer)
4. Creates the Python venv and installs `numpy<2`, `onnxruntime`, `audio-separator[cpu]`
5. Deploys `curate_refs.py` to the target
6. Executes the curation script and displays results

### `curate_wiki.py` — Wiki Page Synthesis

Runs on `agx-orin` and synthesizes Markdown wiki pages from Git commit diffs and RAG knowledge hits. It maintains state (last curated timestamps, pending files), supports pause/resume/prune/reorganize actions, and writes published pages via `wiki_write_run()`.

---

## 3. How It Is Deployed and Wired Together

### Data Flow

```
pi4-worker-01:/opt/raphael-tts/dataset/wavs/*.wav ──┐
                                                     ├── scp -3 ──► orin-nano:/opt/raphael-tts-dataset/raw/
z170n:/opt/raphael-train/work/refs/raphael_ref_predator.wav ──┘
                                                     │
                                                     ▼
                                          curate_refs.py (SNR scoring + MDX isolation + STT)
                                                     │
                                                     ▼
                                          /opt/raphael-tts-dataset/curated/
```

### Ports and Endpoints

| Service | Port | Protocol | Role |
|---------|------|----------|------|
| STT API | `127.0.0.1:8001` | HTTP (multipart POST) | Whisper-compatible transcription |
| SCP transfer | SSH (22) | `scp -3` | Direct node-to-node file streaming |

### Deployment Details

- **User/ownership**: All files owned by `maynard:maynard`, mode `0755` for scripts, `0755` for directories.
- **Execution context**: The Ansible playbook runs with `become: true` for apt/directory tasks but drops to `become: false` for the Python execution (runs as `maynard`).
- **Idempotency**: The venv creation uses `creates: "{{ curator_venv }}/bin/audio-separator"` to skip if already installed.
- **Model loading**: The UVR-MDX-NET ONNX model is loaded by `audio-separator` at runtime—no separate download step in the playbook (assumed pre-cached or bundled).

### Wiki Curation Loop

`curate_wiki.py` operates independently on `agx-orin`, using a work lock (`_WORK_LOCK`) to prevent concurrent writes. It loads a manifest of subjects, matches pending Git files to watched paths, synthesizes content, and publishes via the wiki API. State is persisted between runs with timestamps and pending file lists.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 12:17 PM EST.*
