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

1. **Pre-screen by duration & SNR.** Every WAV in `/opt/raphael-tts-dataset/raw/` is analyzed with `analyze_wav()`, which computes frame-level RMS energy, derives a noise floor (15th percentile) and speech level (85th percentile), then calculates SNR in dB. Clips must be 4–11 seconds long. A duration penalty is applied if the clip deviates from the ideal ~6.5 s target.

2. **Shortlist top 25.** Clips are ranked by composite score (SNR minus duration penalty) and the top 25 advance.

3. **Vocal stem isolation.** The `audio-separator` library loads the `UVR-MDX-NET-Inst_HQ_3.onnx` model to split each shortlisted clip into vocal and instrumental stems. Only the vocal stem is kept; instrumental stems are deleted.

4. **STT transcription.** Each isolated vocal clip is sent via multipart HTTP POST to the local STT endpoint at `127.0.0.1:8001/v1/audio/transcriptions`. The returned text is stored for downstream filtering.

5. **Output.** Curated clips land in `/opt/raphael-tts-dataset/curated/` with a manifest.

### `filter_pure_sage.py` — Character-Content Filter

This script applies a two-regex gate to raw WAVs:

- **`SAGE_START_RE`** — matches transcripts that begin with Great Sage signature phrases ("notice", "answer", "confirmed", "analysis", "unique skill", etc.).
- **`RIMURU_NOISE_RE`** — rejects clips containing casual/human speech markers ("gonna", "dude", "slime", "heck", etc.) that indicate Rimuru dialogue rather than Great Sage system lines.

Clips passing both filters are vocal-isolated (same UVR-MDX-NET model), then post-processed with `ffmpeg`:

- Highpass at 85 Hz (remove rumble)
- FFT denoise (`afftdn=nf=-25`)
- Loudness normalization to −16 LUFS, true-peak −1.5 dB
- Resample to 32 kHz mono, 16-bit PCM

Final clips are written to `/opt/raphael-tts-dataset/pure_sage/` with a `pure_sage_manifest.json`.

### `curate_wiki.py` — Wiki-Side Knowledge Curation

This tool runs on the lab-runner (typically `agx-orin`). It:

- Discovers subjects from recent Git commits and RAG hits.
- Synthesizes Markdown wiki pages with a Learning Corner / TLA glossary.
- Updates `home.md` with new subject links.
- Triggers a RAG reindex (`wiki_manage_run(action="reindex")`) in a daemon thread.
- Maintains state (cursor, pending files, last error) to avoid duplicate curation.

### `curate-raphael-refs.yml` — Ansible Orchestration

The playbook automates the full pipeline on `orin-nano`:

1. Installs system dependencies (`ffmpeg`, `libsndfile1`, `python3-venv`).
2. Creates dataset directory tree (`raw/`, `isolated/`, `curated/`).
3. Streams WAV files from `worker-01` and `z170n` via `scp -3` (three-way copy through the control node).
4. Builds a Python venv with `numpy<2`, `onnxruntime`, and `audio-separator[cpu]`.
5. Deploys `curate_refs.py` and executes it.
6. Prints the top 5 curated clips.

---

## 3. How It Is Deployed and Wired Together

### Data Flow

```
worker-01 ──scp -3──► orin-nano:/opt/raphael-tts-dataset/raw/
z170n ──────scp -3──► orin-nano:/opt/raphael-tts-dataset/raw/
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
- **No external network calls** — the pipeline is fully local once audio is staged.

### Deployment Method

- **Infrastructure as Code (IaC):** The Ansible playbook `curate-raphael-refs.yml` lives in `homelab-iac/playbooks/` and is idempotent (venv creation uses `creates:` guard).
- **Script deployment:** `curate_refs.py` is copied from `homelab-iac/files/` to the target via `ansible.builtin.copy`.
- **Wiki curation:** `curate_wiki.py` is invoked by the lab-runner agent (Raphael) as a tool call, not via systemd—it runs on-demand when asked to "curate the wiki."

### Node Roles

| Node | Role in Pipeline |
|------|-----------------|
| `worker-01` | Source of raw WAV recordings |
| `z170n` | Source of predator reference clips |
| `orin-nano` | Primary processing node (SNR, isolation, STT) |
| `agx-orin` | Wiki curation & RAG reindex |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 05:05 PM EST.*
