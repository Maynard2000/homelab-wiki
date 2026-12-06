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
3. **STT transcription** — Sends each isolated vocal clip to the local STT service at `127.0.0.1:8001` via a multipart HTTP POST to `/v1/audio/transcriptions`. The returned text is used for quality validation and metadata.

Output lands in `/opt/raphael-tts-dataset/curated/`.

### `filter_pure_sage.py` — Character-Aware Content Filter

This script targets a specific use case: extracting only clips where the speaker delivers "Great Sage" lines (formal, declarative speech patterns). It works by:

1. **Duration gate** — Discards clips outside 2.2–12.0 seconds.
2. **Transcription** — Uses `faster-whisper` (local `small.en` model, int8 on CPU) with word timestamps and VAD filtering.
3. **Regex matching** — Applies `SAGE_START_RE` (matches formal openings like "notice", "affirmative", "unique skill", "analysis") and rejects clips matching `RIMURU_NOISE_RE` (casual filler words like "gonna", "dude", "slime").
4. **Isolation + normalization** — Runs vocal separation, then pipes through `ffmpeg` with a highpass at 85 Hz, FFT denoising (`afftdn=nf=-25`), and loudness normalization to −16 LUFS at 32 kHz mono PCM.

Output: cleaned WAVs in `/opt/raphael-tts-dataset/pure_sage/` plus a `pure_sage_manifest.json` with transcripts and metadata.

### `curate-raphael-refs.yml` — Ansible Orchestration

The playbook ties everything together on `orin-nano`:

1. Installs system dependencies via apt.
2. Creates the directory tree (`raw/`, `isolated/`, `curated/`).
3. Streams WAV files from `pi4-worker-01` and a reference clip from `z170n` using `scp -3` (direct host-to-host transfer through the Ansible controller).
4. Creates the Python venv and installs ML dependencies.
5. Deploys `curate_refs.py` and executes it.
6. Prints the top 5 curated clips for operator review.

### `curate_wiki.py` — Knowledge Page Synthesis

A separate tool running on `agx-orin` that curates wiki pages. It:

- Loads a manifest of subjects, checks for pending Git file changes.
- Synthesizes Markdown content from Git diffs and RAG knowledge hits.
- Writes pages via a `wiki_write_run` API call.
- Supports actions: `pause`, `resume`, `prune` (deletes orphan pages), and `reorganize` (optimizes taxonomy).
- Uses a work lock (`_WORK_LOCK`) to prevent concurrent curation and yields automatically when the user is chatting.

---

## 3. How It Is Deployed and Wired Together

### Data Flow

```
pi4-worker-01:/opt/raphael-tts/dataset/wavs/*.wav ──┐
                                                     ├──scp -3──▶ orin-nano:/opt/raphael-tts-dataset/raw/
z170n:/opt/raphael-train/work/refs/raphael_ref_predator.wav ──┘
                                                     │
                                                     ▼
                                          curate_refs.py (pre-screen → isolate → STT)
                                                     │
                                                     ▼
                                    /opt/raphael-tts-dataset/curated/  (final clips)
```

### Key Ports and Endpoints

| Service | Host | Port | Protocol |
|---------|------|------|----------|
| STT (Whisper API) | `orin-nano` (localhost) | 8001 | HTTP multipart POST |
| SSH (scp -3 transfers) | `pi4-worker-01`, `z170n` | 22 | SSH |

### Deployment Mechanism

- **Ansible playbook** (`curate-raphael-refs.yml`) targets `orin-nano` with `become: true` for system-level tasks.
- The Python script is copied as a file (mode `0755`, owned by `maynard`) and executed via the venv's Python interpreter.
- The venv is created idempotently (`creates: .../bin/audio-separator` guard).
- No systemd units are involved—this is a batch/on-demand pipeline triggered by Ansible runs.

### Wiki Curation Integration

`curate_wiki.py` operates independently on `agx-orin`, maintaining state in a JSON file (`last_curated` timestamps, `pending_files` list). It watches Git repositories for changes, pulls RAG context, and publishes Markdown pages through the wiki API—complementing the audio pipeline by documenting the homelab's evolving configuration.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 13:57 UTC.*
