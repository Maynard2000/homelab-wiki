# RAG Reference Curation Pipeline

## Overview

The RAG Reference Curation Pipeline is an automated audio-processing workflow that takes raw voice recordings, isolates clean vocal stems, scores and filters them by quality and content relevance, and produces curated datasets of reference clips suitable for TTS training and retrieval-augmented generation. It operates across multiple homelab nodes—pulling audio from `worker-01` and `z170n`, processing on `orin-nano`, and writing wiki pages via `agx-orin`.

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

This script processes raw WAV files through a multi-stage quality funnel:

1. **Pre-screening by duration & SNR** — Every WAV in `/opt/raphael-tts-dataset/raw/` is analyzed using Python's `wave` module and NumPy. The script computes frame-level RMS energy, derives a noise floor (15th percentile) and speech level (85th percentile), then calculates SNR in dB. Clips must be 4–11 seconds long. A duration penalty is applied if the clip deviates from the ideal ~6.5 s target.

2. **Shortlisting** — The top 25 clips by composite score advance to the next stage.

3. **Vocal stem isolation** — The `audio-separator` library loads the UVR-MDX-NET-Inst_HQ_3 ONNX model to split each clip into vocal and instrumental stems. Only the vocal stem is kept; instrumental stems are discarded.

4. **STT transcription** — Each isolated vocal clip is sent via multipart HTTP POST to the local STT endpoint at `127.0.0.1:8001/v1/audio/transcriptions`. The returned transcript text is used for downstream content filtering.

5. **Output** — Curated clips land in `/opt/raphael-tts-dataset/curated/` with a JSON manifest containing duration, RMS, SNR, score, and transcript for each clip.

### `filter_pure_sage.py` — Character-Aware Content Filter

This script adds a semantic layer on top of the quality pipeline:

- **Transcription with word timestamps** — Uses `faster-whisper` (`small.en`, CPU, int8 quantization) with VAD filtering to produce word-level timestamps.
- **Regex matching** — A `SAGE_START_RE` pattern matches clips that begin with Great Sage signature phrases ("notice", "answer confirmed", "unique skill", etc.). A `RIMURU_NOISE_RE` pattern rejects clips containing casual/human dialogue markers ("gonna", "dude", "slime", etc.).
- **Audio cleanup** — Matched clips undergo `ffmpeg` processing: highpass at 85 Hz, FFT denoise (`afftdn=nf=-25`), loudness normalization to −16 LUFS with −1.5 dBTP ceiling, resampled to 32 kHz mono PCM S16LE.
- **Output** — Clean clips are written to `/opt/raphael-tts-dataset/pure_sage/` with a `pure_sage_manifest.json`.

### `curate_wiki.py` — Wiki Page Synthesis

This tool runs on the lab-runner side and synthesizes wiki Markdown pages by combining:

- Newest Git commits (diffs, commit messages)
- RAG knowledge hits (semantic search over indexed documentation)
- A mandatory Learning Corner / TLA glossary section

It maintains state (`cursor`, `pending_files`, `last_error`), updates `home.md` with subject links, and triggers a RAG reindex via `wiki_manage_run(action="reindex")` in a daemon thread after each successful curation.

### `curate-raphael-refs.yml` — Ansible Orchestration

The playbook automates end-to-end deployment on `orin-nano`:

1. Installs system dependencies (`ffmpeg`, `libsndfile1`, `python3-venv`)
2. Creates dataset directory structure (`raw/`, `isolated/`, `curated/`)
3. Streams WAV files from `worker-01` and `z170n` via `scp -3` (three-way copy through the control node)
4. Creates a Python venv and installs `numpy<2`, `onnxruntime`, `audio-separator[cpu]`
5. Deploys `curate_refs.py` and executes it
6. Displays the top 5 curated clips

---

## 3. How It Is Deployed and Wired Together

### Data Flow

```
worker-01 ──scp -3──▶ orin-nano:/opt/raphael-tts-dataset/raw/
z170n ──────scp -3──▶ orin-nano:/opt/raphael-tts-dataset/raw/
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
                              │
                              ▼
                     filter_pure_sage.py (content filter)
                              │
                              ▼
                     /opt/raphael-tts-dataset/pure_sage/
```

### Key Ports & Endpoints

- **STT API**: `127.0.0.1:8001` on `orin-nano` — Whisper-compatible `/v1/audio/transcriptions` endpoint, 30-second timeout
- **SCP transfers**: Standard SSH (port 22) between control node ↔ `worker-01` ↔ `z170n` ↔ `orin-nano`

### Deployment Mechanism

- **Ansible playbook** (`curate-raphael-refs.yml`) handles all provisioning on `orin-nano`
- Scripts are deployed via `ansible.builtin.copy` from `homelab-iac/files/`
- The venv is created idempotently (guarded by `creates:` check)
- `curate_wiki.py` runs as a lab-runner tool, invoked by the agent when wiki curation is requested

### Recent Changes

- **Incremental sync**: `sync_rag` now sends deleted document paths, ensuring stale entries are purged from the vector store
- **OtterWiki inclusion**: `sync_rag` and Qdrant sync now cover OtterWiki content on every commit
- **Harness refactor

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 02:02 AM EST.*
