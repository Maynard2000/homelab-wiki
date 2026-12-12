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

1. **Pre-screen by duration & SNR.** Every WAV in `/opt/raphael-tts-dataset/raw/` is analyzed with `analyze_wav()`, which computes RMS energy, a 15th-percentile noise floor, an 85th-percentile speech level, and derives an SNR in dB. Clips must be 4–11 seconds long. A duration penalty is applied (targeting ~6.5 s ideal), and the top 25 clips by score are shortlisted.

2. **Vocal stem isolation.** The shortlisted clips are fed to `audio-separator` using the `UVR-MDX-NET-Inst_HQ_3.onnx` model. This ONNX model separates each file into vocal and instrumental stems. Only the vocal stem is kept; instrumental stems are deleted.

3. **STT transcription.** Each isolated vocal clip is sent via multipart HTTP POST to the local STT endpoint at `127.0.0.1:8001/v1/audio/transcriptions`. The returned transcript text is used for downstream filtering and metadata.

4. **Output.** Curated clips land in `/opt/raphael-tts-dataset/curated/` with a manifest JSON containing duration, RMS, SNR, score, and transcript for each clip.

### `filter_pure_sage.py` — Character Content Filter

This script applies a two-regex content gate to raw WAVs:

- **`SAGE_START_RE`** — matches transcripts beginning with Great Sage signature phrases ("notice", "answer", "confirmed", "analysis", "skills attained", etc.).
- **`RIMURU_NOISE_RE`** — rejects clips containing casual/human filler words ("gonna", "dude", "slime", "heck", etc.) that indicate non-character speech.

Clips that pass both filters are vocal-isolated (same UVR-MDX-NET model), then post-processed with `ffmpeg`:

- **Highpass at 85 Hz** — removes rumble/DC offset
- **`afftdn=nf=-25`** — FFT-based denoising
- **`loudnorm=I=-16:TP=-1.5:LRA=7`** — EBU R128 loudness normalization
- **Resampled to 32 kHz mono PCM S16LE** — standard TTS training format

Output goes to `/opt/raphael-tts-dataset/pure_sage/` with a `pure_sage_manifest.json`.

### `curate-raphael-refs.yml` — Ansible Orchestration Playbook

This playbook automates the full pipeline on `orin-nano`:

1. **Install system dependencies** (`ffmpeg`, `libsndfile1`, `python3-venv`) via apt.
2. **Create directory structure** (`raw/`, `isolated/`, `curated/`) owned by user `maynard`.
3. **Stream audio from remote nodes** using `scp -3` (three-way transfer through the Ansible control node):
   - WAV dataset from `worker-01`
   - Predator reference clip from `z170n`
4. **Create Python venv** and install `numpy<2`, `onnxruntime`, `audio-separator[cpu]`.
5. **Deploy `curate_refs.py`** from `homelab-iac/files/` to the dataset root.
6. **Execute the curation script** and display the top 5 curated clips.

### `curate_wiki.py` — Wiki Page Synthesis

This tool (in `lab-runner/tools/`) synthesizes wiki Markdown pages by combining:

- **Git commit history** — recent diffs and commit messages provide architectural context.
- **RAG hits** — vector search results supply relevant documentation snippets.
- **Learning Corner / TLA glossary** — every curated page gets an acronym definition section.

It maintains state (`cursor`, `pending_files`, `last_error`), updates `home.md` with subject links, and triggers a RAG reindex (`wiki_manage_run(action="reindex")`) after each page is written. A lock prevents concurrent curation runs.

---

## 3. How It Is Deployed and Wired Together

### Data Flow

```
worker-01 / z170n  ──scp -3──▶  orin-nano:/opt/raphael-tts-dataset/raw/
                                         │
                                         ▼
                                  curate_refs.py
                                  (SNR pre-screen → top 25)
                                         │
                                         ▼
                                  UVR-MDX-NET (ONNX)
                                  vocal stem isolation
                                         │
                                         ▼
                                  STT @ 127.0.0.1:8001
                                  transcript + metadata
                                         │
                                         ▼
                                  /opt/raphael-tts-dataset/curated/
```

### Key Ports and Endpoints

- **STT API:** `127.0.0.1:8001` on `orin-nano` — Whisper-compatible `/v1/audio/transcriptions` endpoint accepting multipart WAV uploads.
- **No external network calls** — the pipeline is fully local once audio is streamed in.

### Deployment Mechanism

The entire pipeline is **Infrastructure as Code (IaC)**: the Ansible playbook `curate-raphael-refs.yml` in `homelab-iac/playbooks/` is the single source of truth. Running this playbook on `orin-nano` provisions dependencies, streams data, creates the venv, deploys scripts, and executes the full curation in one pass. No systemd units or cron jobs are involved—execution is manual or triggered via CI.

### Wiki Curation Integration

`curate_wiki.py` runs on `agx-orin` as part of the lab-runner tool suite. It is invoked by the Raphael agent when asked to "curate the wiki." It reads

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 04:34 AM EST.*
