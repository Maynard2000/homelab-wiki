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

- **Pre-screening:** Reads every WAV in `/opt/raphael-tts-dataset/raw/`, computes duration, RMS energy, and frame-level SNR (15th vs 85th percentile). Clips must be 4–11 seconds long. A duration penalty is applied for clips far from the 6.5-second sweet spot.
- **Shortlisting:** The top 25 clips by composite score advance to vocal isolation.
- **Vocal stem separation:** Uses `audio-separator` with the `UVR-MDX-NET-Inst_HQ_3.onnx` model to split each clip into vocal and instrumental stems. Only the vocal stem is kept; instrumental files are deleted.
- **STT transcription:** Sends each isolated vocal WAV to the local Whisper API at `127.0.0.1:8001` via multipart HTTP POST (`/v1/audio/transcriptions`). The transcript is stored alongside quality metadata.
- **Output:** Curated clips land in `/opt/raphael-tts-dataset/curated/` with a manifest.

### `filter_pure_sage.py` — Character-Aware Content Filter

This script adds a semantic layer on top of raw audio:

- **Transcription:** Uses Faster-Whisper (`small.en`, CPU/int8) with word-level timestamps and VAD filtering to transcribe each raw WAV.
- **Regex gating:** A `SAGE_START_RE` pattern matches only lines beginning with Great Sage dialogue markers (e.g., "notice", "confirmed", "analysis"). A `RIMURU_NOISE_RE` pattern rejects clips containing casual/human-sounding filler ("gonna", "dude", "slime").
- **Duration filter:** Clips must be 2.2–12.0 seconds.
- **Post-processing:** Matching clips undergo vocal isolation (same MDX model), then `ffmpeg` applies highpass at 85 Hz, FFT denoise (`afftdn=nf=-25`), loudness normalization (`loudnorm=I=-16:TP=-1.5:LRA=7`), and resamples to 32 kHz mono PCM S16LE.
- **Output:** Clean clips written to `/opt/raphael-tts-dataset/pure_sage/` with a `pure_sage_manifest.json`.

### `curate-raphael-refs.yml` — Ansible Orchestration

The playbook automates the full pipeline end-to-end on `orin-nano`:

1. Installs system dependencies (`ffmpeg`, `libsndfile1`, `python3-venv`).
2. Creates dataset directory tree (`raw/`, `isolated/`, `curated/`).
3. Streams WAV files from `pi4-worker-01` and `z170n` via `scp -3` (direct node-to-node transfer, not through the control host).
4. Creates a Python venv and installs `numpy<2`, `onnxruntime`, `audio-separator[cpu]`.
5. Deploys `curate_refs.py` and executes it.
6. Prints the top 5 curated clips for operator review.

---

## 3. How It Is Deployed and Wired Together

### Data Flow

```
pi4-worker-01 ──scp -3──▶ orin-nano:/opt/raphael-tts-dataset/raw/
z170n ──────────scp -3──▶ orin-nano:/opt/raphael-tts-dataset/raw/
                                    │
                                    ▼
                          curate_refs.py (pre-screen + isolate + STT)
                                    │
                                    ▼
                    /opt/raphael-tts-dataset/curated/
                                    │
                                    ▼
                        filter_pure_sage.py (content filter + normalize)
                                    │
                                    ▼
                    /opt/raphael-tts-dataset/pure_sage/
```

### Key Ports and Endpoints

- **STT API:** `127.0.0.1:8001` on `orin-nano` — Whisper-compatible `/v1/audio/transcriptions` endpoint. `curate_refs.py` POSTs WAV bytes as multipart form-data with a 30-second timeout.
- **SSH (port 22):** Used for `scp -3` transfers between `pi4-worker-01`, `z170n`, and `orin-nano`. BatchMode and StrictHostKeyChecking disabled for automation.

### Deployment Method

- **Ansible playbook** (`curate-raphael-refs.yml`) in `homelab-iac/playbooks/` targets `hosts: orin-nano` with `become: true`.
- **File deployment:** `curate_refs.py` is copied from `homelab-iac/files/` to `/opt/raphael-tts-dataset/` with mode `0755`, owned by `maynard`.
- **Idempotency:** The venv creation task uses `creates:` guard to skip if already provisioned. Directory tasks are idempotent via `ansible.builtin.file`.
- **Execution:** The curation script runs as user `maynard` (not root) via `become: false` on the command task.

### Wiki Integration

The `curate_wiki.py` tool in `lab-runner/tools/` sits downstream of the audio pipeline. It synthesizes Markdown documentation pages by combining Git diffs with RAG search hits, then writes them to the OtterWiki repository. The semantic vector RAG service (embedding on `z170n` at `192.168.1.103`) indexes wiki pages via a Git post-commit hook in `/opt/otterwiki/app-data/repository`, enabling concept-based retrieval without keyword matching.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 10:18 PM EST.*
