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

1. **Pre-screening** — Reads every `.wav` in `/opt/raphael-tts-dataset/raw/`, computes duration and SNR (signal-to-noise ratio) using frame-level RMS analysis. Clips must be 4–11 seconds long. A scoring formula penalizes deviation from the ideal 6.5-second target duration.
2. **Shortlisting** — Top 25 clips by score advance to vocal isolation.
3. **Stem separation** — The `audio-separator` library loads the `UVR-MDX-NET-Inst_HQ_3.onnx` model to split each clip into vocal and instrumental stems. Only the vocal stem is kept.
4. **STT transcription** — Each isolated vocal clip is sent via multipart HTTP POST to the local STT endpoint at `127.0.0.1:8001/v1/audio/transcriptions` (Whisper-compatible API). The transcript is stored alongside the clip metadata.
5. **Output** — Curated clips land in `/opt/raphael-tts-dataset/curated/` with a manifest JSON.

### `filter_pure_sage.py` — Character-Aware Content Filter

This script adds a semantic layer on top of raw audio:

- **Transcription first** — Uses `faster-whisper` (`small.en`, CPU int8) with word-level timestamps and VAD filtering to transcribe each raw WAV.
- **Regex matching** — Two compiled regex patterns gate selection:
  - `SAGE_START_RE`: matches canonical Great Sage opening phrases ("notice", "answer", "confirmed", "affirmative", etc.)
  - `RIMURU_NOISE_RE`: rejects clips containing casual/human speech markers ("gonna", "dude", "slime", etc.)
- **Vocal isolation + normalization** — Matched clips go through the same MDX stem separation, then `ffmpeg` applies a highpass at 85 Hz, FFT denoising (`afftdn=nf=-25`), and loudness normalization to −16 LUFS at 32 kHz mono PCM.
- **Output** — Clean clips written to `/opt/raphael-tts-dataset/pure_sage/` with a `pure_sage_manifest.json`.

### `curate_wiki.py` — Wiki Page Synthesis

This tool lives in `lab-runner/tools/` and bridges Git history with RAG knowledge:

- Discovers subjects needing wiki pages by watching Git commits and pending file lists.
- Synthesizes Markdown pages combining newest commit diffs with RAG search hits.
- Appends a **Learning Corner / TLA glossary** section to every curated page.
- Updates `home.md` with the new subject index.
- Triggers a background `wiki_manage_run(action="reindex")` thread to push updated content into the vector store.
- Maintains state (cursor, pending files, last error) in a persistent JSON state file to avoid duplicate work.

### `curate-raphael-refs.yml` — Ansible Orchestration

The playbook ties everything together on `orin-nano`:

1. Installs system dependencies (`ffmpeg`, `libsndfile1`, `python3-venv`).
2. Creates the dataset directory tree (`raw/`, `isolated/`, `curated/`).
3. Streams WAV files from `worker-01` and `z170n` via `scp -3` (three-way SSH copy through the control node).
4. Creates the Python venv and installs `numpy<2`, `onnxruntime`, and `audio-separator[cpu]`.
5. Deploys `curate_refs.py` and executes it.
6. Prints the top 5 curated clips for operator review.

---

## 3. How It Is Deployed and Wired Together

### Data Flow

```
worker-01 ──scp -3──▶ orin-nano:/opt/raphael-tts-dataset/raw/
z170n     ──scp -3──▶ orin-nano:/opt/raphael-tts-dataset/raw/
                              │
                              ▼
                     curate_refs.py (SNR pre-screen)
                              │
                              ▼
                     MDX vocal isolation → isolated/
                              │
                              ▼
                     STT @ 127.0.0.1:8001 → transcript metadata
                              │
                              ▼
                     curated/ + manifest.json
```

### Key Ports and Endpoints

- **STT API**: `127.0.0.1:8001` on `orin-nano` — accepts multipart WAV uploads, returns JSON with `"text"` field.
- **SCP**: Standard SSH port 22 for three-way file transfers between control node, `worker-01`, and `z170n`.

### Deployment Method

- **IaC**: The entire pipeline is declaratively deployed via the `curate-raphael-refs.yml` Ansible playbook in `homelab-iac/playbooks/`.
- **Script delivery**: `curate_refs.py` is copied from `homelab-iac/files/` to the target via `ansible.builtin.copy`.
- **Idempotency**: The venv creation uses `creates:` guard; directory tasks use `state: directory` (no-op if exists).
- **Wiki integration**: `curate_wiki.py` runs on `agx-orin` as part of the lab-runner tool suite, triggered by commit hooks or manual invocation. It re-indexes RAG after each curation pass.

### Recent Changes (from Git)

- **Incremental sync**: `sync_rag` now sends deleted document paths, ensuring stale vectors are pruned.
- **OtterWiki inclusion**: `sync_rag` and Qdrant sync now cover OtterWiki content on every commit.
- **Inline RAG search**: `rag_search` stays inline

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 09:31 AM EST.*
