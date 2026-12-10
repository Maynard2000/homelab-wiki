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

- **`mine_and_align_sage.py`** — Deployed by the `mine-sage-dataset.yml` playbook. It autonomously discovers candidate audio clips, runs transcript alignment, and populates the dataset directories with verified Great Sage speech.

- **`filter_pure_sage.py`** — A two-pass filter that:
  1. **Whisper transcription** — Uses `faster-whisper` (`small.en`, int8 on CPU) to transcribe every WAV in `/opt/raphael-tts-dataset/raw`. Clips must be 2.2–12 seconds long.
  2. **Regex gating** — Keeps only clips whose transcript starts with a Great Sage phrase (e.g., "notice", "confirmed", "affirmative", "analysis") and rejects any containing Rimuru noise words ("gonna", "heck", "dude", etc.).
  3. **UVR separation** — Runs `UVR-MDX-NET-Inst_HQ_3` to isolate vocals from background music/SFX.
  4. **Audio normalization** — Applies `highpass=f=85`, `afftdn=nf=-25`, `loudnorm=I=-16:TP=-1.5:LRA=7`, resamples to 32 kHz mono PCM S16LE via ffmpeg.
  5. **Manifest output** — Writes `pure_sage_manifest.json` with clip metadata and transcripts.

### Fine-Tuning Pipeline

- **`run_sage_finetune.py`** — The core training driver. It executes a 5-step process:
  1. **Dataset prep** — Copies isolated vocal stems into `train_sage/wavs/`, applies a final highpass filter, and writes a `train.list` file mapping each clip to its transcript.
  2. **Phoneme & BERT feature extraction** — Runs GPT-SoVITS's preprocessing to extract HuBERT and BERT embeddings from the text/audio pairs.
  3. **SoVITS (vocoder) fine-tuning** — Trains the S2G/S2D models in FP32 (`is_half=False`) using the pretrained `s2G2333k.pth` / `s2D2333k.pth` weights.
  4. **GPT (semantic) fine-tuning** — Trains the s1bert model using the pretrained `s1bert25hz-5kh-longer-epoch=12-step=369668.ckpt` checkpoint.
  5. **Weight export** — Saves final `.pth` and `.ckpt` files to `/opt/gpt-sovits/custom_weights`.

### Inference Services

- **`raphael-tts`** — Systemd service that serves the fine-tuned voice model for real-time TTS inference.
- **`gpt-sovits-backend`** — Systemd service exposing the GPT-SoVITS API on port `9880`. Both services are stopped during training to free the Orin Nano's unified memory, then restarted with the new weights.

---

## 3. How It Is Deployed and Wired Together

### Ansible Playbook Flow

| Playbook | Target Host | Action |
|----------|-------------|--------|
| `curate-raphael-refs.yml` | `orin-nano` | Streams WAVs from `worker-01` and reference clips from `z170n` via `scp -3` |
| `mine-sage-dataset.yml` | `orin-nano` | Deploys and runs `mine_and_align_sage.py` |
| `finetune-gpt-sovits.yml` | `orin-nano` | Stops services, runs training, restarts services |

### Data Flow

1. **Ingestion** — `curate-raphael-refs.yml` pulls raw WAV files from `worker-01` (`/opt/raphael-tts/dataset/wavs/*.wav`) and a predator reference clip from `z170n` into `orin-nano`'s `/opt/raphael-tts-dataset/raw/`.
2. **Mining** — `mine-sage-dataset.yml` deploys and executes the miner script to discover and align additional clips.
3. **Filtering** — `filter_pure_sage.py` is run manually or as part of the pipeline to produce clean, isolated Great Sage vocal stems in `/opt/raphael-tts-dataset/pure_sage/`.
4. **Training** — `finetune-gpt-sovits.yml` stops `raphael-tts` and `gpt-sovits-backend`, copies `run_sage_finetune.py` to the training directory, and executes it asynchronously (1800s timeout, 15s poll interval) with the full CUDA 12.6 `LD_LIBRARY_PATH` set.
5. **Service restart** — After training completes, both systemd services are restarted. The playbook waits up to 120 seconds for port `9880` to open, confirming the backend is serving with the new fine-tuned weights.

### Key Ports & Paths

- **Inference API**: `127.0.0.1:9880` (GPT-SoVITS backend)
- **Training logs**: `/opt/raphael-tts-dataset/train_sage/logs/raphael_sage/`
- **Final weights**: `/opt/gpt-sovits/custom_weights/`
- **Pretrained models**: `/opt/gpt-sovits/repo/GPT_SoVITS/pretrained_models/`

### Memory Management

The Orin Nano uses unified memory shared between

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 04:17 AM EST.*
