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

This script scans every WAV file in `/opt/raphael-tts-dataset/raw` and decides whether it contains the Great Sage's voice or Rimuru's. It uses **faster-whisper** (a small.en model running on CPU with INT8 quantization) to transcribe each clip with word-level timestamps. Two regex filters then apply:

- **`SAGE_START_RE`** — matches canonical Great Sage phrases ("Notice", "Answer", "Confirmed", "Analysis complete", etc.)
- **`RIMURU_NOISE_RE`** — rejects clips containing Rimuru's casual speech patterns ("gonna", "dude", "awesome", etc.)

Clips that pass both filters are then run through **UVR-MDX-NET-Inst_HQ_3** (an ONNX-based source separation model) to isolate the vocal stem. The isolated vocals are post-processed with FFmpeg: high-pass at 85 Hz, FFT denoise, loudness normalization to −16 LUFS, resampled to 32 kHz mono PCM S16LE. Results are written to `/opt/raphael-tts-dataset/pure_sage/` with a JSON manifest.

### `mine_and_align_sage.py` — The Autonomous Miner

This is the more sophisticated, production-grade version of the filter. It adds several quality gates beyond simple regex matching:

- **Acoustic fingerprinting** — extracts a vector embedding, duration, SNR (signal-to-noise ratio), and reverb ratio from each clip
- **Cosine similarity gating** — compares each clip's embedding against a centroid of known Great Sage clips; rejects anything below a configurable similarity threshold
- **SNR & reverb rejection** — clips must have SNR ≥ 18 dB and reverb ratio ≤ 0.58
- **Strict transcription** — uses a stricter transcription pass requiring average confidence ≥ 0.78, characters-per-second ≥ 10.0, and at least 3 words
- **Cadence normalization** — applies `normalize_sage_cadence()` to align transcribed text with the Great Sage's formal speech patterns

Anchor clips (manually verified) bypass the similarity and quality gates.

### `run_sage_finetune.py` — The Training Driver

This script orchestrates a **5-step fine-tuning pipeline** using GPT-SoVITS v2 pretrained weights:

1. **Dataset preparation** — copies isolated vocals into the training wav directory, applies high-pass filtering at 80 Hz, resamples to 32 kHz mono, and generates a `train.list` file mapping each clip to its transcript
2. **Phoneme & BERT feature extraction** — uses Chinese-RoBERTa-wwm-ext-large for BERT features and Chinese-HuBERT-base for HuBERT features
3. **SoVITS (vocoder) fine-tuning** — trains the S2G (generator) and S2D (discriminator) models from pretrained checkpoints (`s2G2333k.pth`, `s2D2333k.pth`)
4. **GPT (semantic) fine-tuning** — trains the S1 BERT-based model from `s1bert25hz-5kh-longer-epoch=12-step=369668.ckpt`
5. **Weight export** — saves final `.pth` and `.ckpt` files to `/opt/gpt-sovits/custom_weights`

All training runs in **FP32 precision** (`is_half: False`) on CUDA device 0.

---

## 3. How It Is Deployed and Wired Together

### Ansible Playbooks

Two playbooks in `homelab-iac` orchestrate the pipeline:

**`mine-sage-dataset.yml`** deploys and runs the autonomous miner:
- Copies `mine_and_align_sage.py` to `/opt/raphael-tts-dataset/`
- Executes it using the dataset-specific venv at `/opt/raphael-tts-dataset/venv/bin/python`
- Prints the mining summary to stdout

**`finetune-gpt-sovits.yml`** runs the full training pipeline:
- **Stops** `raphael-tts` and `gpt-sovits-backend` systemd services to free the Orin Nano's unified memory
- Ensures the training directory exists (owned by `maynard`)
- Copies `run_sage_finetune.py` to the training directory
- Sets `LD_LIBRARY_PATH` to include CUDA 12.6 libraries (cudss, cusparselt, CUPTI) and NVIDIA aarch64 paths
- Runs the fine-tune script with `async: 1800` (30-minute timeout) and `poll: 15`
- **Restarts** both inference services after training completes
- Waits up to 120 seconds for port `9880` to open on `127.0.0.1`

### Data Flow

```
raw/ (mixed audio WAVs)
  │
  ├─► filter_pure_sage.py ──► pure_sage/ (cleaned, manifest JSON)
  │
  └─► mine_and_align_sage.py ──► isolated/ (UVR-separated vocals)
                                        │
                                        ▼
                              run_sage_finetune.py
                                        │
                                        ▼
                              train_sage/wavs/ (32kHz mono)
                              train_sage/train.list
                              train_sage/logs/raphael_sage/
                                        │
                                        ▼
                              custom_weights/ (.pth, .ckpt)
                                        │
                                        ▼
                              gpt-sovits-backend (port 9880)
                              raphael-tts (inference)
```

### Key Ports

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 09:48 PM EST.*
