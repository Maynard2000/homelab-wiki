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

### Data Acquisition & Curation

- **`mine_and_align_sage.py`** — Deployed by the `mine-sage-dataset.yml` playbook. Runs autonomously on orin-nano to discover, harvest, and align Great Sage audio clips from source media. It uses timestamp ranges defined in a `sources.txt` manifest (episode URLs with MM:SS ranges) to slice relevant segments.

- **`filter_pure_sage.py`** — A two-pass filter that:
  1. **Whisper transcription pass**: Uses `faster-whisper` (small.en model, CPU/int8) to transcribe every WAV in `/opt/raphael-tts-dataset/raw`. Clips must match a `SAGE_START_RE` regex (lines beginning with "notice", "answer", "confirmed", "analysis", etc.) and must **not** match `RIMURU_NOISE_RE` (Rimuru's casual speech patterns like "gonna", "dude", "heck").
  2. **UVR separation pass**: Runs `UVR-MDX-NET-Inst_HQ_3` via the `audio_separator` library to isolate vocals from background music/SFX.
  3. **Normalization**: Applies ffmpeg post-processing — highpass at 85 Hz, FFT denoise, loudness normalization to −16 LUFS, resampled to 32 kHz mono PCM S16LE.
  4. Outputs a `pure_sage_manifest.json` with transcripts and file paths.

- **`curate-raphael-refs.yml`** — Streams WAV datasets from **worker-01** and reference clips from **z170n** to orin-nano via `scp -3` (three-hop transfer through the control node).

### Training Pipeline

- **`run_sage_finetune.py`** — The core 5-step training driver:
  1. Prepares a `train.list` file mapping clip IDs to exact Great Sage dialogue text.
  2. Runs GPT-SoVITS dataset preparation (phoneme extraction, BERT features, HuBERT features).
  3. Fine-tunes the **SoVITS vocoder** (s2G/s2D models) in FP32 (`is_half: False`).
  4. Fine-tunes the **GPT semantic model** (s1bert checkpoint).
  5. Exports final weights to `/opt/gpt-sovits/custom_weights`.

  All steps run with `CUDA_VISIBLE_DEVICES=0` and use pretrained models from `gsv-v2final-pretrained/`.

### Inference Services

- **`raphael-tts`** — Systemd service serving the fine-tuned TTS model.
- **`gpt-sovits-backend`** — Systemd service exposing the GPT-SoVITS inference API on port **9880**. Both services are stopped during training to free the Orin Nano's unified memory, then restarted with new weights.

---

## 3. How It Is Deployed and Wired Together

### Ansible Playbook Flow

| Playbook | Target | Action |
|----------|--------|--------|
| `curate-raphael-refs.yml` | orin-nano | Streams raw WAVs from worker-01 and z170n |
| `mine-sage-dataset.yml` | orin-nano | Deploys & runs autonomous dataset miner |
| `finetune-gpt-sovits.yml` | orin-nano | Full training + service restart |

### Deployment Details

1. **Service stop**: `finetune-gpt-sovits.yml` stops `raphael-tts` and `gpt-sovits-backend` via systemd to reclaim GPU/unified memory.

2. **Script copy**: The fine-tune script is copied from `homelab-iac/files/run_sage_finetune.py` to `/opt/raphael-tts-dataset/train_sage/` with mode 0755, owned by `maynard`.

3. **Training execution**: Runs as user `maynard` (not root) with an explicit `LD_LIBRARY_PATH` covering CUDA 12.6, cuDSS, cuSPARSELt, and NVIDIA aarch64 libs. The task uses `async: 1800` (30-minute timeout) with `poll: 15` to avoid Ansible connection timeouts during long GPU training.

4. **Service restart**: After training completes, both systemd services are restarted. The playbook then waits up to 120 seconds for port **9880** on `127.0.0.1` to confirm the backend is healthy.

### Data Flow

```
worker-01 / z170n  ──scp -3──▶  orin-nano:/opt/raphael-tts-dataset/raw/
                                         │
                              filter_pure_sage.py (Whisper + UVR)
                                         │
                                         ▼
                    /opt/raphael-tts-dataset/pure_sage/
                    /opt/raphael-tts-dataset/isolated/
                                         │
                              run_sage_finetune.py (5-step)
                                         │
                                         ▼
                    /opt/gpt-sovits/custom_weights/
                                         │
                              systemd restart (port 9880)
```

### Key Ports & Endpoints

- **9880** (`127.0.0.1`) — GPT-SoVITS inference API, used by the `raphael-tts` service for real-time voice synthesis after fine-tuning completes.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 09:50 PM EST.*
