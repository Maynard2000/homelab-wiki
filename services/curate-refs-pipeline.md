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

1. **Pre-screening:** Scans all WAVs in `/opt/raphael-tts-dataset/raw/`, computes RMS energy, frame-level noise floor (15th percentile), speech level (85th percentile), and derives an SNR in dB. Clips must be 4–11 seconds long. A duration penalty is applied for clips outside the 4.5–9.5s sweet spot.
2. **Shortlisting:** Top 25 clips by composite score advance to the next stage.
3. **Vocal stem isolation:** Uses `audio-separator` with the `UVR-MDX-NET-Inst_HQ_3.onnx` model to split each clip into vocal and instrumental stems. Only the vocal stem is kept.
4. **STT transcription:** Sends the isolated vocal WAV to the local Whisper API at `127.0.0.1:8001` via multipart POST to `/v1/audio/transcriptions`. Returns the transcript text.
5. **Output:** Writes curated clips to `/opt/raphael-tts-dataset/curated/` with a manifest.

### `filter_pure_sage.py` — Character-Aware Content Filter

This script applies a two-regex gate to ensure only in-character "Great Sage" lines are selected:

- **`SAGE_START_RE`:** Matches transcripts beginning with canonical Great Sage phrases ("notice", "answer", "confirmed", "understood", "report", "warning", etc.).
- **`RIMURU_NOISE_RE`:** Rejects clips containing casual/human-sounding words ("gonna", "dude", "slime", "heck", etc.) that break character.

Transcription uses **Faster-Whisper** (`small.en`, CPU, int8) with word-level timestamps and VAD filtering. Matching clips undergo the same MDX vocal isolation, then are post-processed with `ffmpeg`:

- Highpass at 85 Hz
- FFT denoise (`afftdn=nf=-25`)
- Loudness normalization (`loudnorm=I=-16:TP=-1.5:LRA=7`)
- Resampled to 32 kHz mono PCM S16LE

Output lands in `/opt/raphael-tts-dataset/pure_sage/` with a `pure_sage_manifest.json`.

### `curate_wiki.py` — Wiki-Side Curation

Lives in `lab-runner/tools/` and synthesizes Markdown wiki pages from Git diffs and RAG knowledge hits. It is invoked by the harness during multi-pass reasoning cycles (visible in the audit transcript: passes 1–7 on `qwen2.5-coder-14b` via `z170n`).

---

## 3. How It Is Deployed and Wired Together

### Ansible Playbook: `curate-raphael-refs.yml`

The playbook targets `orin-nano` and executes these stages in order:

1. **System deps:** Installs `ffmpeg`, `libsndfile1`, `python3-venv` via apt.
2. **Directory scaffold:** Creates `raw/`, `isolated/`, `curated/` under `/opt/raphael-tts-dataset/` owned by `maynard`.
3. **Audio ingestion (SCP-3 relay):**
   - Streams all WAVs from `pi4-worker-01:/opt/raphael-tts/dataset/wavs/` to `orin-nano` via a three-hop `scp -3` (localhost → pi4-worker-01 → orin-nano).
   - Streams a single reference clip from `z170n:/opt/raphael-train/work/refs/raphael_ref_predator.wav` (non-fatal on failure).
4. **Venv setup:** Creates `/opt/raphael-tts-dataset/venv` and installs `numpy<2`, `onnxruntime`, `audio-separator[cpu]`.
5. **Script deploy:** Copies `curate_refs.py` from `homelab-iac/files/` to the dataset root.
6. **Execution:** Runs the curation script and displays the top 5 curated clips.

### Data Flow Diagram

```
pi4-worker-01 ──scp -3──► orin-nano:/opt/raphael-tts-dataset/raw/
z170n ──────────scp -3──► orin-nano:/opt/raphael-tts-dataset/raw/
                                    │
                                    ▼
                          curate_refs.py (SNR pre-screen)
                                    │
                                    ▼
                          MDX vocal isolation → isolated/
                                    │
                                    ▼
                          STT @ 127.0.0.1:8001 → transcript
                                    │
                                    ▼
                          curated/ + manifest
```

### Key Ports and Endpoints

- **STT API:** `127.0.0.1:8001` on `orin-nano` — Whisper-compatible `/v1/audio/transcriptions` endpoint (multipart form-data, 30s timeout).
- **No external network calls** — the pipeline is fully local to the homelab.

### Recent Git Changes

Recent commits have focused on the orchestrator and wiki tooling rather than the audio pipeline itself:

- **4-zone KV cache architecture** added to the orchestrator with thread lifecycle and context-aware `create_tool` gating.
- **Tool parse/lint error cap** at 2 consecutive retries in the harness.
- **Wiki guard** now enforces a max 4-column mobile table linter and centralizes path/markdown linting with error recovery.
- **Defensive tool JSON/Markdown parsing** added to prevent crashes on malformed responses.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 09:11 AM EST.*
