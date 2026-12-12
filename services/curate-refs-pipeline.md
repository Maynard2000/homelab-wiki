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

1. **Pre-screen by duration & SNR.** Every WAV in `/opt/raphael-tts-dataset/raw/` is analyzed with `analyze_wav()`, which computes RMS energy, a 50 ms frame-level noise floor (15th percentile), speech level (85th percentile), and derives an SNR in dB. Clips shorter than 3.5 s or outside the 4–11 s window are discarded. A duration penalty penalizes clips far from the 6.5 s sweet spot.

2. **Shortlist top 25.** Clips are ranked by composite score (SNR minus duration penalty) and the top 25 advance.

3. **Vocal stem isolation.** The `audio-separator` library loads the `UVR-MDX-NET-Inst_HQ_3.onnx` model and separates each shortlisted clip into vocal and instrumental stems. Only the vocal stem is kept; instrumental stems are deleted.

4. **STT transcription.** Each isolated vocal WAV is sent via multipart HTTP POST to the local STT endpoint at `127.0.0.1:8001/v1/audio/transcriptions`. The returned text is stored alongside metadata.

5. **Output.** Curated clips land in `/opt/raphael-tts-dataset/curated/` with a manifest.

### `filter_pure_sage.py` — Character Content Filter

This script adds a semantic layer on top of the raw audio:

- **Transcription with word timestamps.** Uses `faster-whisper` (`small.en`, CPU, int8 quantization) with VAD filtering to produce word-level timestamps.
- **Regex matching.** Two regexes gate selection:
  - `SAGE_START_RE` — matches lines beginning with canonical Great Sage phrases ("notice", "answer", "confirmed", "analysis", etc.).
  - `RIMURU_NOISE_RE` — rejects clips containing casual/human speech markers ("gonna", "dude", "slime", etc.).
- **Vocal isolation + normalization.** Matched clips go through the same MDX stem separation, then `ffmpeg` applies a highpass at 85 Hz, FFT denoise (`afftdn=nf=-25`), and loudness normalization (`loudnorm=I=-16:TP=-1.5:LRA=7`) to produce mono 32 kHz PCM output.
- **Manifest.** Results are written to `pure_sage_manifest.json` in `/opt/raphael-tts-dataset/pure_sage/`.

### `curate_wiki.py` — Wiki Page Synthesis

This tool lives in `lab-runner/tools/` and runs on the lab-runner node. It:

- Discovers new subjects from recent Git commits and RAG knowledge hits.
- Synthesizes Markdown wiki pages with a Learning Corner / TLA glossary.
- Updates `home.md` with the new subject index.
- Triggers a RAG reindex (`wiki_manage_run(action="reindex")`) in a daemon thread after each successful curation.
- Maintains state (cursor, pending files, last error) in a persistent state file so it can resume after failures.

### `curate-raphael-refs.yml` — Ansible Orchestration

The playbook ties everything together on `orin-nano`:

1. Installs system dependencies (`ffmpeg`, `libsndfile1`, `python3-venv`).
2. Creates dataset directory structure (`raw/`, `isolated/`, `curated/`).
3. Streams WAV files from `worker-01` and `z170n` to `orin-nano` via `scp -3` (three-way copy through the control node).
4. Creates the Python venv and installs `numpy<2`, `onnxruntime`, and `audio-separator[cpu]`.
5. Deploys `curate_refs.py` and executes it.
6. Prints the top 5 curated clips for operator review.

---

## 3. How It Is Deployed and Wired Together

### Data Flow

```
worker-01 / z170n  ──scp -3──▶  orin-nano:/opt/raphael-tts-dataset/raw/
                                         │
                                         ▼
                                  curate_refs.py
                                  (SNR pre-screen → MDX isolate → STT)
                                         │
                                         ▼
                                  /opt/raphael-tts-dataset/curated/
                                         │
                                         ▼
                                  TTS training / RAG indexing
```

### Key Ports & Endpoints

- **STT API:** `127.0.0.1:8001` on `orin-nano` — a local Whisper-compatible server accepting `POST /v1/audio/transcriptions` with multipart WAV uploads.
- **No external network calls.** The entire pipeline runs locally on `orin-nano` after files are streamed in.

### Deployment Mechanism

- **Ansible playbook** (`curate-raphael-refs.yml`) handles all provisioning and execution on `orin-nano`. It is idempotent: the venv creation uses a `creates:` guard, and directories use `state: directory`.
- **Python scripts** are deployed via `ansible.builtin.copy` from `homelab-iac/files/` to the dataset root.
- **Wiki curation** (`curate_wiki.py`) runs independently on the lab-runner node, triggered by the Raphael agent when wiki curation is requested. It reads Git history and RAG hits, then writes pages and reindexes.

### Node Roles

| Node | Role in Pipeline |
|------|-----------------|
| `worker-01` | Source of raw WAV recordings |
| `z170n` | Source of additional reference clips |
| `orin-nano` | Primary processing node (SNR scoring, MDX isolation, STT, normalization) |
| `agx-orin` |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 03:50 PM EST.*
