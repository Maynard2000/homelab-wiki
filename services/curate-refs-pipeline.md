# RAG Reference Curation Pipeline

## Overview

The RAG Reference Curation Pipeline is an automated audio-processing workflow that takes raw voice recordings, isolates clean vocal stems, scores and filters them by quality and content relevance, and produces curated datasets of reference clips suitable for TTS training and retrieval-augmented generation. It operates across multiple homelab nodes—pulling audio from `worker-01` and `z170n`, processing on `orin-nano`, and writing wiki pages via `agx-orin`.

---

## 1. What Is Installed and Configured

| Component | Location | Purpose |
|-----------|----------|---------|
| `curate_refs.py` | `/opt/raphael-tts-dataset/curate_refs.py` | Main curation: SNR scoring, vocal isolation, STT transcription |
| `filter_pure_sage.py` | `/opt/raphael-tts-dataset/` (via `homelab-iac/files/`) | Content filter selecting only "Great Sage" character lines |
| `curate-raphael-refs.yml` | `homelab-iac/playbooks/` | Ansible playbook orchestrating the full pipeline on `orin-nano` |
| `curate_wiki.py` | `lab-runner/tools/` | Wiki-side curation: synthesizes Markdown pages from Git diffs + RAG hits |
| Python venv | `/opt/raphael-tts-dataset/venv` | Isolated env: `numpy<2`, `onnxruntime`, `audio-separator[cpu]` |
| System packages | `orin-nano` (apt) | `ffmpeg`, `libsndfile1`, `python3-venv` |
| UVR-MDX-NET model | `UVR-MDX-NET-Inst_HQ_3.onnx` | ONNX model for vocal/instrument stem separation |
| STT endpoint | `127.0.0.1:8001` | Local Whisper-compatible speech-to-text API |
| Faster-Whisper | `small.en` model, CPU/int8 | Word-level transcription used by `filter_pure_sage.py` |

---

## 2. What Each Service/Component Does

### `curate_refs.py` — Quality-First Audio Curation

This script processes raw WAV files through a multi-stage funnel:

1. **Pre-screen by duration & SNR.** Every WAV in `/opt/raphael-tts-dataset/raw/` is analyzed using Python's `wave` module and NumPy. The script computes frame-level RMS energy, derives a noise floor (15th percentile) and speech level (85th percentile), then calculates SNR in dB. Clips must fall between 4.0–11.0 seconds and are ranked by a composite score (SNR minus a duration penalty centered on 6.5 s). Only the **top 25** clips advance.

2. **Vocal stem isolation.** The shortlisted clips are fed to `audio-separator` using the `UVR-MDX-NET-Inst_HQ_3.onnx` model, which separates vocals from instrumental/background noise. Only the vocal stem is kept; instrumental outputs are deleted.

3. **STT transcription.** Each isolated vocal clip is sent via multipart HTTP POST to the local STT endpoint at `127.0.0.1:8001/v1/audio/transcriptions`. The returned transcript text is used for downstream content filtering and quality validation.

4. **Output.** Curated clips land in `/opt/raphael-tts-dataset/curated/` with a manifest JSON containing duration, RMS, SNR, score, and transcript for each clip.

### `filter_pure_sage.py` — Character-Content Filter

This script applies a **semantic content gate** to ensure only in-character "Great Sage" dialogue lines are selected for TTS training:

- **Regex whitelist (`SAGE_START_RE`):** Matches lines beginning with canonical Great Sage phrases like "notice," "affirmative," "analysis," "unique skill," etc.
- **Regex blacklist (`RIMURU_NOISE_RE`):** Rejects clips containing casual/modern speech patterns ("gonna," "dude," "heck," "slime") that would break character consistency.
- **Faster-Whisper transcription:** Uses the `small.en` model locally (CPU, int8 quantized) with word-level timestamps and VAD filtering to produce accurate transcripts for regex matching.
- **Audio cleanup:** Matching clips undergo `ffmpeg` processing—highpass at 85 Hz, FFT denoise (`afftdn=nf=-25`), loudness normalization to −16 LUFS with −1.5 dBTP ceiling, resampled to 32 kHz mono PCM S16LE.
- **Output:** Clean clips written to `/opt/raphael-tts-dataset/pure_sage/` with a `pure_sage_manifest.json`.

### `curate_wiki.py` — Wiki Page Synthesis

This tool lives in `lab-runner/tools/` and runs on the lab-runner host. It:

- Discovers new subjects from Git commits and RAG knowledge hits.
- Synthesizes Markdown wiki pages with a Learning Corner / TLA glossary.
- Updates `home.md` with the new subject index.
- Triggers a RAG reindex (`wiki_manage_run(action="reindex")`) in a daemon thread after each curation.
- Manages state (cursor position, pending files, last error) to avoid duplicate work and support incremental curation.

### `curate-raphael-refs.yml` — Ansible Orchestration

The playbook automates the full pipeline on `orin-nano`:

1. Installs system dependencies (`ffmpeg`, `libsndfile1`, `python3-venv`).
2. Creates dataset directory structure (`raw/`, `isolated/`, `curated/`).
3. Streams WAV files from `worker-01` and reference clips from `z170n` via `scp -3` (direct host-to-host transfer through the control node).
4. Creates a Python venv and installs `numpy<2`, `onnxruntime`, and `audio-separator[cpu]`.
5. Deploys `curate_refs.py` and executes it.
6. Displays the top 5 curated clips via debug output.

---

## 3. How It Is Deployed and Wired Together

### Data Flow

```
worker-01 / z170n  ──scp -3──▶  orin-nano:/opt/raphael-tts-dataset/raw/
                                         │
                                         ▼
                                  curate_refs.py
                                  (SNR pre-screen → MDX isolation → STT)
                                         │
                                         ▼
                                  /opt/raphael-tts-dataset/curated/
                                         │
                                         ▼
                                  filter_pure_sage.py
                                  (regex gate → ffmpeg cleanup)
                                         │
                                         ▼
                                  /opt/raphael-tts-dataset/pure_sage/
```

### Key Ports & Endpoints

- **STT API:** `127.0.0.1:8001` on `orin-nano` — Whisper-compatible `/v1/audio/transcriptions` endpoint (multipart form-data, 30 s timeout).
- **No external network calls** — the pipeline is fully local to `orin-nano` once audio is staged.

### Deployment Mechanism

- **Ansible playbook** (`curate-raphael-refs.yml`) handles all provisioning and execution on `orin-nano`.
- **Python venv** at `/opt/raphael-tts-dataset/venv` isolates ML dependencies from system Python.
- **`scp -3`** enables direct host-to-host file transfer (worker-01 → orin-nano) routed through the Ansible control node without intermediate storage.
- **Wiki curation** (`curate_wiki.py`) runs independently on the lab-runner host, triggered by the Raphael agent when new commits or subjects are detected. It reindexes Qdrant after each page update.

### Recent Changes (from Git)

- **Incremental sync:** `sync_rag` now sends deleted document paths and includes OtterWiki, syncing Qdrant on

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 01:19 PM EST.*
