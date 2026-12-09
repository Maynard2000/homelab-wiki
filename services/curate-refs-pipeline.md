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

1. **Pre-screening** — Reads every WAV in `/opt/raphael-tts-dataset/raw/`, computes duration, RMS energy, and a frame-based SNR estimate (15th-percentile noise floor vs. 85th-percentile speech level). Clips outside 4–11 seconds are discarded immediately.
2. **Ranking & shortlisting** — Remaining clips are scored (`snr_db − duration_penalty`) and the top 25 are shortlisted for expensive GPU/CPU-intensive processing.
3. **Vocal stem isolation** — The `audio-separator` library loads `UVR-MDX-NET-Inst_HQ_3.onnx` and separates each shortlisted clip into vocal and instrumental stems. Only the vocal stem is kept; instrumental stems are deleted.
4. **STT transcription** — Each isolated vocal clip is POSTed as multipart form-data to the local Whisper API at `127.0.0.1:8001/v1/audio/transcriptions`. The returned transcript text is stored alongside metadata.
5. **Output** — Final candidates are written to `/opt/raphael-tts-dataset/curated/` with a JSON manifest.

### `filter_pure_sage.py` — Character-Aware Content Filter

This script adds a semantic layer on top of raw audio:

- **Transcription** — Uses `faster-whisper` (`small.en`, CPU int8) with word-level timestamps and VAD filtering to transcribe each raw WAV.
- **Regex gating** — Two compiled regexes enforce character identity:
  - `SAGE_START_RE` — matches canonical Great Sage opening words (e.g., "Notice", "Answer", "Confirmed", "Analysis").
  - `RIMURU_NOISE_RE` — rejects clips containing Rimuru-voice filler words ("dude", "gonna", "awesome", etc.).
- **Stem isolation & normalization** — Matching clips go through the same MDX vocal separation, then are post-processed with `ffmpeg`:
  - Highpass at 85 Hz, FFT denoise (`nf=-25`), loudness normalization (`I=-16 LUFS`, `TP=-1.5 dBTP`, `LRA=7`).
  - Output: 32 kHz mono PCM S16LE WAV files in `/opt/raphael-tts-dataset/pure_sage/`.
- **Manifest** — Writes `pure_sage_manifest.json` with file paths, durations, and transcripts.

### `curate_wiki.py` — Wiki Page Synthesis

Lives in `lab-runner/tools/`. Synthesizes structured Markdown wiki pages by combining Git commit diffs with RAG knowledge hits. Invoked by the harness during multi-pass curation threads (visible in the audit transcript: passes 1–7 on `qwen2.5-coder-14b` via `z170n`).

---

## 3. How It Is Deployed and Wired Together

### Ansible Playbook: `curate-raphael-refs.yml`

The playbook targets `orin-nano` and executes these stages in order:

| Stage | Action |
|-------|--------|
| Dependencies | `apt install ffmpeg libsndfile1 python3-venv` |
| Directories | Creates `raw/`, `isolated/`, `curated/` under `/opt/raphael-tts-dataset/` |
| Audio ingest | `scp -3` from `pi4-worker-01` and `z170n` to `orin-nano` |
| Venv setup | `python3 -m venv` + `pip install numpy<2 onnxruntime audio-separator[cpu]` |
| Script deploy | Copies `curate_refs.py` from `homelab-iac/files/` |
| Execution | Runs the curation script and displays top-5 results |

### Data Flow

```
pi4-worker-01 ──scp -3──► orin-nano:/opt/raphael-tts-dataset/raw/
z170n ──────────scp -3──► orin-nano:/opt/raphael-tts-dataset/raw/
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

### Key Ports & Endpoints

- **STT API** — `127.0.0.1:8001` on `orin-nano` (Whisper-compatible, multipart `/v1/audio/transcriptions`).
- **SCP transfers** — Standard SSH (port 22) between control node, `pi4-worker-01`, `z170n`, and `orin-nano`.

### Wiki Integration

The curated output feeds into the wiki pipeline via `curate_wiki.py`, which the harness invokes during multi-pass threads. The harness caps consecutive tool parse/lint errors at 2 retries (commit `44e802c`), and the orchestrator uses a 4-zone KV cache architecture with context-aware tool gating (commit `350d283`) to manage long curation sessions without context overflow.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 06:05 AM EST.*
