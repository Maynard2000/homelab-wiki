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

This script processes raw WAV files through a multi-stage quality funnel:

1. **Pre-screening** — Reads every WAV in `/opt/raphael-tts-dataset/raw/`, computes duration, RMS energy, and frame-level SNR (signal-to-noise ratio in dB). Clips shorter than 3.5 s or outside the 4–11 s window are discarded. A scoring formula penalizes duration deviation from the 6.5 s sweet spot (`dur_penalty = |dur − 6.5| × 1.2`). The top 25 clips by score are shortlisted.

2. **Vocal stem isolation** — The shortlisted clips are fed through the `audio-separator` library using the `UVR-MDX-NET-Inst_HQ_3.onnx` model. This splits each clip into vocal and instrumental stems; only the vocal stem is kept.

3. **STT transcription** — Each isolated vocal clip is sent via multipart HTTP POST to the local Whisper-compatible endpoint at `127.0.0.1:8001/v1/audio/transcriptions`. The returned text is used for content validation and manifest generation.

4. **Output** — Curated clips and a JSON manifest are written to `/opt/raphael-tts-dataset/curated/`.

### `filter_pure_sage.py` — Character-Aware Content Filter

This script adds a semantic layer on top of the raw audio. It uses **Faster-Whisper** (`small.en`, CPU int8) with word-level timestamps and VAD filtering to transcribe every raw WAV. Two regex gates then decide whether a clip qualifies:

- **`SAGE_START_RE`** — The transcript must begin with a "Great Sage" announcement phrase (e.g., *"notice"*, *"answer"*, *"confirmed"*, *"unique skill"*, *"announcement"*).
- **`RIMURU_NOISE_RE`** — The transcript must **not** contain casual/human speech markers (*"gonna"*, *"dude"*, *"slime"*, *"heck"*), which would indicate Rimuru's voice rather than the Great Sage system voice.

Qualifying clips undergo the same MDX vocal isolation, then are post-processed with `ffmpeg`:
- High-pass filter at 85 Hz (removes rumble)
- FFT denoise (`afftdn=nf=-25`)
- Loudness normalization to −16 LUFS, true-peak −1.5 dB
- Resampled to 32 kHz mono PCM S16LE

Results are written to `/opt/raphael-tts-dataset/pure_sage/` with a `pure_sage_manifest.json`.

### `curate_wiki.py` — Wiki-Side Curation

Lives in `lab-runner/tools/` and synthesizes Markdown wiki pages by combining Git commit diffs with RAG knowledge hits. It is invoked by the harness during multi-pass reasoning cycles (visible in the audit transcript: seven passes on `qwen2.5-coder-14b` via `z170n`).

---

## 3. How It Is Deployed and Wired Together

### Ansible Playbook: `curate-raphael-refs.yml`

The playbook targets `orin-nano` and executes these stages in order:

1. **System deps** — Installs `ffmpeg`, `libsndfile1`, `python3-venv` via apt.
2. **Directory scaffold** — Creates `raw/`, `isolated/`, `curated/` under `/opt/raphael-tts-dataset/`, owned by `maynard`.
3. **Audio ingestion** — Uses `scp -3` (direct node-to-node transfer, not routed through localhost) to pull WAV files from two sources:
   - `pi4-worker-01` → `/opt/raphael-tts/dataset/wavs/*.wav`
   - `z170n` → `/opt/raphael-train/work/refs/raphael_ref_predator.wav` (optional, `|| true`)
4. **Venv setup** — Creates `/opt/raphael-tts-dataset/venv` and installs `numpy<2`, `onnxruntime`, `audio-separator[cpu]`.
5. **Script deploy** — Copies `curate_refs.py` from `homelab-iac/files/` to the dataset root.
6. **Execution** — Runs the curation script and prints the top 5 curated clips.

### Data Flow

```
pi4-worker-01 ──scp -3──► orin-nano:/raw/
z170n ──────────scp -3──► orin-nano:/raw/
                              │
                    curate_refs.py (SNR pre-screen)
                              │
                    MDX vocal isolation → /isolated/
                              │
                    STT @ 127.0.0.1:8001
                              │
                    /curated/ + manifest.json
```

### Key Ports and Endpoints

- **STT API**: `127.0.0.1:8001` on `orin-nano` — Whisper-compatible `/v1/audio/transcriptions` endpoint
- **Embedding service** (semantic RAG): `z170n` (`192.168.1.103`) — serves embedding models via `llama-server` for wiki search, separate from the audio pipeline but part of the broader RAG infrastructure
- **Wiki indexing**: Git post-commit hook in `/opt/otterwiki/app-data/repository` triggers re-indexing on `agx-orin` whenever pages are edited

### Recent Changes

Recent commits have focused on the orchestrator and harness layers rather than the audio pipeline itself: a 4-zone KV cache architecture with thread lifecycle management, a 2-retry cap on consecutive tool parse/lint errors, and defensive JSON/Markdown parsing with error recovery in `_wiki_guard`. The audio curation scripts remain stable

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 03:24 PM EST.*
