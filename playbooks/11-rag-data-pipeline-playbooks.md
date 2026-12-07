# RAG Data Pipeline Playbooks

## Overview

The RAG Data Pipeline is a multi-stage, Ansible-orchestrated system for harvesting, curating, and fine-tuning voice data to produce a custom TTS model of the Great Sage / Raphael character. It spans two worker nodes — an Alpine-based `pi4-worker-01` for raw audio harvesting and an `orin-nano` for GPU-accelerated vocal isolation, scoring, and model training. The entire pipeline is driven by Ansible playbooks stored in `homelab-iac/playbooks/` and supporting Python scripts in `homelab-iac/files/`.

---

## What Is Installed & Configured

| Component | Location | Purpose |
|---|---|---|
| `deploy_raphael_harvester.yml` | `playbooks/` | Deploys harvester scripts to `pi4-worker-01` |
| `harvest_dataset.py` | `/opt/raphael-tts/scripts/` | Downloads & silence-slices source audio |
| `curate_refs.py` | `/opt/raphael-tts-dataset/` | Scores, isolates vocals, transcribes clips |
| `filter_pure_sage.py` | `/opt/raphael-tts-dataset/` | Filters clips to Great Sage speech only |
| `run_sage_finetune.py` | `/opt/gpt-sovits/repo/` | Fine-tunes GPT-SoVITS v2 on curated clips |
| `inspect-tts-env.yml` | `playbooks/` | Fetches curation scripts from `orin-nano` for review |

---

## Stage-by-Stage Breakdown

### 1. Harvester Deployment (`deploy_raphael_harvester.yml`)

**Target:** `pi4-worker-01` (Alpine Linux), runs as `maynard` with `become: true`.

This playbook creates the directory tree under `/opt/raphael-tts/dataset/` with subdirectories `raw/` and `wavs/`. It then populates a `sources.txt` file containing base64-encoded YouTube URLs paired with comma-separated timestamp ranges (e.g., `00:03:25-00:04:45`). These ranges pinpoint Great Sage dialogue segments across multiple episodes.

The inline `harvest_dataset.py` script parses `sources.txt`, downloads audio via yt-dlp, and uses ffmpeg to silence-slice the raw audio into individual clips. Key parameters:

- **`--noise-db`**: default `-26.0` dB threshold for silence detection
- **`--min-silence`**: `0.30` seconds of silence required to trigger a cut
- **`--min-len`** / **`--max-len`**: clips must be between 1.8 and 11.0 seconds

An incremental log (`.sliced_raw.log`) tracks which clips have already been processed, making the harvester idempotent across re-runs. Output lands in `/opt/raphael-tts/dataset/wavs/` as `raphael_NNNN.wav` files.

### 2. Curation & Vocal Isolation (`curate_refs.py`)

**Target:** `orin-nano`, deployed via `curate-raphael-refs.yml`.

The playbook copies `curate_refs.py` from `homelab-iac/files/` to `/opt/raphael-tts-dataset/curate_refs.py` (owner `maynard`, mode `0755`), then executes it using a dedicated curator virtualenv (`{{ curator_venv }}/bin/python3`). The script runs with `become: false` — no root privileges needed.

**Scoring logic:** Each raw WAV is analyzed for duration, RMS energy, and SNR. The SNR is computed by comparing the 85th-percentile frame RMS (speech level) against the 15th-percentile frame RMS (noise floor) over 50 ms frames. A duration penalty penalizes clips far from the ideal ~6.5-second sweet spot. Only clips scoring in the top 25 (from those between 4.0–11.0 seconds) are shortlisted.

**Vocal stem isolation:** The shortlisted clips are fed through `audio_separator` using the `UVR-MDX-NET-Inst_HQ_3.onnx` model. This separates vocals from background music/effects, writing isolated vocal stems to `/opt/raphael-tts-dataset/isolated/`.

**Transcription:** Each isolated clip is sent via multipart HTTP POST to a local STT service at `127.0.0.1:8001` (`/v1/audio/transcriptions` endpoint, Whisper-compatible API). The returned text is used for downstream filtering.

### 3. Great Sage Speech Filtering (`filter_pure_sage.py`)

This script reads from `/opt/raphael-tts-dataset/raw/` and `/opt/raphael-tts-dataset/isolated/`, then applies two regex filters:

