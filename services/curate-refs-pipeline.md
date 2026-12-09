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

1. **Pre-screening** — Reads every WAV in `/opt/raphael-tts-dataset/raw/`, computes duration, RMS energy, and a frame-based SNR estimate (15th-percentile noise floor vs. 85th-percentile speech level). Clips outside 4–11 seconds are discarded. A duration penalty is applied (targeting ~6.5 s ideal clips), and the top 25 scoring clips are shortlisted.

2. **Vocal stem isolation** — The shortlisted clips are fed to `audio-separator` using the `UVR-MDX-NET-Inst_HQ_3.onnx` model, which splits each file into vocal and instrumental stems. Only the vocal stem is retained; instrumental outputs are deleted.

3. **STT transcription** — Each isolated vocal clip is POSTed as multipart form data to the local Whisper-compatible endpoint at `127.0.0.1:8001/v1/audio/transcriptions`. The returned text is stored alongside quality metadata.

4. **Output** — Final candidates are written to `/opt/raphael-tts-dataset/curated/` with a manifest JSON containing duration, RMS, SNR, score, and transcript for each clip.

### `filter_pure_sage.py` — Character-Aware Content Filter

This script applies a semantic gate to ensure only in-character "Great Sage" dialogue lines are curated:

- **Transcription** — Uses `faster-whisper` (`small.en`, CPU/int8) with word-level timestamps and VAD filtering to transcribe each raw WAV.
- **Regex gating** — A positive match (`SAGE_START_RE`) requires the transcript to begin with a known Great Sage phrase (e.g., "Notice," "Answer," "Confirmed," "Analysis"). A negative match (`RIMURU_NOISE_RE`) rejects clips containing casual/Rimuru-era language ("gonna," "dude," "awesome," "slime").
- **Duration filter** — Clips must be 2.2–12.0 seconds.
- **Post-processing** — Matching clips undergo the same UVR-MDX-NET vocal isolation, then are normalized via `ffmpeg` with a highpass at 85 Hz, FFT denoising (`afftdn=nf=-25`), and loudness normalization (`loudnorm=I=-16:TP=-1.5:LRA=7`) to 32 kHz mono PCM S16LE.
- **Output** — Clean files land in `/opt/raphael-tts-dataset/pure_sage/` with a `pure_sage_manifest.json`.

### `curate-raphael-refs.yml` — Ansible Orchestration

The playbook automates end-to-end deployment and execution on `orin-nano`:

1. Installs system dependencies (`ffmpeg`, `libsndfile1`, `python3-venv`).
2. Creates dataset directory structure (`raw/`, `isolated/`, `curated/`).
3. Streams WAV files from `pi4-worker-01` and the Predator reference clip from `z170n` via `scp -3` (direct node-to-node transfer).
4. Creates the Python venv and installs `numpy<2`, `onnxruntime`, and `audio-separator[cpu]`.
5. Deploys `curate_refs.py` and executes it, printing the top 5 curated clips.

---

## 3. How It Is Wired Together

### Data Flow

```
pi4-worker-01 ──scp -3──▶ orin-nano:/opt/raphael-tts-dataset/raw/
z170n ──────────scp -3──▶ orin-nano:/opt/raphael-tts-dataset/raw/
                                    │
                                    ▼
                          curate_refs.py (SNR pre-screen → top 25)
                                    │
                                    ▼
                          UVR-MDX-NET vocal isolation → isolated/
                                    │
                                    ▼
                          STT @ 127.0.0.1:8001 → transcript + metadata
                                    │
                                    ▼
                          curated/ (manifest.json + WAV files)
```

### Key Ports and Endpoints

- **STT API** — `127.0.0.1:8001` on `orin-nano` (Whisper-compatible `/v1/audio/transcriptions`)
- **SCP transfers** — Standard SSH (port 22) between `pi4-worker-01`, `z170n`, and `orin-nano`

### Deployment Method

Everything is codified in `homelab-iac`. The Ansible playbook (`curate-raphael-refs.yml`) handles provisioning, file deployment, and execution. The Python scripts are stored in `homelab-iac/files/` and copied to the target node at deploy time. The venv is created idempotently (guarded by a `creates:` check on the `audio-separator` binary).

### Wiki Integration

`curate_wiki.py` (in `lab-runner/tools/`) operates on the wiki side, synthesizing Markdown documentation pages from Git diffs and RAG search hits. It is invoked by the harness during wiki audit passes and writes via `wiki_write` to the OtterWiki repository.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 12:17 PM EST.*
