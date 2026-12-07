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

Output directories: `/opt/raphael-tts-dataset/raw` → `/opt/raphael-tts-dataset/isolated` → `/opt/raphael-tts-dataset/curated`.

### `filter_pure_sage.py` — Content-Aware Character Filter

This script applies a semantic filter to ensure only clips matching the "Great Sage" character voice are retained:

1. **Duration gate** — Discards clips outside 2.2–12.0 seconds.
2. **Word-level transcription** — Uses Faster-Whisper (`small.en`, CPU/int8) with VAD filtering and word timestamps.
3. **Regex matching** — `SAGE_START_RE` matches canonical Great Sage opening phrases (e.g., "Notice", "Answer", "Confirmed", "Unique skill"). `RIMURU_NOISE_RE` rejects clips containing casual/human speech patterns ("gonna", "dude", "slime", etc.).
4. **Vocal isolation + cleanup** — Runs the same UVR-MDX-NET model, then applies `ffmpeg` with a highpass at 85 Hz, FFT denoising (`afftdn=nf=-25`), loudness normalization (`loudnorm=I=-16:TP=-1.5:LRA=7`), resampling to 32 kHz mono PCM S16LE.
5. **Manifest output** — Writes `pure_sage_manifest.json` with file paths, durations, and transcripts.

### `curate_wiki.py` — Wiki Page Synthesis

Runs on `agx-orin` and synthesizes Markdown wiki pages from Git commit diffs and RAG knowledge hits. It acquires a work lock, calls `synthesize_subject()`, appends a timestamped footer, and publishes via `wiki_write_run()`. Supports pause/resume/prune/reorganize actions for background maintenance.

---

## 3. How It Is Deployed and Wired Together

### Ansible Playbook: `curate-raphael-refs.yml`

The playbook targets `orin-nano` and executes in sequence:

| Step | Task | Mechanism |
|------|------|-----------|
| 1 | Install system deps | `apt`: `ffmpeg`, `libsndfile1`, `python3-venv` |
| 2 | Create directory tree | `file` module: `raw/`, `isolated/`, `curated/` under `/opt/raphael-tts-dataset/` |
| 3 | Stream WAVs from `pi4-worker-01` | `scp -3` (third-party copy) from `pi4-worker-01:/opt/raphael-tts/dataset/wavs/*.wav` → `orin-nano:/opt/raphael-tts-dataset/raw/` |
| 4 | Stream reference clip from `z170n` | `scp -3` from `z170n:/opt/raphael-train/work/refs/raphael_ref_predator.wav` → same raw dir (non-fatal with `\|\| true`) |
| 5 | Create Python venv | `python3 -m venv` + `pip install "numpy<2" onnxruntime "audio-separator[cpu]"` (idempotent via `creates:` guard) |
| 6 | Deploy curation script | `copy` module pushes `curate_refs.py` to `/opt/raphael-tts-dataset/curate_refs.py`, mode `0755`, owner `maynard` |
| 7 | Run pipeline | `command`: executes `{{ curator_venv }}/bin/python3 curate_refs.py`, registers stdout |
| 8 | Display results | `debug` module prints top 5 curated clips from `curate_out.stdout_lines` |

### Data Flow Diagram

```
pi4-worker-01 ──scp -3──► orin-nano:/opt/raphael-tts-dataset/raw/
z170n ──────────scp -3──►        │
                                 ▼
                    curate_refs.py (SNR pre-screen → top 25)
                                 │
                                 ▼
                    UVR-MDX-NET vocal isolation → /isolated/
                                 │
                                 ▼
                    STT @ 127.0.0.1:8001 (transcription)
                                 │
                                 ▼
                    /opt/raphael-tts-dataset/curated/
```

### Key Ports and Endpoints

| Endpoint | Port | Protocol | Role |
|----------|------|----------|------|
| STT service | `8001` | HTTP multipart POST | Whisper-compatible transcription API |
| SSH (scp -3) | `22` | SSH | Third-party file transfer between nodes |

### Network Topology Notes

- All `scp -3` transfers are delegated to `localhost` (the Ansible control node), which acts as a relay between `pi4-worker-01`/`z170n` and `orin-nano` using batch-mode SSH with host key checking disabled.
- The STT service listens on loopback (`127.0.0.1:8001`) on `orin-nano`—it is not exposed externally.
- The venv is created under the `maynard` user (no `become: true` for pip/venv tasks), ensuring file ownership is correct for subsequent script execution.

### Wiki Curation Path (`curate_wiki.py`)

This runs independently on `agx-orin`. It reads a manifest of subjects, matches pending Git file changes against watched paths, synthesizes Markdown content, and publishes pages via the wiki API. State is persisted to track `last_curated` timestamps and pending files. The worker yields automatically when interactive chat resumes.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 09:10 PM EST.*
