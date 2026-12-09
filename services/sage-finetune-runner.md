# SAGE Fine-Tune Runner

## Overview

The SAGE Fine-Tune Runner is a two-stage pipeline that trains a custom voice model of the "Great Sage" character (from *So I'm a Spider, So What?*) using the GPT-SoVITS v2 framework. It runs entirely on the **orin-nano** node (Jetson Orin Nano) and is orchestrated via Ansible playbooks from the `homelab-iac` repository. The pipeline takes raw audio clips, filters and isolates the Great Sage's voice, prepares a training dataset, and fine-tunes both the SoVITS (vocoder) and GPT (semantic) models in FP32 precision.

---

## 1. What Is Installed and Configured

| Component | Path / Location | Purpose |
|-----------|----------------|---------|
| GPT-SoVITS repo | `/opt/gpt-sovits/repo/GPT_SoVITS` | Upstream model code and pretrained weights |
| Python venv | `/opt/gpt-sovits/venv` | Isolated Python 3.10 environment with CUDA 12.6 libs |
| Custom weights output | `/opt/gpt-sovits/custom_weights` | Trained `.pth` and `.ckpt` files land here |
| Raw dataset | `/opt/raphael-tts-dataset/raw` | Source WAV clips (mixed audio) |
| Isolated vocals | `/opt/raphael-tts-dataset/isolated` | UVR-separated vocal stems |
| Pure SAGE clips | `/opt/raphael-tts-dataset/pure_sage` | Filtered, cleaned Great Sage-only audio |
| Training directory | `/opt/raphael-tts-dataset/train_sage` | Prepared wavs, logs, and config YAMLs |
| Fine-tune script | `/opt/raphael-tts-dataset/train_sage/run_sage_finetune.py` | Deployed by Ansible; drives the 5-step training |
| Dataset miner script | `/opt/raphael-tts-dataset/mine_and_align_sage.py` | Autonomous clip discovery and alignment |
| Systemd services | `raphael-tts`, `gpt-sovits-backend` | Inference servers (stopped during training, restarted after) |
| Inference port | `127.0.0.1:9880` | GPT-SoVITS backend API endpoint |

---

## 2. What Each Service and Component Does

### `filter_pure_sage.py` — Voice Filtering & Isolation

This script scans every WAV in `/opt/raphael-tts-dataset/raw`, transcribes each clip using **faster-whisper** (`small.en` model, CPU int8), and applies two regex gates:

- **`SAGE_START_RE`** — the clip must begin with a canonical Great Sage phrase (e.g., "notice", "confirmed", "analysis", "announcement").
- **`RIMURU_NOISE_RE`** — the clip must *not* contain Rimuru's casual speech patterns ("gonna", "dude", "heck", etc.).

Clips that pass both gates (and are 2.2–12 seconds long) are then run through **UVR-MDX-NET-Inst_HQ_3** via the `audio-separator` library to isolate the vocal stem. The vocal is post-processed with ffmpeg:

- High-pass filter at 85 Hz
- FFT denoise (`afftdn=nf=-25`)
- Loudness normalization (`loudnorm=I=-16:TP=-1.5:LRA=7`)
- Resampled to 32 kHz mono PCM S16LE

Output lands in `/opt/raphael-tts-dataset/pure_sage/` with a `pure_sage_manifest.json` recording each clip's transcript and duration.

### `run_sage_finetune.py` — 5-Step Training Pipeline

Deployed by the `finetune-gpt-sovits.yml` playbook, this script drives the full GPT-SoVITS v2 fine-tune in FP32 (`is_half: False`):

1. **Dataset prep** — copies curated clips from the isolated directory, applies high-pass filtering, resamples to 32 kHz mono, and writes a `train.list` manifest with clip IDs, text transcripts, and language tags.
2. **Phoneme & BERT feature extraction** — runs GPT-SoVITS's preprocessing to extract HuBERT and Chinese-RoBERTa embeddings.
3. **SoVITS (S2) training** — fine-tunes the vocoder/decoder using pretrained weights `s2G2333k.pth` and `s2D2333k.pth`.
4. **GPT (S1) training** — fine-tunes the semantic model using the BERT checkpoint `s1bert25hz-5kh-longer-epoch=12-step=369668.ckpt`.
5. **Weight export** — final `.pth` and `.ckpt` files are written to `/opt/gpt-sovits/custom_weights`.

The script sets `PYTHONPATH` to include both the repo root and `GPT_SoVITS` directory, and runs all subprocesses from within the GPT-SoVITS working directory.

### `mine_and_align_sage.py` — Autonomous Dataset Miner

Deployed by `mine-sage-dataset.yml`, this script autonomously discovers new Great Sage clips, aligns transcripts, and populates the dataset. It runs under the dataset-specific venv at `/opt/raphael-tts-dataset/venv/bin/python`.

---

## 3. How It Is Deployed and Wired Together

### Ansible Playbook Flow

The pipeline is orchestrated by two playbooks targeting `orin-nano`:

**`mine-sage-dataset.yml`** (dataset preparation):
- Copies `mine_and_align_sage.py` to the dataset root
- Executes it under the dataset venv
- Outputs a mining summary

**`finetune-gpt-sovits.yml`** (training):
1. **Stops** `raphael-tts` and `gpt-sovits-backend` systemd services to free the Orin Nano's unified memory
2. Ensures the training directory exists (owned by `maynard`)
3. Copies `run_sage_finetune.py` to the training directory
4. Runs the fine-tune script with explicit `LD_LIBRARY_PATH` pointing to CUDA 12.6 libraries (cudss, cusparselt, CUPTI) and NVIDIA aarch64 drivers — executed as an async task (1800s timeout, 15s poll)
5. **Restarts** both inference services with the new fine-tuned weights
6. **Waits** for port `9880` on `127.0.0.1` to open (120s timeout), confirming the backend is live

### Data Flow

```
raw/*.wav
  → filter_pure_sage.py (Whisper + UVR + ffmpeg)
    → pure_sage/ (cleaned clips + manifest)
      → run_sage_finetune.py (dataset prep → S2 → S1 → export)
        → /opt/gpt-sovits/custom_weights/
          → gpt-sovits-backend restarts on :9880
```

### Key Ports & Services

- **`raphael-tts`** — systemd unit for the TTS inference server
- **`gpt-sovits-backend`** — systemd unit serving the GPT-SoVITS API on `127.0.0.1:9880`
- Both are stopped during training and restarted afterward with updated weights

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 12:41 AM EST.*
