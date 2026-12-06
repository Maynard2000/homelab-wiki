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

Output directories: `/opt/raphael-tts-dataset/raw` → `/opt/raphael-tts-dataset/isolated` → `/opt/raphael-tts-dataset/curated`.

### `filter_pure_sage.py` — Character-Aware Content Filter

This script applies semantic filtering to ensure only clips matching the "Great Sage" persona are retained:

- **Duration gate** — Discards clips shorter than 2.2s or longer than 12.0s.
- **Transcription** — Uses Faster-Whisper (`small.en`, CPU/int8) with VAD filtering and word-level timestamps.
- **Regex matching** — `SAGE_START_RE` matches canonical Great Sage opening phrases (e.g., "notice", "affirmative", "unique skill", "announcement"). `RIMURU_NOISE_RE` rejects clips containing casual/slang words ("gonna", "dude", "slime", "heck").
- **Post-filter processing** — Matched clips undergo vocal isolation, then `ffmpeg` applies a highpass at 85 Hz, FFT denoising (`afftdn=nf=-25`), loudness normalization (`loudnorm=I=-16:TP=-1.5:LRA=7`), resampling to 32 kHz mono PCM S16LE.
- **Manifest output** — Writes `pure_sage_manifest.json` with file paths, durations, and transcripts.

### `curate-raphael-refs.yml` — Ansible Orchestration

The playbook targets `orin-nano` and executes the full pipeline end-to-end (see Section 3 for deployment details).

### `curate_wiki.py` — Wiki Synthesis Worker

Runs on `agx-orin` and synthesizes Markdown wiki pages from Git commit diffs and RAG knowledge hits. It supports pause/resume/prune/reorganize actions, writes pages via a `wiki_write_run` API, and maintains state including `last_curated` timestamps and pending file queues.

---

## 3. How It Is Deployed and Wired Together

### Deployment Flow (Ansible Playbook)

The `curate-raphael-refs.yml` playbook executes these tasks in order on `orin-nano`:

| Step | Task | Mechanism |
|------|------|-----------|
| 1 | Install system deps | `apt`: `ffmpeg`, `libsndfile1`, `python3-venv` |
| 2 | Create directories | `ansible.builtin.file` loop: `raw/`, `isolated/`, `curated/` under `/opt/raphael-tts-dataset/` |
| 3 | Stream audio from `pi4-worker-01` | `scp -3` (host-to-host via localhost relay) pulls `*.wav` from `/opt/raphael-tts/dataset/wavs/` |
| 4 | Stream reference clip from `z170n` | `scp -3` pulls `raphael_ref_predator.wav` from `/opt/raphael-train/work/refs/` |
| 5 | Create Python venv | `python3 -m venv` + `pip install "numpy<2" onnxruntime "audio-separator[cpu]"` |
| 6 | Deploy curation script | `ansible.builtin.copy` from `homelab-iac/files/curate_refs.py` → `/opt/raphael-tts-dataset/curate_refs.py` (mode 0755, owner `maynard`) |
| 7 | Execute pipeline | `ansible.builtin.command` runs `curate_refs.py` via the venv Python; output registered as `curate_out` |
| 8 | Display results | `ansible.builtin.debug` prints top 5 curated clips from stdout |

### Data Flow Diagram

```
pi4-worker-01:/opt/raphael-tts/dataset/wavs/*.wav ──┐
                                                     ├── scp -3 ──► orin-nano:/opt/raphael-tts-dataset/raw/
z170n:/opt/raphael-train/work/refs/raphael_ref_predator.wav ─┘
                                                     │
                                                     ▼
                                          curate_refs.py (pre-screen + isolate + STT)
                                                     │
                                                     ▼
                                          /opt/raphael-tts-dataset/curated/
                                                     │
                                                     ▼
                                          STT API @ 127.0.0.1:8001 (Whisper)
```

### Key Ports and Endpoints

| Service | Address | Protocol | Role |
|---------|---------|----------|------|
| STT transcription | `127.0.0.1:8001` | HTTP multipart POST | Whisper-compatible `/v1/audio/transcriptions` |
| SSH (scp) | `pi4-worker-01`, `z170n` | SSH (port 22) | Audio file transfer |

### Wiki Curation Integration

`curate_wiki.py` on `agx-orin` operates independently of the audio pipeline but complements it by documenting the homelab state. It acquires a work lock (`_WORK_LOCK`), synthesizes pages from Git diffs + RAG hits, writes via `wiki_write_run`, and updates the home page. It yields automatically when the user is chatting and can be paused/resumed via state actions.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 21:46 UTC.*
