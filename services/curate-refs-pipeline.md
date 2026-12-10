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

1. **Pre-screening** — Scans all WAVs in `/opt/raphael-tts-dataset/raw/`, computes duration and SNR (signal-to-noise ratio) using frame-level RMS analysis. Clips must be 4–11 seconds long. The top 25 scorers advance.
2. **Vocal stem isolation** — Runs `audio-separator` with the `UVR-MDX-NET-Inst_HQ_3.onnx` model to split each shortlisted clip into vocal and instrumental stems. Only the vocal stem is kept.
3. **STT transcription** — Sends each isolated vocal WAV to the local Whisper API at `127.0.0.1:8001` via multipart HTTP POST (`/v1/audio/transcriptions`). Returns the transcript text.
4. **Output** — Writes curated clips and a manifest JSON to `/opt/raphael-tts-dataset/curated/`.

### `filter_pure_sage.py` — Character-Aware Content Filter

A second-pass filter that ensures only "Great Sage"–style dialogue is retained:

- **Positive match** — A regex (`SAGE_START_RE`) checks that the transcript begins with formal, system-like phrases ("notice", "affirmative", "analysis", "unique skill", etc.).
- **Negative match** — A second regex (`RIMURU_NOISE_RE`) rejects clips containing casual/human-sounding filler ("gonna", "dude", "awesome", "slime", etc.).
- **Processing** — Matching clips undergo the same MDX vocal isolation, then are cleaned with `ffmpeg`: highpass at 85 Hz, FFT denoise (`afftdn=nf=-25`), loudness normalization to −16 LUFS, resampled to 32 kHz mono PCM.
- **Output** — Clean clips land in `/opt/raphael-tts-dataset/pure_sage/` with a `pure_sage_manifest.json`.

### `curate-raphael-refs.yml` — Ansible Orchestration

The playbook ties everything together on `orin-nano`:

1. Installs system dependencies (`ffmpeg`, `libsndfile1`, `python3-venv`).
2. Creates dataset directory tree (`raw/`, `isolated/`, `curated/`).
3. Streams WAV files from `worker-01` (`/opt/raphael-tts/dataset/wavs/*.wav`) and `z170n` (`/opt/raphael-train/work/refs/raphael_ref_predator.wav`) via `scp -3` (direct node-to-node transfer, not through the control node).
4. Creates the Python venv and installs `numpy<2`, `onnxruntime`, `audio-separator[cpu]`.
5. Deploys `curate_refs.py` and executes it.
6. Prints the top 5 curated clips from stdout.

---

## 3. How It Is Deployed and Wired Together

### Data Flow

```
worker-01 ──scp -3──▶ orin-nano:/opt/raphael-tts-dataset/raw/
z170n ──────scp -3──▶ orin-nano:/opt/raphael-tts-dataset/raw/
                              │
                              ▼
                     curate_refs.py (SNR pre-screen → MDX isolation → STT)
                              │
                              ▼
                     /opt/raphael-tts-dataset/curated/
                              │
                              ▼
                     filter_pure_sage.py (content filter → ffmpeg cleanup)
                              │
                              ▼
                     /opt/raphael-tts-dataset/pure_sage/
```

### Key Ports and Endpoints

- **STT API** — `127.0.0.1:8001` on `orin-nano` (Whisper-compatible, accepts multipart WAV uploads at `/v1/audio/transcriptions`).
- **SCP transfers** — Standard SSH (port 22) between `worker-01`, `z170n`, and `orin-nano` using `BatchMode=yes` and `StrictHostKeyChecking=no` for unattended operation.

### Deployment Method

- All configuration is codified in `homelab-iac` (Ansible). The playbook `curate-raphael-refs.yml` targets `hosts: orin-nano` with `become: true` for system-level tasks.
- Python scripts are deployed from `homelab-iac/files/` via `ansible.builtin.copy`.
- The venv is created idempotently (guarded by `creates: {{ curator_venv }}/bin/audio-separator`).
- Node references use inventory variables (`hostvars[pi_worker_host]['ansible_host']`) with fallback to the hostname itself.

### Wiki Integration

After curation, `curate_wiki.py` (in `lab-runner/tools/`) synthesizes documentation pages by combining Git diffs with RAG search hits from the semantic vector index. The wiki re-indexer runs via a Git post-commit hook in `/opt/otterwiki/app-data/repository`, ensuring newly curated references are immediately searchable.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 02:48 PM EST.*
