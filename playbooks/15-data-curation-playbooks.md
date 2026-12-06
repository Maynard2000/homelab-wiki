# Data Curation & Dataset Playbooks

## Overview

This section documents the automated pipeline for building and maintaining the **Raphael TTS voice dataset** — a collection of audio clips curated, cleaned, and prepared for fine-tuning a GPT-SoVITS voice model. The pipeline runs on the **orin-nano** host and is orchestrated via Ansible playbooks from the `homelab-iac` repository.

---

## 1. What Is Installed & Configured

| Component | Location | Purpose |
|-----------|----------|---------|
| Dataset root | `/opt/raphael-tts-dataset/` | Top-level directory for all dataset artifacts |
| Python venv | `/opt/raphael-tts-dataset/venv/` | Dedicated virtualenv for curation scripts |
| Raw audio | `/opt/raphael-tts-dataset/raw/` | Source `.wav` files before any processing |
| Isolated stems | `/opt/raphael-tts-dataset/isolated/` | Vocal stems extracted by MDX separation |
| Curated output | `/opt/raphael-tts-dataset/curated/` | Final cleaned clips ready for training |
| Pure Sage output | `/opt/raphael-tts-dataset/pure_sage/` | Character-specific "Great Sage" clips |
| Training set | `/opt/raphael-tts-dataset/train_sage/` | Prepared clips + `train.list` for GPT-SoVITS |
| STT service | `127.0.0.1:8001` | Local speech-to-text API (OpenAI-compatible `/v1/audio/transcriptions`) |
| GPT-SoVITS repo | `/opt/gpt-sovits/repo/` | Voice cloning / TTS fine-tuning framework |
| GPT-SoVITS venv | `/opt/gpt-sovits/venv/bin/python3` | Python environment for training |
| Custom weights | `/opt/gpt-sovits/custom_weights/` | Exported fine-tuned model checkpoints |

---

## 2. What Each Script Does (Plain English)

### `curate_refs.py` — General Reference Clip Curator

1. **Pre-screens** all raw `.wav` files by duration (4–11 s) and signal-to-noise ratio (SNR), scoring each clip with a formula that penalizes durations far from 6.5 s (`score = snr_db − dur_penalty`).
2. **Shortlists** the top 25 highest-scoring clips.
3. **Isolates vocals** using the `UVR-MDX-NET-Inst_HQ_3` model via the `audio_separator` library, discarding instrumental stems.
4. **Transcribes** each isolated vocal clip by POSTing it to the local STT service on port **8001** using a hand-built multipart/form-data request.
5. Outputs curated clips to `/opt/raphael-tts-dataset/curated/`.

### `filter_pure_sage.py` — Great Sage Character Clip Filter

1. **Duration gate**: keeps only clips between 2.2–12.0 seconds.
2. **Local transcription** using `faster-whisper` (`small.en` model, CPU int8) with word-level timestamps and VAD filtering.
3. **Regex matching**: clips must start with a "Great Sage" keyword (e.g., *notice*, *confirmed*, *analysis*, *unique skill*) and must **not** contain casual/Rimuru-style language (*gonna*, *dude*, *slime*, etc.).
4. **Vocal isolation** via the same MDX model, then **ffmpeg cleanup**: highpass at 85 Hz, FFT denoise, loudness normalization to −16 LUFS, resampled to 32 kHz mono PCM s16le.
5. Outputs to `/opt/raphael-tts-dataset/pure_sage/` with a `pure_sage_manifest.json` listing each clip's file path, duration, and transcript.

### `run_sage_finetune.py` — GPT-SoVITS Fine-Tuning Driver

1. **Prepares training data**: copies 8 hand-picked isolated vocal clips into `train_sage/wavs/`, applies highpass at 80 Hz, resamples to 32 kHz mono, and writes a `train.list` file in GPT-SoVITS format (`path|speaker|language|text`).
2. **Runs a 5-step pipeline** inside the GPT-SoVITS repo using the dedicated venv (`/opt/gpt-sovits/venv/bin/python3`):
   - Extract phonemes & BERT features
   - Prepare semantic tokens
   - Train the S2 (semantic-to-mel) model
   - Train the S1 (text-to-semantic) model
   - Export final weights to `/opt/gpt-sovits/custom_weights/`
3. Uses pretrained models from `gsv-v2final-pretrained/` (s2G, s2D, s1bert checkpoints) plus Chinese RoBERTa and HuBERT base models as feature extractors.

### `mine_and_align_sage.py` — Autonomous Dataset Miner

Deployed and executed via the `mine-sage-dataset.yml` playbook. Runs inside the dataset venv to autonomously discover and align additional Great Sage clips beyond the curated set.

---

## 3. How It Is Deployed & Wired Together

### Ansible Playbooks

| Playbook | Target Host | What It Does |
|----------|-------------|--------------|
| `curate-raphael-refs.yml` | `orin-nano` | Copies `curate_refs.py` to the dataset root (owner: `maynard`, mode `0755`), then executes it via the curator venv. Displays top 5 curated clips from stdout. |
| `mine-sage-dataset.yml` | `orin-nano` | Copies `mine_and_align_sage.py` from the playbook's `scripts/` directory, runs it with the dataset venv, and prints the mining summary. |
| `inspect-tts-env.yml` | `orin-nano` | **Fetches** `curate_refs.py` and `filter_pure_sage.py` from the host to `/tmp/orin-tts-inspect/` for local inspection — a read-only audit playbook. |

### Data Flow

```
raw/*.wav
    │
    ├─► curate_refs.py ──► pre-screen (SNR + duration)
    │                         │
    │                    top 25 shortlist
    │                         │
    │                    MDX vocal isolation ──► isolated/
    │                         │
    │                    STT @ 127.0.0.1:8001
    │                         │
    │                    curated/
    │
    ├─► filter_pure_sage.py ──► duration gate (2.2–12s)
    │                            faster-whisper transcription
    │                            regex: SAGE_START_RE ✓ / RIMURU_NOISE_RE ✗
    │                               │
    │                          MDX vocal isolation ──► isolated/
    │                               │
    │                          ffmpeg cleanup (highpass, denoise, loudnorm)
    │                               │
    │                          pure_sage/ + manifest.json
    │
    └─► run_sage_finetune.py ──► select 8 clips from isolated/
                                  ffmpeg → train_sage/wavs/
                                  write train.list
                                  GPT-SoVITS 5-step training
                                  custom_weights/
```

### Key Technical Details

- **Vocal separation model**: `UVR-MDX-NET-Inst_HQ_3.onnx` loaded via the `audio_separator` Python library. Both curation scripts share the same model and output to the `isolated/` directory.
- **Audio normalization**: All final clips are resampled to **32 kHz, mono, 16-bit PCM** — the format GPT-SoVITS expects.
- **STT integration**: `curate_refs.py` uses a raw `urllib.request` POST to `http://127.0.0.1:8001/v1/audio/transcriptions` (OpenAI-compatible API). `filter_pure_sage.py` instead uses `faster-whisper` locally on CPU with int8 quantization — no network dependency.
- **Ownership**: Files are deployed as user `maynard` with mode `0755`.
- **No systemd units**: The pipeline is entirely Ansible-driven — scripts are copied and executed on demand, not run as persistent services. The only persistent service is the STT API on port 8001.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 13:37 UTC.*
