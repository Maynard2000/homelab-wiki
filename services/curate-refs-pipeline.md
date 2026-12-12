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

1. **Pre-screen by duration & SNR.** Every WAV in `/opt/raphael-tts-dataset/raw/` is analyzed using Python's `wave` module and NumPy. The script computes a 50 ms frame RMS envelope, extracts the 15th-percentile frame as the noise floor and the 85th-percentile as the speech level, then calculates SNR in dB. Clips shorter than 3.5 s or outside the 4–11 s window are discarded immediately. A duration penalty (penalizing distance from an ideal 6.5 s target) is subtracted from the SNR score.

2. **Shortlist top 25.** The pre-ranked list is sorted by composite score and the top 25 clips advance.

3. **Vocal stem isolation.** The `audio-separator` library loads the `UVR-MDX-NET-Inst_HQ_3.onnx` model and separates each shortlisted clip into vocal and instrumental stems. Only the vocal stem is kept; instrumental outputs are deleted.

4. **STT transcription.** Each isolated vocal is sent via multipart HTTP POST to the local STT endpoint at `127.0.0.1:8001/v1/audio/transcriptions`. The returned transcript text is stored alongside metadata.

5. **Output.** Curated clips and a JSON manifest are written to `/opt/raphael-tts-dataset/curated/`.

### `filter_pure_sage.py` — Character-Content Filter

This script adds a semantic layer on top of the audio pipeline:

- **Transcription with word timestamps.** It loads a local `faster-whisper` `small.en` model (CPU, int8 quantization) and transcribes each raw WAV with VAD filtering and word-level timestamps.
- **Regex-based content gate.** Two compiled regexes act as a binary classifier:
  - `SAGE_START_RE` — matches lines beginning with Great Sage signature phrases ("notice", "answer confirmed", "analysis", "unique skill", etc.).
  - `RIMURU_NOISE_RE` — rejects clips containing casual/human dialogue markers ("gonna", "dude", "slime", "baldi", etc.).
- **Stem isolation + normalization.** Matching clips are run through the same UVR-MDX-NET model, then post-processed with `ffmpeg`: highpass at 85 Hz, FFT denoise (`afftdn=nf=-25`), loudness normalization to −16 LUFS with true-peak ceiling of −1.5 dBTP, resampled to 32 kHz mono PCM S16LE.
- **Output.** Clean clips land in `/opt/raphael-tts-dataset/pure_sage/` with a `pure_sage_manifest.json`.

### `curate_wiki.py` — Wiki Page Synthesis

This tool lives in `lab-runner/tools/` and runs on the lab-runner host. It:

- Discovers subjects needing wiki pages by scanning recent Git commits and pending file lists.
- Synthesizes Markdown pages combining Git diff context with RAG search hits.
- Appends a **Learning Corner / TLA glossary** section to every curated page.
- Updates `home.md` with the new subject index.
- Triggers a background `wiki_manage_run(action="reindex")` thread to push updated content into the vector store.
- Maintains a state file tracking `cursor`, `pending_files`, `last_error`, and `_curated` slugs to avoid duplicate work.

### `curate-raphael-refs.yml` — Ansible Orchestration Playbook

The playbook automates the full pipeline on `orin-nano`:

1. **System dependencies.** Installs `ffmpeg`, `libsndfile1`, and `python3-venv` via apt.
2. **Directory scaffolding.** Creates `raw/`, `isolated/`, and `curated/` under `/opt/raphael-tts-dataset/`, owned by user `maynard`.
3. **Audio ingestion.** Uses `scp -3` (three-way relay through the Ansible control node) to stream WAV datasets from `worker-01` and a reference clip from `z170n` directly to `orin-nano`.
4. **Venv provisioning.** Creates a Python virtual environment and installs `numpy<2`, `onnxruntime`, and `audio-separator[cpu]`. The `creates:` guard skips re-installation if the venv already exists.
5. **Script deployment.** Copies `curate_refs.py` from the IaC repo to the dataset root.
6. **Pipeline execution.** Runs the curation script and captures stdout for debugging.

---

## 3. How It Is Deployed and Wired Together

### Data Flow

```
worker-01 ──scp -3──▶ orin-nano:/opt/raphael-tts-dataset/raw/
z170n ──────scp -3──▶ orin-nano:/opt/raphael-tts-dataset/raw/
                              │
                    curate_refs.py (SNR pre-screen)
                              │
                    UVR-MDX-NET vocal isolation
                              │
                    STT @ 127.0.0.1:8001
                              │
                    /opt/raphael-tts-dataset/curated/
                              │
                    filter_pure_sage.py (content gate)
                              │
                    /opt/raphael-tts-dataset/pure_sage/
```

### Key Ports and Endpoints

- **STT API** — `127.0.0.1:8001` on `orin-nano`. Whisper-compatible `/v1/audio/transcriptions` endpoint accepting multipart WAV uploads.
- **Faster-Whisper** — Runs in-process (no network port); loaded directly by `filter_pure_sage.py` via the `faster_whisper` Python package

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 12:44 AM EST.*
