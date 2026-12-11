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

1. **Pre-screening by SNR & duration.** Every WAV in `/opt/raphael-tts-dataset/raw/` is analyzed using Python's `wave` module and NumPy. The script computes frame-level RMS energy, derives a noise floor (15th percentile) and speech level (85th percentile), then calculates SNR in dB. Clips must be 4–11 seconds long and are scored as `snr_db − duration_penalty`. The top 25 clips advance.

2. **Vocal stem isolation.** The shortlisted clips are fed to `audio-separator` using the `UVR-MDX-NET-Inst_HQ_3.onnx` model, which separates vocals from instrumental/background noise. Only the vocal stem is kept; instrumental outputs are deleted.

3. **STT transcription.** Each isolated vocal clip is sent via multipart HTTP POST to the local STT endpoint at `127.0.0.1:8001/v1/audio/transcriptions`. The returned transcript text is stored alongside the clip metadata for downstream filtering.

### `filter_pure_sage.py` — Content-Aware Character Filter

This script applies semantic filtering to ensure only "Great Sage"–style dialogue is retained for TTS reference:

- **Regex gate.** A `SAGE_START_RE` pattern matches clips that begin with canonical Great Sage phrases ("notice", "answer", "confirmed", "analysis", etc.). A `RIMURU_NOISE_RE` pattern rejects clips containing casual/human language ("gonna", "dude", "slime", etc.).
- **Faster-Whisper transcription.** Uses the `small.en` model on CPU with int8 quantization and VAD filtering to produce word-level timestamps.
- **Audio cleanup.** Matched clips undergo `ffmpeg` processing: highpass at 85 Hz, FFT denoise (`afftdn=nf=-25`), loudness normalization to −16 LUFS with true-peak at −1.5 dB, resampled to 32 kHz mono PCM s16le.
- **Manifest output.** Results are written to `pure_sage_manifest.json` with file paths, durations, and transcripts.

### `curate-raphael-refs.yml` — Ansible Orchestration

The playbook automates end-to-end deployment on `orin-nano`:

1. Installs system dependencies (`ffmpeg`, `libsndfile1`, `python3-venv`).
2. Creates dataset directory structure (`raw/`, `isolated/`, `curated/`).
3. Streams WAV files from `worker-01` and `z170n` via `scp -3` (three-way copy through the control node).
4. Creates a Python venv and installs `numpy<2`, `onnxruntime`, and `audio-separator[cpu]`.
5. Deploys `curate_refs.py` and executes it.
6. Displays the top 5 curated clips.

### `curate_wiki.py` — Wiki Page Synthesis

This tool lives in `lab-runner/tools/` and bridges Git history with RAG knowledge. When invoked (e.g., via `curate_wiki` with `{"action": "curate"}`), it:

- Runs subject discovery from recent Git commits.
- Synthesizes Markdown wiki pages incorporating a Learning Corner / TLA glossary.
- Updates `home.md` with new subjects.
- Triggers a RAG reindex in a background thread.
- Tracks state (cursor, pending files, errors) to avoid duplicate curation.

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
                                  (regex gate → Faster-Whisper → ffmpeg cleanup)
                                         │
                                         ▼
                                  /opt/raphael-tts-dataset/pure_sage/
                                  + pure_sage_manifest.json
```

### Ports & Endpoints

- **STT API:** `127.0.0.1:8001` on `orin-nano` — Whisper-compatible `/v1/audio/transcriptions` endpoint.
- **No external ports exposed.** All processing is local to `orin-nano`; file transfer uses SSH (`scp -3`).

### Deployment Mechanism

- **Ansible playbook** (`curate-raphael-refs.yml`) handles full provisioning via `homelab-iac`.
- **Scripts** are deployed from `homelab-iac/files/` to `/opt/raphael-tts-dataset/` with mode `0755`.
- **Python venv** is created idempotently (guarded by `creates:` check on `audio-separator` binary).
- **Wiki curation** (`curate_wiki.py`) runs on `agx-orin` as part of the lab-runner tool suite, triggered by the agent or manually.

### Key Dependencies

- `numpy<2` is pinned to avoid breaking `audio-separator` compatibility.
- `onnxruntime` provides CPU inference for the MDX separation model.
- `ffmpeg` handles audio format conversion, filtering, and normalization.
- The STT endpoint must be running on `orin-nano:8001` before `curate_refs.py` executes.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| RAG | Retrieval-Augmented Generation |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 05:47 AM EST.*
