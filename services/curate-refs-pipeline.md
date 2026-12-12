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

1. **Pre-screen by SNR & duration.** Every WAV in `/opt/raphael-tts-dataset/raw/` is analyzed using Python's `wave` module and NumPy. The script computes a 50 ms frame RMS, extracts the 15th-percentile frame as the noise floor and the 85th-percentile as the speech level, then calculates SNR in dB. Clips must fall between 4.0–11.0 seconds. A duration penalty penalizes clips far from the 6.5-second sweet spot. The top 25 clips by composite score advance.

2. **Vocal stem isolation.** The shortlisted clips are fed into `audio-separator` using the `UVR-MDX-NET-Inst_HQ_3.onnx` model. This ONNX model separates each clip into vocal and instrumental stems. Only the vocal stem is kept; instrumental stems are deleted.

3. **STT transcription.** Each isolated vocal clip is sent via multipart HTTP POST to the local STT endpoint at `127.0.0.1:8001/v1/audio/transcriptions`. The transcription text is used for content validation and metadata.

### `filter_pure_sage.py` — Character-Aware Content Filter

This script applies a two-regex gate to raw WAV files:

- **`SAGE_START_RE`** — matches clips that begin with canonical Great Sage phrases ("notice", "answer", "confirmed", "analysis", "unique skill", etc.).
- **`RIMURU_NOISE_RE`** — rejects clips containing casual/human speech patterns ("gonna", "dude", "slime", "baldi", etc.).

Only clips that pass both filters are kept. Each surviving clip undergoes the same UVR-MDX-NET vocal isolation, then is post-processed with `ffmpeg`:

- **Highpass at 85 Hz** to remove rumble
- **FFT denoise** (`afftdn=nf=-25`) for spectral noise reduction
- **Loudness normalization** to −16 LUFS with −1.5 dBTP ceiling
- **Resample to 32 kHz mono PCM S16LE**

Results are written to `/opt/raphael-tts-dataset/pure_sage/` with a `pure_sage_manifest.json` containing file paths, durations, and transcripts.

### `curate-raphael-refs.yml` — Ansible Orchestration

The playbook runs end-to-end on `orin-nano`:

1. **Install system deps** — `ffmpeg`, `libsndfile1`, `python3-venv` via apt.
2. **Create directory tree** — `raw/`, `isolated/`, `curated/` under `/opt/raphael-tts-dataset/`.
3. **Stream audio** — uses `scp -3` (three-way relay through the Ansible control node) to pull WAVs from `worker-01` and a reference clip from `z170n`.
4. **Build venv** — creates `/opt/raphael-tts-dataset/venv` and installs `numpy<2`, `onnxruntime`, `audio-separator[cpu]`.
5. **Deploy & run** — copies `curate_refs.py` to the dataset root and executes it inside the venv.

### `curate_wiki.py` — Wiki-Side Knowledge Curation

This tool lives in `lab-runner/tools/` and runs on the lab-runner node. It:

- Discovers new subjects from recent Git commits and RAG hits.
- Synthesizes Markdown wiki pages with a **Learning Corner / TLA glossary** section.
- Updates `home.md` with new subject links.
- Triggers a RAG reindex (`wiki_manage_run(action="reindex")`) in a daemon thread after each curation.
- Tracks state (cursor, pending files, errors) in a persistent state file to avoid duplicate work.
- Enforces a single-instance lock (`_WORK_LOCK`) so concurrent curation requests are rejected.

---

## 3. How It Is Deployed and Wired Together

### Data Flow

```
worker-01 / z170n  ──scp -3──▶  orin-nano:/opt/raphael-tts-dataset/raw/
                                        │
                                        ▼
                                  curate_refs.py
                                  (SNR pre-screen → UVR-MDX-NET → STT)
                                        │
                                        ▼
                                  /opt/raphael-tts-dataset/curated/
                                        │
                                        ▼
                                  TTS training / RAG indexing
```

### Key Ports & Endpoints

- **STT API:** `127.0.0.1:8001` on `orin-nano` — Whisper-compatible `/v1/audio/transcriptions` endpoint. `curate_refs.py` POSTs WAV bytes as multipart form data with a 30-second timeout.
- **No external network calls** — the entire pipeline runs locally on `orin-nano` except for the initial `scp -3` audio transfer.

### Deployment Mechanism

The pipeline is deployed entirely via the `curate-raphael-refs.yml` Ansible playbook. There is no systemd unit or cron job; it is run manually or on-demand. The playbook is idempotent—the venv creation uses a `creates:` guard, and directory creation uses `state: directory`.

### Wiki Curation Integration

`curate_wiki.py` operates independently on the lab-runner node. It reads Git commit history and RAG search results to generate wiki content. After each page is curated, it spawns a background thread to reindex the RAG vector store, ensuring newly curated pages are immediately searchable. The tool tracks which subjects have been curated via a state file and advances a cursor through pending files, skipping already-processed entries.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| T

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 12:04 PM EST.*
