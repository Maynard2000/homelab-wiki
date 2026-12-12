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

This script scans every WAV file in `/opt/raphael-tts-dataset/raw` and decides whether it contains the Great Sage's voice or Rimuru's. It uses **faster-whisper** (`small.en` model, CPU int8) to transcribe each clip with word-level timestamps. Two regex filters then apply:

- **`SAGE_START_RE`** — matches canonical Great Sage phrases ("Notice", "Answer", "Confirmed", "Analysis complete", etc.)
- **`RIMURU_NOISE_RE`** — rejects clips containing Rimuru's casual speech patterns ("gonna", "dude", "heck", etc.)

Clips that pass both filters are then run through **UVR-MDX-NET-Inst_HQ_3** (an ONNX-based vocal separator) to isolate the vocal stem. The isolated vocals are post-processed with `ffmpeg`: high-pass at 85 Hz, FFT denoise, loudness normalization to −16 LUFS, resampled to 32 kHz mono PCM S16LE. Output lands in `/opt/raphael-tts-dataset/pure_sage/` with a `pure_sage_manifest.json` index.

### `mine_and_align_sage.py` — The Autonomous Miner

This is the next-generation version of the filter. It adds **acoustic fingerprinting** and **strict cadence validation**:

- **Acoustic fingerprint** — extracts a vector embedding, duration, SNR (signal-to-noise ratio), and reverb ratio from each clip.
- **Cosine similarity gate** — compares each clip's fingerprint against a centroid embedding of known Great Sage audio. Clips below the similarity threshold are rejected.
- **Quality gates** — rejects clips with SNR < 18 dB, reverb ratio > 0.58, duration outside 1.5–10.5 s, transcription confidence < 0.78, or character-per-second rate < 10.
- **Cadence normalization** — applies `normalize_sage_cadence()` to align transcribed text with Great Sage's formal speech patterns.

It also supports **anchor clips** (known-good references) that bypass quality gates.

### `run_sage_finetune.py` — The Training Driver

This script orchestrates the full 5-step GPT-SoVITS v2 fine-tuning process:

1. **Dataset preparation** — copies isolated vocal stems into the training wav directory, applies high-pass filtering (80 Hz), resamples to 32 kHz mono, and generates a `train.list` file mapping each clip to its transcript.
2. **Phoneme & BERT feature extraction** — runs the GPT-SoVITS preprocessing pipeline using `chinese-roberta-wwm-ext-large` (BERT) and `chinese-hubert-base` (HuBERT) models to extract semantic and phonetic features.
3. **SoVITS (Stage 2) fine-tuning** — trains the vocoder/speaker encoder using pretrained weights `s2G2333k.pth` and `s2D2333k.pth` in FP32 (`is_half: False`).
4. **GPT (Stage 1) fine-tuning** — trains the semantic text-to-token model using pretrained checkpoint `s1bert25hz-5kh-longer-epoch=12-step=369668.ckpt`.
5. **Weight export** — saves final `.pth` and `.ckpt` files to `/opt/gpt-sovits/custom_weights`.

All training runs on CUDA device 0 with `PYTHONPATH` set to include both the repo root and `GPT_SoVITS` directory.

---

## 3. How It's Deployed and Wired Together

### Ansible Playbooks

Two playbooks in `homelab-iac/playbooks/` drive the pipeline:

**`mine-sage-dataset.yml`** — Deploys and runs the autonomous miner:
- Copies `mine_and_align_sage.py` to `/opt/raphael-tts-dataset/`
- Executes it using the dataset venv (`/opt/raphael-tts-dataset/venv/bin/python`)
- Prints mining summary to stdout

**`finetune-gpt-sovits.yml`** — Runs the full training pipeline:
- **Stops** `raphael-tts` and `gpt-sovits-backend` systemd services to free the Orin Nano's unified memory
- Ensures `/opt/raphael-tts-dataset/train_sage` exists (owned by `maynard`)
- Copies `run_sage_finetune.py` to the training directory
- Sets `LD_LIBRARY_PATH` to include CUDA 12.6 libraries (cudss, cusparselt, CUPTI, aarch64 NVIDIA libs)
- Runs the fine-tune script with `async: 1800` (30-minute timeout) and `poll: 15`
- **Restarts** both inference services with the new fine-tuned weights
- **Waits** for port `9880` on `127.0.0.1` to open (120-second timeout)

### Data Flow

```
raw/*.wav
  → filter_pure_sage.py (Whisper + regex + UVR)
    → isolated/*_Vocals_*.wav
      → mine_and_align_sage.py (fingerprint + cadence validation)
        → pure_sage/sage_*.wav + manifest
          → run_sage_finetune.py (5-step GPT-SoVITS v2 training)
            → custom_weights/*.pth + *.ckpt
              → gpt-sovits-backend restarts on :9880
```

### Memory Management

The Or

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 09:09 AM EST.*
