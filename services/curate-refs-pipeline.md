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

Output directories: `/opt/raphael-tts-dataset/raw` → `/opt/raphael-tts-dataset/isolated` → `/opt/raphael-tts-dataset/curated`.

### `filter_pure_sage.py` — Character-Aware Content Filter

This script applies semantic filtering to ensure only in-character "Great Sage" lines are selected for TTS training:

- **Duration gate** — Discards clips outside 2.2–12.0 seconds.
- **Transcription** — Uses Faster-Whisper (`small.en`, CPU/int8) with word timestamps and VAD filtering.
- **Regex matching** — `SAGE_START_RE` requires the transcript to begin with canonical Great Sage phrases (e.g., "Notice", "Answer", "Confirmed", "Unique skill"). `RIMURU_NOISE_RE` rejects clips containing casual/human speech patterns ("gonna", "dude", "slime", etc.).
- **Post-processing** — Matched clips undergo vocal isolation, then `ffmpeg` applies a highpass at 85 Hz, FFT denoising (`afftdn=nf=-25`), loudness normalization (`loudnorm=I=-16:TP=-1.5:LRA=7`), resampling to 32 kHz mono PCM S16LE.
- **Manifest** — Writes `pure_sage_manifest.json` with file paths, durations, and transcripts.

### `curate-raphael-refs.yml` — Ansible Orchestration

The playbook automates the full deployment and execution on `orin-nano`:

1. Installs system dependencies (`ffmpeg`, `libsndfile1`, `python3-venv`).
2. Creates dataset directory structure under `/opt/raphael-tts-dataset/`.
3. Streams WAV files from `pi4-worker-01` and a reference clip from `z170n` via `scp -3` (direct host-to-host transfer).
4. Creates a Python venv and installs `numpy<2`, `onnxruntime`, `audio-separator[cpu]`.
5. Copies `curate_refs.py` to the target and executes it.
6. Displays the top curated clips from stdout.

### `curate_wiki.py` — Wiki Synthesis Worker

Runs on `agx-orin` and synthesizes wiki pages from Git commit diffs and RAG knowledge hits. It acquires a work lock, generates Markdown content with a timestamped footer, publishes via `wiki_write_run`, and maintains state (last curated timestamps, pending files). Supports pause/resume/prune/reorganize actions.

---

## 3. How It Is Deployed and Wired Together

### Data Flow

```
pi4-worker-01:/opt/raphael-tts/dataset/wavs/*.wav ──┐
                                                     ├── scp -3 ──▶ orin-nano:/opt/raphael-tts-dataset/raw/
z170n:/opt/raphael-train/work/refs/raphael_ref_predator.wav ──┘
                                                     │
                                                     ▼
                                          curate_refs.py (SNR scoring + isolation + STT)
                                                     │
                                                     ▼
                                          /opt/raphael-tts-dataset/curated/
```

### Ports and Endpoints

| Service | Address | Protocol |
|---------|---------|----------|
| STT (Whisper API) | `127.0.0.1:8001` | HTTP multipart POST `/v1/audio/transcriptions` |
| SCP transfers | SSH (port 22) | `scp -3` with `BatchMode=yes`, `StrictHostKeyChecking=no` |

### Deployment Mechanism

Everything is driven by the Ansible playbook `curate-raphael-refs.yml`. The playbook targets `hosts: orin-nano` with `become: true` for system-level tasks, then drops privilege (`become: false`) for user-space operations. The venv is created idempotently (guarded by `creates: {{ curator_venv }}/bin/audio-separator`). The curation script runs as a single command task, and its stdout is registered and displayed for verification.

### Key Design Decisions

- **`numpy<2`** is pinned to maintain compatibility with `onnxruntime` and `audio-separator`.
- **Pre-screening before isolation** avoids wasting GPU/CPU on vocal separation for clips that will fail quality thresholds.
- **Two-stage filtering** (quality via SNR in `curate_refs.py`, content via regex in `filter_pure_sage.py`) separates concerns: one script optimizes for audio fidelity, the other for character accuracy.
- **`scp -3`** routes file transfers through the Ansible control node rather than requiring direct host-to-host SSH keys between workers.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 14:06 UTC.*
