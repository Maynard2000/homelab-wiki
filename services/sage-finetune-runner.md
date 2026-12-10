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

### Data Pipeline Scripts

- **`filter_pure_sage.py`** — Scans all WAV files in `/opt/raphael-tts-dataset/raw`, transcribes each with `faster-whisper` (small.en model, CPU/int8), and applies two regex gates:
  - **SAGE_START_RE**: the clip must begin with a known Great Sage phrase (e.g., "notice", "confirmed", "analysis", "unique skill").
  - **RIMURU_NOISE_RE**: the clip must *not* contain Rimuru's casual speech patterns ("gonna", "dude", "heck", etc.).
  - Clips passing both filters (duration 2.2–12 s) are then run through **UVR-MDX-NET-Inst_HQ_3** to isolate the vocal stem. The vocal is post-processed with `ffmpeg` (highpass 85 Hz, FFT denoise, loudness normalization to −16 LUFS, resampled to 32 kHz mono PCM S16LE) and written to `/opt/raphael-tts-dataset/pure_sage/`. A `pure_sage_manifest.json` records all curated clips with transcripts.

- **`mine_and_align_sage.py`** — Deployed by the `mine-sage-dataset.yml` playbook. Performs autonomous clip discovery and strict transcript alignment against the dataset root.

- **`run_sage_finetune.py`** — The core training driver. It:
  1. Copies and re-processes 8 verified Great Sage clips from the isolated directory into `/opt/raphael-tts-dataset/train_sage/wavs/` (highpass 80 Hz, 32 kHz mono).
  2. Writes a `train.list` file mapping each WAV to its transcript text.
  3. Runs a **5-step GPT-SoVITS v2 pipeline** in FP32 (`is_half: False`):
     - **[1/5]** Extract phonemes & BERT features (using `chinese-roberta-wwm-ext-large` and `chinese-hubert-base` pretrained models).
     - **[2/5]** Fine-tune the SoVITS vocoder (s2G/s2D models, pretrained from `gsv-v2final-pretrained`).
     - **[3/5]** Fine-tune the GPT semantic model (s1bert25hz checkpoint).
     - **[4/5]** Export final weights.
     - **[5/5]** Copy trained `.pth`/`.ckpt` files to `/opt/gpt-sovits/custom_weights`.

### Systemd Services

- **`raphael-tts`** — The TTS inference server that serves synthesized speech.
- **`gpt-sovits-backend`** — The GPT-SoVITS model backend API, listening on `127.0.0.1:9880`. Both services are **stopped** during training to free the Orin Nano's unified memory, then **restarted** with the newly trained weights afterward.

---

## 3. How It Is Deployed and Wired Together

### Ansible Playbooks

| Playbook | Target Host | Role |
|----------|-------------|------|
| `mine-sage-dataset.yml` | `orin-nano` | Copies and runs the dataset miner |
| `finetune-gpt-sovits.yml` | `orin-nano` | Full fine-tune pipeline |

### Deployment Flow

1. **Dataset mining** (`mine-sage-dataset.yml`):
   - Copies `mine_and_align_sage.py` to `/opt/raphael-tts-dataset/`.
   - Executes it with the dataset venv (`/opt/raphael-tts-dataset/venv/bin/python`).
   - Outputs mining summary for review.

2. **Fine-tuning** (`finetune-gpt-sovits.yml`):
   - **Stops** `raphael-tts` and `gpt-sovits-backend` systemd services to free GPU memory.
   - Ensures the training directory exists (owned by `maynard`).
   - Copies `run_sage_finetune.py` to the training directory.
   - Sets `LD_LIBRARY_PATH` to include CUDA 12.6 libraries (cudss, cusparselt, CUPTI) and NVIDIA aarch64 libs.
   - Runs the fine-tune script **asynchronously** (1800 s timeout, 15 s poll interval) as the non-root user.
   - **Restarts** both inference services with the new weights.
   - **Waits** up to 120 s for port `9880` on `127.0.0.1` to confirm the backend is healthy.

### Data Flow Summary

```
raw/*.wav
  → filter_pure_sage.py (Whisper + regex + UVR + ffmpeg)
    → pure_sage/*.wav + manifest.json
      → run_sage_finetune.py (5-step GPT-SoVITS v2 FP32)
        → custom_weights/*.pth, *.ckpt
          → gpt-sovits-backend restarts on :9880
```

All operations run on **orin-nano** under the `maynard` user account, with the GPT-SoVITS venv providing Python 3.10 and CUDA 12.6 dependencies on the ARM64 Jetson platform.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 07:20 PM EST.*
