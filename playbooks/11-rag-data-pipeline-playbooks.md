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

The playbook copies `curate_refs.py` from `homelab-iac/files/` to `/opt/raphael-tts-dataset/curate_refs.py` (owned by `maynard`, mode `0755`), then executes it inside a dedicated virtualenv (`{{ curator_venv }}/bin/python3`). The script runs in three phases:

**Phase A — Pre-screening.** All `*.wav` files in `/opt/raphael-tts-dataset/raw/` are analyzed for duration and signal-to-noise ratio (SNR). The SNR is computed by comparing the 85th-percentile frame RMS (speech level) against the 15th-percentile frame RMS (noise floor) over 50 ms windows. A duration penalty is applied: clips between 4.5–9.5 s are penalized proportionally to their distance from 6.5 s; clips outside that range receive a flat penalty of 15.0. The top 25 clips by score are shortlisted.

**Phase B — Vocal stem isolation.** The shortlisted clips are fed through the `audio_separator` library using the `UVR-MDX-NET-Inst_HQ_3.onnx` model. This extracts the vocal stem from each clip, writing isolated vocals to `/opt/raphael-tts-dataset/isolated/`.

**Phase C — STT transcription.** Each isolated clip is sent via multipart HTTP POST to a local Whisper-compatible speech-to-text service at `127.0.0.1:8001/v1/audio/transcriptions`. The returned transcript text is used downstream for content filtering.

After execution, the playbook prints the top 5 curated reference clips via `ansible.builtin.debug`.

### 3. Great Sage Speech Filtering (`filter_pure_sage.py`)

This script operates on the isolated clips in `/opt/raphael-tts-dataset/isolated/` and applies two regex filters:

- **`SAGE_START_RE`** — matches transcripts that begin with Great Sage's characteristic speech patterns: `"notice"`, `"answer"`, `"confirmed"`, `"understood"`, `"report"`, `"warning"`, `"affirmative"`, `"negative"`, `"request confirmed"`, `"acquisition"`, `"analysis"`, `"announcement"`, `"unique skill"`, `"extra skill"`, `"skills"`, `"attained"`, `"creating"`, `"deletion of data"`, `"receiving thought"`, `"judging from"`, `"signs of life"`, `"the magic of"`, `"the energy has"`, `"it appears"`.
- **`RIMURU_NOISE_RE`** — rejects clips containing casual/human speech markers: `"i'm"`, `"gonna"`, `"wanna"`, `"dude"`, `"yeah"`, `"slime"`, `"baldi"`, and similar informal language.

Clips that pass both filters are copied to `/opt/raphael-tts-dataset/pure_sage/`.

### 4. Model Fine-Tuning (`run_sage_finetune.py`)

**Target:** `orin-nano`, runs from `/opt/gpt-sovits/repo/` using the venv at `/opt/gpt-sovits/venv/bin/python3`.

This script fine-tunes **GPT-SoVITS v2** on a hand-curated set of 8 Great Sage clips (IDs `0008`, `0009`, `0021`, `0026`, `0038`, `0113`, `0134`, `0161`). Each clip's isolated vocal WAV is:

1. Copied from `/opt/raphael-tts-dataset/isolated/raphael_NNNN_(Vocals)_UVR-MDX-NET-Inst_HQ_3.wav`
2. Re-processed via ffmpeg: highpass at 80 Hz, resampled to 32 kHz mono, encoded as `pcm_s16le`
3. Written to `/opt/raphael-tts-dataset/train_sage/wavs/sage_NNNN.wav`

A `train.list` file is generated mapping each WAV to its transcript text. The fine-tuning pipeline then runs five steps using GPT-SoVITS pretrained models:

| Step | Purpose | Key Pretrained Assets |
|---|---|---|
| 1/5 | Extract phonemes & BERT features | `chinese-roberta-wwm-ext-large`, `chinese-hubert-base` |
| 2–5 | S1/S2 model training | `s2G2333k.pth`, `s2D2333k.pth`, `s1bert25hz-5kh-longer-epoch=12-step=369668.ckpt` |

Training output lands in `/opt/raphael-tts-dataset/train_sage/logs/raphael_sage/`, with final weights copied to `/opt/gpt-sovits/custom_weights/`.

---

## How It All Wires Together

```
pi4-worker-01                          orin-nano
─────────────                          ─────────
deploy_raphael_harvester.yml           curate-raphael-refs.yml
  │                                      │
  ├─ yt-dlp download                    ├─ curate_refs.py
  ├─ ffmpeg silence-slice               │   ├─ SNR pre-screen (top 25)
  │   → /opt/raphael-tts/dataset/wavs/  │   ├─ UVR-MDX-NET vocal isolation
  │                                      │   ├─ STT @ 127.0.0.1:8001
  │                                      │   → /opt/raphael-tts-dataset/isolated/
  │                                      │
  │                                      ├─ filter_pure_sage.py
  │                                      │   → /opt/raphael-tts-dataset/pure_sage/
  │                                      │
  │                                      ├─ run_sage_finetune.py
  │                                      │   ├─ ffmpeg normalize → train_sage/wavs/
  │                                      │   ├─ GPT-SoVITS v2 fine-tune (5 steps)
  │                                      │   → /opt/gpt-sovits/custom_weights/
  │                                      │
inspect-tts-env.yml ─── fetch ──────── curate_refs.py, filter_pure_sage.py
                                        → /tmp/orin-tts-inspect/
```

The `inspect-tts-env.yml` playbook provides a read-only audit path: it uses `ansible.builtin.fetch` to pull `curate_refs.py` and `filter_pure_sage.py` from `orin-nano`'s `/opt/raphael-tts-dataset/` to the control node's `/tmp/orin-tts-inspect/` for code review without SSH-ing into the worker.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 09:36 AM EST.*
