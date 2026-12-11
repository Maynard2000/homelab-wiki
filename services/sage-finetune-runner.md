# SAGE Fine-Tune Runner

## Overview

The SAGE Fine-Tune Runner is a two-stage pipeline that trains a custom voice model of the "Great Sage" character (from *So I'm a Spider, So What?*) using the GPT-SoVITS v2 framework. It runs entirely on the **`orin-nano`** node (Jetson Orin Nano) and is orchestrated via Ansible playbooks from the `homelab-iac` repository. The pipeline takes raw audio clips, filters and isolates the Great Sage's voice, prepares a training dataset, and fine-tunes both the SoVITS (vocoder) and GPT (semantic) models in FP32 precision.

---

## 1. What Is Installed and Configured

| Component | Path / Location | Purpose |
|-----------|----------------|---------|
| GPT-SoVITS repo | `/opt/gpt-sovits/repo/GPT_SoVITS` | Upstream model code & pretrained weights |
| Python venv | `/opt/gpt-sovits/venv` | Isolated Python 3.10 env with CUDA 12.6 libs |
| Custom weights output | `/opt/gpt-sovits/custom_weights` | Trained `.pth` and `.ckpt` files |
| Raw dataset | `/opt/raphael-tts-dataset/raw` | Source WAV clips (mixed audio) |
| Isolated vocals | `/opt/raphael-tts-dataset/isolated` | UVR-separated vocal stems |
| Pure SAGE clips | `/opt/raphael-tts-dataset/pure_sage` | Filtered, cleaned Great Sage-only audio |
| Training directory | `/opt/raphael-tts-dataset/train_sage` | Prepared wavs, logs, and config YAMLs |
| Fine-tune script | `run_sage_finetune.py` | Drives the 5-step training |
| Dataset miner script | `mine_and_align_sage.py` | Autonomous clip discovery & alignment |
| Filter script | `filter_pure_sage.py` | Whisper-based SAGE clip filter + UVR separation |
| Systemd services | `raphael-tts`, `gpt-sovits-backend` | Inference servers (stopped during training) |
| Inference port | `127.0.0.1:9880` | GPT-SoVITS backend API endpoint |

---

## 2. What Each Component Does (Plain English)

### `filter_pure_sage.py` — The Gatekeeper

Scans every WAV in `/opt/raphael-tts-dataset/raw` and decides whether it contains the Great Sage's voice. It uses **Faster-Whisper** (`small.en` model, CPU int8) to transcribe each clip, then applies two regex filters:

- **`SAGE_START_RE`** — the transcript must begin with a known Great Sage phrase (e.g., "Notice", "Answer", "Confirmed", "Analysis complete").
- **`RIMURU_NOISE_RE`** — the transcript must *not* contain Rimuru's casual speech patterns ("gonna", "dude", "heck", etc.).

Clips that pass both filters are then run through **UVR-MDX-NET-Inst_HQ_3** (a neural source-separation model) to isolate the vocal stem from background music/SFX. The isolated vocal is post-processed with `ffmpeg` (high-pass at 85 Hz, FFT denoise, loudness normalization to −16 LUFS, resampled to 32 kHz mono PCM) and saved to `/opt/raphael-tts-dataset/pure_sage`. A JSON manifest (`pure_sage_manifest.json`) records every curated clip with its transcript and duration.

### `mine_and_align_sage.py` — The Autonomous Miner

A more rigorous, quality-gated version of the filter. It adds several acoustic checks before accepting a clip:

- **Duration gate**: 1.5–10.5 seconds only.
- **Cosine similarity gate**: the clip's acoustic fingerprint (embedding vector) must be close enough to the SAGE centroid.
- **SNR / reverb gate**: signal-to-noise ratio ≥ 18 dB and reverb ratio ≤ 0.58.
- **Cadence gate**: Whisper transcription confidence ≥ 0.78, characters-per-second ≥ 10, and at least 3 words.

Clips that fail any gate are rejected with a reason code (`dur`, `sim`, `reverb`, `cadence`). Accepted clips are isolated, trimmed, transcribed with strict confidence, and cadence-normalized.

### `run_sage_finetune.py` — The Training Driver

Orchestrates a **5-step fine-tuning pipeline** using GPT-SoVITS v2 pretrained weights:

1. **Dataset prep** — copies isolated vocals into `train_sage/wavs`, writes a `train.list` file mapping each WAV to its transcript text.
2. **Phoneme & BERT feature extraction** — runs the GPT-SoVITS data preparation script to extract HuBERT features and BERT token embeddings.
3. **SoVITS (vocoder) fine-tuning** — trains the S2G/S2D models in FP32 (`is_half: False`) on the GPU.
4. **GPT (semantic) fine-tuning** — trains the S1 BERT-based text-to-semantic-token model.
5. **Weight export** — copies final `.pth` and `.ckpt` files to `/opt/gpt-sovits/custom_weights`.

All steps run under the `orin-nano`'s single CUDA device with `PYTHONPATH` pointed at the GPT-SoVITS repo.

---

## 3. How It Is Deployed and Wired Together

### Ansible Playbooks

Two playbooks in `homelab-iac` drive the pipeline:

**`mine-sage-dataset.yml`**
- Copies `mine_and_align_sage.py` to `orin-nano`.
- Executes it with the dataset venv (`/opt/raphael-tts-dataset/venv/bin/python`).
- Prints the mining summary to stdout.

**`finetune-gpt-sovits.yml`**
- **Stops** `raphael-tts` and `gpt-sovits-backend` systemd services to free the Orin Nano's unified memory for training.
- Ensures the training directory exists (owned by `maynard`).
- Copies `run_sage_finetune.py` to the node.
- Runs the fine-tune script via `/bin/bash` with explicit `LD_LIBRARY_PATH` for CUDA 12.6 shared libraries (cudss, cusparselt, CUPTI). The task uses `async: 1800` (30-minute timeout) with `poll: 15`.
- **Restarts** both inference services after training completes.
- **Waits** for port `9880` on `127.0.0.1` to open (120-second timeout), confirming the backend is serving with the new weights.

### Data Flow

```
raw/*.wav
  → filter_pure_sage.py (Whisper + regex + UVR)
    → pure_sage/sage_*.wav + manifest.json
  → mine_and_align_sage.py (acoustic gates + strict alignment)
    → isolated/*.wav (quality-verified)
  → run_sage_finetune.py (ffmpeg prep → train.list)
    → train_sage/wavs/sage_*.wav
    → 5-step GPT-SoVITS v2 training (FP32)
      → custom_weights/*.pth, *.ckpt
  → systemd restart → inference on :9880
```

### Key Ports & Services

- **`raphael-tts`** — systemd unit serving the TTS inference API.
- **`gpt-sovits-backend`** — systemd unit exposing the GPT-SoVITS backend on `127.0.0.1:9880`.
- Both are stopped during training and restarted afterward with the updated weights.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| T

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 06:37 AM EST.*
