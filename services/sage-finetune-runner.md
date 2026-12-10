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

### Data Acquisition & Filtering

- **`filter_pure_sage.py`** — Scans all WAVs in `/opt/raphael-tts-dataset/raw`, transcribes each with `faster-whisper` (small.en model), and applies two regex gates:
  - **SAGE_START_RE**: keeps only clips that begin with canonical Great Sage phrases ("notice", "answer", "confirmed", "analysis", etc.)
  - **RIMURU_NOISE_RE**: rejects clips containing Rimuru's casual speech patterns ("gonna", "dude", "heck", etc.)
  - Duration filter: 2.2–12.0 seconds only.
  - Matched clips are passed through **UVR-MDX-NET-Inst_HQ_3** (vocal separator) to strip background music/noise, then normalized via ffmpeg (highpass 85 Hz, FFT denoise, loudness-normalized to −16 LUFS, resampled to 32 kHz mono PCM). Output lands in `/opt/raphael-tts-dataset/pure_sage/` with a JSON manifest.

- **`mine_and_align_sage.py`** — Deployed by the `mine-sage-dataset.yml` playbook. Performs autonomous clip discovery and strict transcript alignment against the dataset venv (`/opt/raphael-tts-dataset/venv`).

### Fine-Tuning Pipeline

- **`run_sage_finetune.py`** — The core training driver. It executes a 5-step process:
  1. **Dataset prep** — Copies isolated vocal stems, applies highpass filtering, resamples to 32 kHz mono, and writes a `train.list` manifest mapping each clip to its transcript.
  2. **Phoneme & BERT feature extraction** — Uses Chinese-RoBERTa-wwm-ext-large and Chinese-HuBERT-base pretrained models to extract semantic features.
  3. **SoVITS (vocoder) fine-tuning** — Trains the S2G/S2D models in FP32 (`is_half: False`) starting from `gsv-v2final-pretrained` checkpoints.
  4. **GPT (semantic) fine-tuning** — Trains the S1 BERT-based model from the `s1bert25hz-5kh-longer` checkpoint.
  5. **Weight export** — Final `.pth` and `.ckpt` files are written to `/opt/gpt-sovits/custom_weights`.

  The script runs with `async: 1800` (30-minute timeout) and polls every 15 seconds.

### Inference Services

- **`raphael-tts`** — Systemd unit serving the TTS inference API.
- **`gpt-sovits-backend`** — Systemd unit exposing the GPT-SoVITS backend on `127.0.0.1:9880`. Both services are **stopped** during training to free the Orin Nano's unified memory, then **restarted** with the new fine-tuned weights afterward.

---

## 3. How It Is Deployed and Wired Together

### Ansible Playbook Flow

| Playbook | Target Host | Action |
|----------|-------------|--------|
| `curate-raphael-refs.yml` | `orin-nano` | Streams WAVs from `worker-01` and reference clips from `z170n` via `scp -3` |
| `mine-sage-dataset.yml` | `orin-nano` | Deploys and runs the dataset miner script |
| `finetune-gpt-sovits.yml` | `orin-nano` | Stops services, runs training, restarts services |

### Data Flow

1. **Source collection**: `curate-raphael-refs.yml` pulls raw WAVs from `worker-01` (`/opt/raphael-tts/dataset/wavs/`) and predator reference clips from `z170n` (`/opt/raphael-train/work/refs/`) to `orin-nano` via three-hop SCP (`scp -3`).
2. **Filtering**: `filter_pure_sage.py` processes raw clips → Whisper transcription → regex gating → UVR separation → ffmpeg normalization → `pure_sage/` output.
3. **Mining**: `mine_and_align_sage.py` discovers and aligns additional clips autonomously.
4. **Training**: `finetune-gpt-sovits.yml` stops `raphael-tts` and `gpt-sovits-backend`, sets `LD_LIBRARY_PATH` for CUDA 12.6 aarch64 libs, runs `run_sage_finetune.py` (async, 1800s timeout), then restarts both services and waits for port `9880` to open (120s timeout).

### Key Ports & Services

- **`127.0.0.1:9880`** — GPT-SoVITS inference API (localhost only)
- **Systemd units**: `raphael-tts`, `gpt-sovits-backend` — managed via `ansible.builtin.systemd` with state `stopped` → `restarted`

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 03:32 PM EST.*
