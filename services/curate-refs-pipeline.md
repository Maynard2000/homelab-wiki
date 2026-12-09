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

1. **Pre-screening** — Reads every `.wav` in `/opt/raphael-tts-dataset/raw/`, computes duration, RMS energy, and a frame-based SNR estimate (15th-percentile noise floor vs. 85th-percentile speech level). Clips outside 4–11 s are discarded. A duration penalty is applied (target ≈ 6.5 s) and clips are ranked by composite score.
2. **Shortlist** — The top 25 scoring clips advance to vocal stem isolation.
3. **Vocal isolation** — The `audio-separator` library loads `UVR-MDX-NET-Inst_HQ_3.onnx` and splits each clip into vocal and instrumental stems. Only the vocal stem is kept; instrumental stems are deleted.
4. **STT transcription** — Each isolated vocal clip is POSTed as multipart form-data to the local Whisper API at `127.0.0.1:8001/v1/audio/transcriptions`. The returned text is stored alongside metadata.
5. **Output** — Final candidates are written to `/opt/raphael-tts-dataset/curated/` with a manifest.

### `filter_pure_sage.py` — Character-Aware Content Filter

This script applies a two-regex gate to ensure only in-character "Great Sage" lines are curated:

- **`SAGE_START_RE`** — Matches lines beginning with canonical Great Sage phrases (`notice`, `answer`, `confirmed`, `understood`, `report`, `warning`, `affirmative`, `analysis`, `announcement`, etc.).
- **`RIMURU_NOISE_RE`** — Rejects clips containing casual/Rimuru-era filler (`gonna`, `wanna`, `dude`, `heck`, `slime`, `baldi`, etc.).

Clips that pass both gates are isolated via the same UVR-MDX-NET model, then post-processed with `ffmpeg`:

- Highpass at 85 Hz (rumble removal)
- FFT denoise (`afftdn=nf=-25`)
- Loudness normalization to −16 LUFS, true-peak −1.5 dB
- Resampled to 32 kHz mono PCM S16LE

Results land in `/opt/raphael-tts-dataset/pure_sage/` with a `pure_sage_manifest.json`.

### `curate_wiki.py` — Wiki-Side Synthesis

Lives in `lab-runner/tools/`. Consumes Git diffs and RAG search hits to produce structured Markdown wiki pages. Invoked by the harness during multi-pass curation threads (e.g., the audit workflow that ran 7 passes on `qwen2.5-coder-14b` via `z170n`).

---

## 3. How It Is Deployed and Wired Together

### Ansible Playbook: `curate-raphael-refs.yml`

The playbook targets `orin-nano` and executes these stages in order:

| Stage | Action |
|-------|--------|
| Dependencies | `apt install ffmpeg libsndfile1 python3-venv` |
| Directories | Create `raw/`, `isolated/`, `curated/` under `/opt/raphael-tts-dataset/` |
| Audio pull (pi4) | `scp -3` from `pi4-worker-01:/opt/raphael-tts/dataset/wavs/*.wav` → `orin-nano:raw/` |
| Audio pull (z170n) | `scp -3` from `z170n:/opt/raphael-train/work/refs/raphael_ref_predator.wav` → `orin-nano:raw/` |
| Venv setup | Create `/opt/raphael-tts-dataset/venv`, install `numpy<2`, `onnxruntime`, `audio-separator[cpu]` |
| Script deploy | Copy `curate_refs.py` from `homelab-iac/files/` to dataset root |
| Execution | Run `curate_refs.py` inside the venv; display top 5 results |

### Data Flow

```
pi4-worker-01 ──scp -3──▶ orin-nano:/raw/
z170n ──────────scp -3──▶ orin-nano:/raw/
                              │
                    curate_refs.py (SNR pre-screen)
                              │
                    UVR-MDX-NET vocal isolation
                              │
                    STT @ 127.0.0.1:8001
                              │
                    orin-nano:/curated/
```

### Key Ports and Endpoints

- **STT API**: `127.0.0.1:8001` on `orin-nano` — Whisper-compatible `/v1/audio/transcriptions` endpoint (multipart form-data, 30 s timeout).
- **SCP transfers**: Standard SSH (port 22) between control node, `pi4-worker-01`, `z170n`, and `orin-nano` using `BatchMode=yes` and `StrictHostKeyChecking=no`.

### Wiki Integration

After curation completes, `curate_wiki.py` (run by the harness on `agx-orin`) synthesizes documentation pages. The harness orchestrates multi-pass reasoning threads on `qwen2.5-coder-14b` hosted on `z170n`, executing `curate_wiki` between reasoning passes to produce final Markdown output aligned with the current Git state.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 06:32 PM EST.*
