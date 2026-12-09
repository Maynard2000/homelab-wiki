# SAGE Fine-Tune Runner

## Overview

The SAGE Fine-Tune Runner is a two-stage pipeline that trains a custom voice model of the "Great Sage" character (from *So I'm a Spider, So What?*) using the GPT-SoVITS v2 framework. It runs entirely on the **orin-nano** node (Jetson Orin Nano) and is orchestrated via Ansible playbooks from the `homelab-iac` repository. The pipeline takes raw audio clips, filters and isolates the Great Sage's voice, prepares a training dataset, and fine-tunes both the SoVITS (vocoder) and GPT (semantic) models in FP32 precision.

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
| Fine-tune script | `/opt/raphael-tts-dataset/train_sage/run_sage_finetune.py` | Drives the 5-step training |
| Dataset miner script | `/opt/raphael-tts-dataset/mine_and_align_sage.py` | Autonomous clip discovery & alignment |
| Filter script | `filter_pure_sage.py` | Whisper-based SAGE clip filter + UVR separation |
| Systemd services | `raphael-tts`, `gpt-sovits-backend` | Inference servers (stopped during training) |
| Inference port | `127.0.0.1:9880` | GPT-SoVITS backend API endpoint |

---

## 2. What Each Service/Component Does

### `filter_pure_sage.py` — Clip Filtering & Vocal Isolation

This script scans all WAV files in `/opt/raphael-tts-dataset/raw` and applies a two-layer filter:

1. **Duration gate** — discards clips shorter than 2.2 s or longer than 12 s.
2. **Whisper transcription** — runs `faster-whisper` (`small.en`, CPU int8) with word-level timestamps and VAD filtering to get a text transcript.
3. **Regex matching** — keeps only clips whose transcript starts with a Great Sage catchphrase (e.g., *"notice"*, *"confirmed"*, *"analysis"*, *"unique skill"*) **and** contains no Rimuru colloquialisms (*"gonna"*, *"dude"*, *"awesome"*, etc.).

Surviving clips are then passed through **UVR-MDX-NET-Inst_HQ_3** (via the `audio-separator` library) to isolate the vocal stem. The vocal is post-processed with `ffmpeg`:

- High-pass at 85 Hz, FFT denoise (−25 dB), loudness-normalized to −16 LUFS / −1.5 dBTP.
- Resampled to 32 kHz mono PCM S16LE.

Output lands in `/opt/raphael-tts-dataset/pure_sage/` with a `pure_sage_manifest.json` index.

### `mine_and_align_sage.py` — Autonomous Dataset Miner

Deployed by the `mine-sage-dataset.yml` playbook, this script runs on the dataset venv (`/opt/raphael-tts-dataset/venv/bin/python`) and performs incremental clip discovery and transcript alignment against the source episode timestamps defined in `sources.txt`.

### `run_sage_finetune.py` — 5-Step Training Pipeline

This is the core training driver. It executes five sequential stages:

1. **Dataset preparation** — copies isolated vocal stems into `train_sage/wavs/`, applies an 80 Hz high-pass, resamples to 32 kHz mono, and writes a `train.list` file mapping each clip to its reference transcript.
2. **Phoneme & BERT feature extraction** — uses pretrained Chinese-RoBERTa-wwm-ext-large and Chinese-HuBERT-base models to extract semantic features.
3. **SoVITS (vocoder) fine-tuning** — trains the S2G/S2D models in FP32 (`is_half: False`) starting from the `gsv-v2final-pretrained` checkpoints (`s2G2333k.pth`, `s2D2333k.pth`).
4. **GPT (semantic) fine-tuning** — trains the S1 BERT model starting from `s1bert25hz-5kh-longer-epoch=12-step=369668.ckpt`.
5. **Weight export** — copies final `.pth` and `.ckpt` files to `/opt/gpt-sovits/custom_weights`.

All subprocesses run with `PYTHONPATH` set to include both the repo root and `GPT_SoVITS` directory, and `CUDA_VISIBLE_DEVICES=0`.

### Systemd Services

- **`raphael-tts`** — the TTS inference server that loads the fine-tuned weights and serves voice synthesis.
- **`gpt-sovits-backend`** — the GPT-SoVITS API backend listening on `127.0.0.1:9880`.

Both are **stopped** during training to free the Orin Nano's unified memory, then **restarted** afterward with the new weights.

---

## 3. How It Is Deployed and Wired Together

### Ansible Playbooks

| Playbook | Target Host | Role |
|----------|-------------|------|
| `mine-sage-dataset.yml` | `orin-nano` | Copies & runs the dataset miner |
| `finetune-gpt-sovits.yml` | `orin-nano` | Full training pipeline |

### Deployment Flow (`finetune-gpt-sovits.yml`)

1. **Stop services** — `systemd` stops `raphael-tts` and `gpt-sovits-backend` to free GPU/unified memory.
2. **Ensure directories** — creates `/opt/raphael-tts-dataset/train_sage` owned by `maynard`.
3. **Copy script** — deploys `run_sage_finetune.py` from `homelab-iac/files/` to the training directory.
4. **Run training** — executes the script via the GPT-SoVITS venv with an explicit `LD_LIBRARY_PATH` covering CUDA 12.6 shared libraries (cudss, cusparselt, CUPTI, aarch64 NVIDIA libs). The task runs **async** with a 1800-second timeout and 15-second poll interval.
5. **Restart services** — restarts both `gpt-sovits-backend` and `raphael-tts` to load the new weights.
6. **Health check** — waits up to 120 seconds for port `9880` on `127.0.0.1` to open, confirming the backend is serving.

### Data Flow Summary

```
raw/*.wav
  → filter_pure_sage.py (Whisper + regex + UVR + ffmpeg)
    → pure_sage/*.wav + manifest.json
      → run_sage_finetune.py (5-step GPT-SoVITS v2 training)
        → /opt/gpt-sovits/custom_weights/*.pth, *.ckpt
          → raphael-tts / gpt-sovits-backend (inference

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 01:05 PM EST.*