- **`SAGE_START_RE`** — matches clips that *begin* with Great Sage signature phrases: "notice", "answer", "confirmed", "understood", "report", "warning", "affirmative", "unique skill", "deletion of data", etc.
- **`RIMURU_NOISE_RE`** — rejects clips containing casual/human speech markers: "gonna", "wanna", "dude", "slime", "baldi", "p-ha", etc.

Clips passing both filters are copied to `/opt/raphael-tts-dataset/pure_sage/`. This ensures only in-character Great Sage dialogue reaches training.

### 4. Model Fine-Tuning (`run_sage_finetune.py`)

**Target:** `orin-nano`, operating within `/opt/gpt-sovits/repo/` using the GPT-SoVITS v2 framework.

The script hardcodes a curated clip list (8 clips with IDs and exact transcriptions). For each clip, it:

1. Locates the isolated vocal WAV in `/opt/raphael-tts-dataset/isolated/` (named `raphael_NNNN_(Vocals)_UVR-MDX-NET-Inst_HQ_3.wav`)
2. Re-encodes via ffmpeg: highpass at 80 Hz, resample to 32 kHz mono, PCM s16le
3. Writes to `/opt/raphael-tts-dataset/train_sage/wavs/sage_NNNN.wav`
4. Builds a `train.list` file in pipe-delimited format: `path|experiment_name|language|transcript`

The training pipeline then runs GPT-SoVITS v2 in five stages using pretrained models:

| Stage | Pretrained Model | Purpose |
|---|---|---|
| Phoneme/BERT extraction | `chinese-roberta-wwm-ext-large` | Tokenize text to phoneme features |
| HuBERT features | `chinese-hubert-base` | Extract self-supervised speech representations |
| S2G training | `s2G2333k.pth` | Fine-tune the semantic-to-mel generator |
| S2D training | `s2D2333k.pth` | Fine-tune the duration predictor |
| S1 training | `s1bert25hz-5kh-longer-epoch=12-step=369668.ckpt` | Train the BERT-based text encoder |

All training runs on CUDA device 0, outputs to `/opt/raphael-tts-dataset/train_sage/logs/raphael_sage/`, and final weights are deposited in `/opt/gpt-sovits/custom_weights/`.

---

## How It All Wires Together

```
pi4-worker-01                          orin-nano
┌─────────────────────┐               ┌──────────────────────────────────┐
│ harvest_dataset.py  │               │ curate_refs.py                   │
│  yt-dlp download    │─── WAVs ───▶│  SNR scoring + MDX isolation     │
│  ffmpeg silence-slice│              │  STT @ 127.0.0.1:8001           │
│  → /opt/raphael-tts/│               │  → /opt/raphael-tts-dataset/    │
│    dataset/wavs/    │               │    isolated/                     │
└─────────────────────┘               │                                  │
                                      │ filter_pure_sage.py             │
                                      │  regex filter → pure_sage/      │
                                      │                                  │
                                      │ run_sage_finetune.py            │
                                      │  GPT-SoVITS v2 fine-tune        │
                                      │  → custom_weights/              │
                                      └──────────────────────────────────┘
```

**Data flow summary:**

1. **Harvest** → raw WAVs on `pi4-worker-01`
2. **Transfer** → WAVs copied to `orin-nano:/opt/raphael-tts-dataset/raw/`
3. **Curate** → scored, isolated, transcribed on `orin-nano`
4. **Filter** → Great Sage-only clips isolated to `pure_sage/`
5. **Train** → GPT-SoVITS v2 fine-tuned, weights saved to `custom_weights/`

**Key ports & services:**

| Service | Host | Port | Role |
|---|---|---|---|
| STT (Whisper API) | `orin-nano` | `8001` | Speech-to-text transcription |
| GPT-SoVITS training | `orin-nano` | CUDA 0 | GPU model fine-tuning |

**Inspection:** The `inspect-tts-env.yml` playbook uses `ansible.builtin.fetch` to pull `curate_refs.py` and `filter_pure_sage.py` from `orin-nano:/opt/raphael-tts-dataset/` to `/tmp/orin-tts-inspect/` on the control node — useful for code review without SSH-ing into the worker.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 02:22 PM EST.*
