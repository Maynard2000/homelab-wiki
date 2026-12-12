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

This script scans every WAV file in the raw dataset directory and decides whether it contains the Great Sage's voice or Rimuru's. It uses **faster-whisper** (a small English model running on CPU with INT8 quantization) to transcribe each clip with word-level timestamps. Two regex filters then apply:

- **`SAGE_START_RE`** — matches canonical Great Sage opening phrases ("Notice", "Answer", "Confirmed", "Analysis complete", etc.)
- **`RIMURU_NOISE_RE`** — rejects clips containing Rimuru's casual speech patterns ("gonna", "dude", "awesome", etc.)

Clips that pass both filters are then run through **UVR-MDX-NET-Inst_HQ_3** (a source separation model) to isolate the vocal stem from background music/SFX. The isolated vocal is post-processed with `ffmpeg`: high-pass filtering at 85 Hz, FFT denoising, loudness normalization to −16 LUFS, resampled to 32 kHz mono PCM S16LE. Results are written to `/opt/raphael-tts-dataset/pure_sage/` with a JSON manifest.

### `mine_and_align_sage.py` — The Autonomous Miner

This is the next-generation version of the filter. It adds **acoustic fingerprinting** and **strict cadence validation**:

- Extracts an acoustic fingerprint (embedding vector, SNR, reverb ratio, duration) from each isolated clip
- Computes **cosine similarity** against a centroid embedding of known Great Sage clips
- Rejects clips below a similarity gate, below 18 dB SNR, or above 0.58 reverb ratio
- Runs **strict transcription** with confidence scoring — rejects clips below 0.78 average confidence
- Validates **cadence**: characters-per-second ≥ 10 and word count ≥ 3
- Applies `normalize_sage_cadence()` to enforce the Great Sage's formal speech patterns

This script is deployed and executed via the `mine-sage-dataset.yml` Ansible playbook.

### `run_sage_finetune.py` — The Training Driver

This script orchestrates a **5-step fine-tuning pipeline** using GPT-SoVITS v2 pretrained weights:

1. **Dataset preparation** — copies isolated vocals, applies high-pass filtering, generates a `train.list` file mapping WAV paths to transcripts
2. **Phoneme & BERT feature extraction** — uses Chinese-RoBERTa-wwm-ext-large for text encoding and Chinese-HuBERT-base for audio features
3. **SoVITS (vocoder) training** — fine-tunes the acoustic model (`s2G2333k.pth` → custom weights)
4. **GPT (semantic) training** — fine-tunes the language model (`s1bert25hz` checkpoint)
5. **Weight export** — copies final `.pth`/`.ckpt` files to `/opt/gpt-sovits/custom_weights/`

All training runs in **FP32 precision** (`is_half: False`) on a single GPU (`_CUDA_VISIBLE_DEVICES=0`).

---

## 3. How It Is Deployed and Wired Together

### Ansible Playbooks

| Playbook | Target | Key Actions |
|----------|--------|-------------|
| `finetune-gpt-sovits.yml` | `orin-nano` | Stop services → copy script → run training → restart services |
| `mine-sage-dataset.yml` | `orin-nano` | Copy miner script → execute → display summary |

### Deployment Flow

1. **Service shutdown** — The playbook stops `raphael-tts` and `gpt-sovits-backend` systemd units to free the Orin Nano's unified memory for training
2. **Script delivery** — `run_sage_finetune.py` is copied to `/opt/raphael-tts-dataset/train_sage/` owned by user `maynard`
3. **Training execution** — Runs asynchronously (up to 1800s timeout, polled every 15s) with explicit `LD_LIBRARY_PATH` pointing to CUDA 12.6 libraries on aarch64
4. **Service restart** — Both inference services are restarted with the new fine-tuned weights
5. **Health check** — Waits up to 120s for port `9880` on `127.0.0.1` to open, confirming the backend is serving

### Data Flow

```
raw/*.wav → filter_pure_sage.py → isolated/ (UVR vocals)
                                → pure_sage/ (cleaned, normalized)
mine_and_align_sage.py → acoustic fingerprinting + cadence validation
run_sage_finetune.py → train_sage/wavs/ → 5-step GPT-SoVITS training
                     → custom_weights/*.pth (deployed to inference)
```

### Key Environment Details

- **Node**: `orin-nano` (Jetson Orin Nano, aarch64, CUDA 12.6)
- **User**: `maynard` (non-root for training; `become: true` for service management)
- **Python**: 3.10 in `/opt/gpt-sovits/venv`
- **Pretrained models**: `gsv-v2final-pretrained/` (s2G, s2D, s1bert checkpoints)
- **BERT/HuBERT**: `chinese-roberta-wwm-ext-large`, `chinese-hubert-base`

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **TTS**

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 04:41 PM EST.*
