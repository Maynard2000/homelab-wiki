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

## 2. What Each Service/Component Does

### Dataset Mining (`mine_and_align_sage.py`)

Deployed by the `mine-sage-dataset.yml` playbook, this script autonomously discovers candidate Great Sage clips from source media, transcribes them using `faster-whisper` (small.en model, CPU/int8), and aligns transcripts to audio segments. It writes a structured manifest of verified clips.

### Voice Filtering (`filter_pure_sage.py`)

This script applies a two-regex gate to raw WAV files:

- **SAGE_START_RE** — matches clips beginning with canonical Great Sage phrases ("notice", "confirmed", "analysis", "unique skill", etc.)
- **RIMURU_NOISE_RE** — rejects clips containing Rimuru's casual speech patterns ("gonna", "dude", "heck", etc.)

Clips passing both filters (duration 2.2–12 s) are run through **UVR-MDX-NET-Inst_HQ_3** (vocal separation), then post-processed with ffmpeg: highpass at 85 Hz, FFT denoise, loudness normalization (−16 LUFS), resampled to 32 kHz mono PCM S16LE. Output lands in `/opt/raphael-tts-dataset/pure_sage/` with a JSON manifest.

### Fine-Tuning Pipeline (`run_sage_finetune.py`)

A five-step FP32 training driver:

1. **Phoneme & BERT feature extraction** — extracts HuBERT and Chinese-RoBERTa-wwm-ext-large embeddings
2. **SoVITS (S2) vocoder fine-tune** — trains on isolated vocal stems using pretrained `s2G2333k.pth` / `s2D2333k.pth`
3. **GPT (S1) semantic model fine-tune** — trains on BERT features using pretrained `s1bert25hz-5kh-longer` checkpoint
4. **Weight consolidation** — copies final `.pth`/`.ckpt` to `/opt/gpt-sovits/custom_weights`
5. **Config generation** — writes inference-ready YAML configs

The script hardcodes 8 verified Great Sage clips with exact transcripts, resamples each from the isolated directory, and writes a `train.list` for GPT-SoVITS ingestion.

### Inference Services

- **`gpt-sovits-backend`** — systemd unit serving the GPT-SoVITS API on `127.0.0.1:9880`
- **`raphael-tts`** — systemd unit wrapping the TTS pipeline for Raphael's voice output

Both are stopped during training to free the Orin Nano's unified memory, then restarted with the new fine-tuned weights.

---

## 3. How It Is Deployed and Wired Together

### Ansible Playbook Flow

| Playbook | Target | Key Action |
|----------|--------|------------|
| `mine-sage-dataset.yml` | `orin-nano` | Copies miner script, runs dataset discovery |
| `finetune-gpt-sovits.yml` | `orin-nano` | Stops services, runs training, restarts |

### Deployment Sequence

1. **Stop inference** — `finetune-gpt-sovits.yml` stops `raphael-tts` and `gpt-sovits-backend` via systemd to reclaim GPU/unified memory.
2. **Deploy script** — Copies `run_sage_finetune.py` to `/opt/raphael-tts-dataset/train_sage/` (owner: `maynard`, mode 0755).
3. **Execute training** — Runs the script with `LD_LIBRARY_PATH` pointing to CUDA 12.6 libs (cudss, cusparselt, CUPTI) inside the venv. Executed asynchronously (1800 s timeout, 15 s poll interval) as user `maynard` (not root).
4. **Restart inference** — Restarts both systemd units with new weights.
5. **Health check** — Waits up to 120 s for port `9880` on `127.0.0.1` to open.

### Data Flow

```
Raw WAVs → filter_pure_sage.py → UVR separation → ffmpeg normalize
    → /opt/raphael-tts-dataset/pure_sage/
    → run_sage_finetune.py (resample + train.list)
    → GPT-SoVITS S2 + S1 training (FP32)
    → /opt/gpt-sovits/custom_weights/
    → gpt-sovits-backend serves on :9880
```

### Key Environment Details

- **CUDA path**: `/usr/local/cuda-12.6/` (aarch64-linux target)
- **PYTHONPATH**: Set to `/opt/gpt-sovits/repo` + `GPT_SoVITS` subdirectory
- **Precision**: FP32 (`is_half: False`) — required for Orin Nano's 8 GB unified memory
- **Pretrained models**: Located under `/opt/gpt-sovits/repo/GPT_SoVITS/pretrained_models/` (gsv-v2final-pretrained, chinese-roberta-wwm-ext-large, chinese-hubert-base)

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 06:52 AM EST.*
