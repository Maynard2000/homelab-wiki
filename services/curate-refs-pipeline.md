# RAG Reference Curation Pipeline

## Overview

The RAG Reference Curation Pipeline is an automated audio-processing workflow that takes raw voice recordings, isolates clean vocal stems, scores and filters them by quality and content relevance, and produces a curated dataset of reference clips suitable for TTS training and retrieval-augmented generation. It operates across multiple homelab nodes—pulling audio from `pi4-worker-01` and `z170n`, processing on `orin-nano`, and writing wiki pages via `agx-orin`.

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

This script processes raw WAV files through a multi-stage pipeline:

1. **Pre-screening** — Reads each WAV, computes RMS energy, frame-level noise floor (15th percentile), speech level (85th percentile), and derives an SNR score in dB. Clips are penalized if duration deviates from the ideal ~6.5 seconds. The top 25 scoring clips are shortlisted.
2. **Vocal stem isolation** — Runs the `audio-separator` library with the UVR-MDX-NET-Inst_HQ_3 model to split each shortlisted clip into vocal and instrumental stems. Only the vocal stem is kept.
3. **STT transcription** — Sends each isolated vocal clip to the local STT service at `127.0.0.1:8001` via a multipart HTTP POST to `/v1/audio/transcriptions`. The returned text is used for content validation.
4. **Output** — Writes curated clips to `/opt/raphael-tts-dataset/curated/` with accompanying metadata.

### `filter_pure_sage.py` — Character-Aware Content Filter

This script applies a semantic filter to ensure only "Great Sage" character dialogue is selected for TTS training:

- **Duration gate** — Discards clips shorter than 2.2s or longer than 12.0s.
- **Transcription** — Uses Faster-Whisper (`small.en`, CPU/int8) with word timestamps and VAD filtering to produce a full transcript.
- **Regex matching** — Applies `SAGE_START_RE` (matches canonical Great Sage opening words like "notice", "answer", "confirmed", "unique skill", etc.) and `RIMURU_NOISE_RE` (rejects casual/human speech patterns like "gonna", "dude", "slime", "heck").
- **Post-filter processing** — Matched clips undergo vocal isolation via `audio-separator`, then are cleaned with `ffmpeg` using a highpass at 85 Hz, FFT denoising (`afftdn=nf=-25`), and loudness normalization (`loudnorm=I=-16:TP=-1.5:LRA=7`). Output is resampled to 32 kHz mono PCM S16LE.
- **Manifest** — Writes `pure_sage_manifest.json` with file paths, durations, and transcripts for each curated clip.

### `curate_wiki.py` — Automated Documentation

Runs on `agx-orin` and synthesizes wiki pages by combining Git commit diffs with RAG knowledge hits. It acquires a work lock to prevent concurrent writes, publishes via `wiki_write_run()`, and maintains state including `last_curated` timestamps and pending file queues. Supports pause/resume, prune (deletes orphan pages), and reorganize (taxonomy optimization) actions.

---

## 3. How It Is Deployed and Wired Together

### Deployment via Ansible

The `curate-raphael-refs.yml` playbook targets `orin-nano` and executes these tasks in order:

| Step | Task | Details |
|------|------|---------|
| 1 | Install system deps | `apt`: `ffmpeg`, `libsndfile1`, `python3-venv` |
| 2 | Create directories | `raw/`, `isolated/`, `curated/` under `/opt/raphael-tts-dataset/` |
| 3 | Stream audio from `pi4-worker-01` | `scp -3` pulls `*.wav` from `/opt/raphael-tts/dataset/wavs/` |
| 4 | Stream reference from `z170n` | `scp -3` pulls `raphael_ref_predator.wav` from `/opt/raphael-train/work/refs/` |
| 5 | Build Python venv | Installs `numpy<2`, `onnxruntime`, `audio-separator[cpu]` |
| 6 | Deploy script | Copies `curate_refs.py` to `dataset_root` with mode `0755` |
| 7 | Execute pipeline | Runs `curate_refs.py` via the venv Python, registers stdout |
| 8 | Display results | Prints top 5 curated clips via `ansible.builtin.debug` |

### Data Flow

```
pi4-worker-01:/opt/raphael-tts/dataset/wavs/*.wav ──┐
                                                     ├── scp -3 ──► orin-nano:/opt/raphael-tts-dataset/raw/
z170n:/opt/raphael-train/work/refs/raphael_ref_predator.wav ──┘
                                                     │
                                                     ▼
                                          curate_refs.py (SNR pre-screen)
                                                     │
                                                     ▼
                                          audio-separator (UVR-MDX-NET)
                                          → /opt/raphael-tts-dataset/isolated/
                                                     │
                                                     ▼
                                          STT @ 127.0.0.1:8001
                                          /v1/audio/transcriptions
                                                     │
                                                     ▼
                                          /opt/raphael-tts-dataset/curated/
```

### Key Ports and Endpoints

| Service | Address | Protocol | Role |
|---------|---------|----------|------|
| STT API | `127.0.0.1:8001` | HTTP multipart POST | Whisper-compatible transcription |
| SSH (scp) | `pi4-worker-01`, `z170n` | SSH (port 22) | Audio file transfer to `orin-nano` |

### Wiki Curation Path

`curate_wiki.py` on `agx-orin` operates independently of the audio pipeline. It reads Git diffs from watched repositories, queries RAG for relevant knowledge hits, synthesizes Markdown content, and publishes pages via the wiki API. It maintains a state file tracking which pages have been curated and when, and automatically yields when interactive chat is active.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 23:44 UTC.*
