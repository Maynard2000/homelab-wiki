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

## 2. What Each Service/Component Does

### `filter_pure_sage.py` — Clip Discovery & Filtering

This script scans `/opt/raphael-tts-dataset/raw` for WAV files between 2.2–12 seconds. It uses **Faster Whisper** (`small.en` model, CPU int8) to transcribe each clip with word-level timestamps. Two regex gates decide whether a clip belongs to the Great Sage:

- **`SAGE_START_RE`** — matches canonical Great Sage phrases ("Notice", "Answer", "Confirmed", "Analysis complete", etc.)
- **`RIMURU_NOISE_RE`** — rejects clips containing Rimuru's casual speech patterns ("gonna", "dude", "awesome", etc.)

Surviving clips are passed through **UVR-MDX-NET-Inst_HQ_3** (an ONNX vocal separator) to isolate the vocal stem, then post-processed with `ffmpeg` (highpass at 85 Hz, FFT denoise, loudness normalization to −16 LUFS, resampled to 32 kHz mono PCM S16LE). Output lands in `/opt/raphael-tts-dataset/pure_sage` with a `pure_sage_manifest.json`.

### `mine_and_align_sage.py` — Autonomous Dataset Mining

A stricter, production-grade miner that adds acoustic fingerprinting and quality gates:

- **Duration gate**: 1.5–10.5 seconds
- **Cosine similarity gate**: compares each clip's acoustic fingerprint vector against a centroid embedding; rejects clips below a configurable `sim_gate` threshold
- **SNR/reverb gate**: requires SNR ≥ 18 dB and reverb ratio ≤ 0.58
- **Cadence gate**: strict transcription must yield confidence ≥ 0.78, ≥ 10 characters per second, and ≥ 3 words
- **Cadence normalization**: `normalize_sage_cadence()` rewrites transcripts to match Great Sage's formal speech patterns

### `run_sage_finetune.py` — 5-Step Training Pipeline

Executes the full GPT-SoVITS v2 fine-tuning sequence:

1. **Extract phonemes & BERT features** — runs G2PW (grapheme-to-phoneme) and BERT feature extraction using `chinese-roberta-wwm-ext-large` and `chinese-hubert-base` pretrained models
2. **SoVITS vocoder fine-tune** — trains the acoustic model from `s2G2333k.pth` / `s2D2333k.pth` pretrained weights
3. **GPT semantic model fine-tune** — trains the text-to-semantic-token model from `s1bert25hz-5kh-longer` checkpoint
4. **Export weights** — copies final `.pth`/`.ckpt` to `/opt/gpt-sovits/custom_weights`
5. **Restart inference** — services reload the new weights

All training runs in **FP32** (`is_half: False`) to maximize quality on the Orin Nano's unified memory.

---

## 3. How It Is Deployed and Wired Together

### Ansible Playbooks

| Playbook | Target | Key Actions |
|----------|--------|-------------|
| `mine-sage-dataset.yml` | `orin-nano` | Copies miner script, runs it in dataset venv |
| `finetune-gpt-sovits.yml` | `orin-nano` | Full train cycle (stop → prep → train → restart) |

### Deployment Flow

1. **Stop inference** — `finetune-gpt-sovits.yml` stops `raphael-tts` and `gpt-sovits-backend` systemd units to free the Orin Nano's unified memory pool for training.
2. **Copy scripts** — `run_sage_finetune.py` is pushed to `/opt/raphael-tts-dataset/train_sage/` owned by user `maynard`.
3. **Execute training** — runs via `ansible.builtin.shell` with explicit `LD_LIBRARY_PATH` pointing to CUDA 12.6 libs (cudss, cusparselt, CUPTI) under `/opt/gpt-sovits/venv`. The task uses `async: 1800` (30-minute timeout) with `poll: 15`.
4. **Restart services** — both systemd units are restarted to load fine-tuned weights.
5. **Health check** — `wait_for` confirms port `9880` on `127.0.0.1` is open within 120 seconds.

### Data Flow

```
raw/*.wav → filter_pure_sage.py → isolated/ (UVR vocals)
         → pure_sage/ (cleaned, normalized)
         → mine_and_align_sage.py → quality-gated clips
         → train_sage/wavs/ (32kHz mono, highpass)
         → run_sage_finetune.py → custom_weights/*.pth
         → gpt-sovits-backend (port 9880) serves inference
```

### Key Environment Details

- **CUDA**: 12.6 on aarch64 (Jetson Orin Nano)
- **Python**: 3.10 in `/opt/gpt-sovits/venv`
- **Pretrained models**: `gsv-v2final-pretrained` (s2G, s2D, s1bert checkpoints)
- **BERT/HuBERT**: `chinese-roberta-wwm-ext-large`, `chinese-hubert-base`
- **Training config**: `configs/s2.json` from the GPT-SoVITS repo
- **Experiment name**: `raphael_sage`
- **Logs**: `/opt/raphael-tts-dataset/train_sage/logs/raph

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 02:52 AM EST.*
