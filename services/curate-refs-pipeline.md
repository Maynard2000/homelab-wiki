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

1. **Pre-screen by duration & SNR** — Reads every WAV in `/opt/raphael-tts-dataset/raw/`, computes RMS energy across 50 ms frames, derives a noise floor (15th percentile) and speech level (85th percentile), then calculates SNR in dB. Clips must be 4–11 seconds long. A duration penalty is applied if the clip deviates from the ideal 6.5-second target.

2. **Shortlist top 25** — Clips are ranked by composite score (SNR minus duration penalty) and the top 25 advance.

3. **Vocal stem isolation** — The `audio-separator` library loads the `UVR-MDX-NET-Inst_HQ_3.onnx` model to split each shortlisted clip into vocal and instrumental stems. Only the vocal stem is kept; instrumental stems are deleted.

4. **STT transcription** — Each isolated vocal clip is sent via multipart HTTP POST to the local STT endpoint at `127.0.0.1:8001/v1/audio/transcriptions`. The returned transcript text is used for downstream content filtering.

5. **Output** — Curated clips land in `/opt/raphael-tts-dataset/curated/` with a manifest.

### `filter_pure_sage.py` — Character-Aware Content Filter

This script applies a two-regex gate to ensure only "Great Sage" dialogue lines survive:

- **`SAGE_START_RE`** — Matches lines beginning with canonical Great Sage phrases ("Notice", "Answer", "Confirmed", "Analysis", etc.).
- **`RIMURU_NOISE_RE`** — Rejects any clip containing casual/human speech markers ("gonna", "dude", "slime", etc.) that would indicate Rimuru or non-character dialogue.

Clips passing both filters undergo vocal isolation (same MDX model), then are cleaned with `ffmpeg`:
- Highpass at 85 Hz (rumble removal)
- FFT denoise (`afftdn=nf=-25`)
- Loudness normalization to −16 LUFS with −1.5 dBTP ceiling
- Resampled to 32 kHz mono PCM S16LE

Results are written to `/opt/raphael-tts-dataset/pure_sage/` with a JSON manifest.

### `curate_wiki.py` — Wiki Page Synthesis

This tool lives in `lab-runner/tools/` and is invoked by the lab-runner agent when asked to "curate the wiki." It:

1. Discovers new subjects from recent Git commits and RAG search hits.
2. Synthesizes a Markdown wiki page with a Learning Corner / TLA glossary.
3. Updates `home.md` with the new page link.
4. Triggers a RAG reindex (`wiki_manage_run(action="reindex")`) in a daemon thread so the new content is immediately searchable.
5. Maintains state (cursor position, pending files, last error) in a persistent state file to avoid duplicate curation.

### `curate-raphael-refs.yml` — Ansible Orchestration

The playbook automates the full pipeline on `orin-nano`:

1. Installs system dependencies (`ffmpeg`, `libsndfile1`, `python3-venv`).
2. Creates dataset directory structure (`raw/`, `isolated/`, `curated/`).
3. Streams WAV files from `worker-01` and reference clips from `z170n` via `scp -3` (three-way copy through the control node).
4. Creates a Python venv and installs `numpy<2`, `onnxruntime`, and `audio-separator[cpu]`.
5. Deploys `curate_refs.py` and executes it.
6. Displays the top 5 curated clips from stdout.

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
                                  (regex gate → isolation → ffmpeg cleanup)
                                         │
                                         ▼
                                  /opt/raphael-tts-dataset/pure_sage/
```

### Key Ports & Endpoints

- **STT API**: `127.0.0.1:8001` on `orin-nano` — Whisper-compatible `/v1/audio/transcriptions` endpoint accepting multipart WAV uploads.
- **No external network calls** — the pipeline is fully local; audio never leaves the homelab.

### Deployment Mechanism

- **Ansible playbook** (`curate-raphael-refs.yml`) handles all provisioning on `orin-nano` via SSH.
- **Python venv** isolates dependencies from system Python, pinned to `numpy<2` for ONNX compatibility.
- **No systemd units** — the pipeline is run on-demand via `ansible-playbook` or manual invocation, not as a persistent service.

### Wiki Curation Integration

The `curate_wiki.py` tool operates on `agx-orin` (where the lab-runner agent runs). It connects Git commit history and Qdrant RAG search results to produce wiki pages. Recent commits show:

- `sync_rag` now includes OtterWiki and syncs Qdrant on every commit.
- Deleted document paths are sent during incremental sync to keep the vector store clean.
- A 4-phase state machine (`PLAN → VALIDATE → EXECUTE → UPDATE_STATE`) governs the harness that invokes curation.

---

## Learning Corner: Acronyms (TL

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 08:56 PM EST.*
