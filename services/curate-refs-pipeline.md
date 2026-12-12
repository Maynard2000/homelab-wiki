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

1. **Pre-screen by duration & SNR.** Every WAV in `/opt/raphael-tts-dataset/raw/` is analyzed: duration must fall between 4.0–11.0 seconds. A frame-level RMS analysis computes a signal-to-noise ratio (SNR) in dB, penalizing clips that deviate from the ideal 6.5-second target. Clips are ranked by a composite score.
2. **Shortlist top 25.** Only the highest-scoring clips advance.
3. **Vocal stem isolation.** The `audio-separator` library loads the UVR-MDX-NET-Inst_HQ_3 ONNX model to split each clip into vocal and instrumental stems. Only the vocal stem is kept; instrumental stems are deleted.
4. **STT transcription.** Each isolated vocal clip is sent via multipart HTTP POST to the local STT endpoint at `127.0.0.1:8001/v1/audio/transcriptions`. The returned transcript text is used for downstream content filtering.
5. **Output.** Curated clips and metadata land in `/opt/raphael-tts-dataset/curated/`.

### `filter_pure_sage.py` — Character-Content Filter

This script applies a two-regex gate to raw WAVs:

- **`SAGE_START_RE`** — the transcript must begin with a known Great Sage phrase (e.g., "Notice," "Answer," "Confirmed," "Announcement").
- **`RIMURU_NOISE_RE`** — the transcript must *not* contain casual/human noise words ("gonna," "dude," "slime," etc.).

Clips that pass both gates are vocal-isolated (same UVR-MDX-NET model), then post-processed with `ffmpeg`:
- Highpass at 85 Hz, FFT denoise at −25 dB noise floor
- Loudness normalization to −16 LUFS, true-peak −1.5 dB, LRA 7
- Resampled to 32 kHz mono, 16-bit PCM

Final clips are written to `/opt/raphael-tts-dataset/pure_sage/` with a `pure_sage_manifest.json` index.

### `curate_wiki.py` — Wiki Page Synthesis

This tool runs on the lab-runner side. When invoked with `{"action": "curate"}`, it:
1. Discovers new subjects from recent Git commits.
2. Synthesizes a Markdown wiki page using RAG hits and commit context, including a Learning Corner / TLA glossary.
3. Updates `home.md` with the new page link.
4. Triggers a RAG reindex (`wiki_manage_run(action="reindex")`) in a daemon thread.
5. Manages state (cursor, pending files, errors) via `_save_state` / `_load_state` for idempotent, resumable curation.

### `curate-raphael-refs.yml` — Ansible Orchestration

The playbook automates the full pipeline on `orin-nano`:

1. **Install dependencies** — `ffmpeg`, `libsndfile1`, `python3-venv` via apt.
2. **Create directory tree** — `raw/`, `isolated/`, `curated/` under `/opt/raphael-tts-dataset/`.
3. **Stream audio** — uses `scp -3` (three-way hop through the Ansible control node) to pull WAVs from `worker-01` and a reference clip from `z170n`.
4. **Build venv** — creates `/opt/raphael-tts-dataset/venv`, installs `numpy<2`, `onnxruntime`, `audio-separator[cpu]`.
5. **Deploy & run** — copies `curate_refs.py` to the dataset root, then executes it inside the venv.
6. **Display results** — prints the top 5 curated clips.

---

## 3. How It Is Wired Together

### Data Flow

```
worker-01 / z170n  ──scp -3──▶  orin-nano:/opt/raphael-tts-dataset/raw/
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

- **STT API:** `127.0.0.1:8001` on `orin-nano` — Whisper-compatible `/v1/audio/transcriptions` endpoint.
- **No external network calls** — the entire pipeline runs locally on `orin-nano` after audio is streamed in.

### Deployment Model

- **IaC:** The Ansible playbook (`curate-raphael-refs.yml`) is the single source of truth for provisioning and running the pipeline. It is idempotent (venv creation uses `creates:` guard).
- **Scripts:** `curate_refs.py` and `filter_pure_sage.py` live in `homelab-iac/files/` and are deployed by the playbook via `ansible.builtin.copy`.
- **Wiki integration:** `curate_wiki.py` runs on the lab-runner (typically `agx-orin`), triggered by the Raphael agent when wiki curation is requested. It reads Git history, queries the RAG index, and writes Markdown pages back to the wiki repo.

### Recent Changes

Recent commits show the pipeline is actively maintained:
- `sync_rag` now includes OtterWiki and sends deleted document paths during incremental sync.
- `rag_search` stays inline when verified lessons match, reducing unnecessary reindexing.
- The harness uses a

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 08:19 AM EST.*
