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

This script scans every WAV file in `/opt/raphael-tts-dataset/raw` and decides whether it contains the Great Sage's voice or Rimuru's. It uses **faster-whisper** (`small.en` model, int8 on CPU) to transcribe each clip with word-level timestamps. Two regex filters then apply:

- **`SAGE_START_RE`** — matches canonical Great Sage phrases ("Notice…", "Answer…", "Confirmed…", "Deletion of data…", etc.)
- **`RIMURU_NOISE_RE`** — rejects clips containing Rimuru's casual speech patterns ("gonna", "dude", "heck", "awesome", etc.)

Clips that pass both filters are then run through **UVR-MDX-NET-Inst_HQ_3** (an ONNX-based source separation model) to isolate vocals from background music/SFX. The resulting vocal stem is post-processed with `ffmpeg`: high-pass at 85 Hz, FFT denoise, loudness normalization to −16 LUFS, resampled to 32 kHz mono PCM. Output lands in `/opt/raphael-tts-dataset/pure_sage/` with a JSON manifest.

### `mine_and_align_sage.py` — The Autonomous Miner

This is the evolved, stricter version of the filter. It adds several quality gates beyond simple text matching:

- **Acoustic fingerprinting** — extracts a vector embedding, duration, SNR, and reverb ratio from each clip
- **Cosine similarity gate** — compares the fingerprint against a centroid of known Great Sage clips; rejects clips below a similarity threshold
- **SNR/reverb gate** — rejects clips with SNR below 18 dB or reverb ratio above 0.58
- **Strict transcription** — uses a stricter transcription pass requiring average confidence ≥ 0.78, characters-per-second ≥ 10, and at least 3 words
- **Cadence normalization** — applies `normalize_sage_cadence()` to align transcript text with the Great Sage's formal speech patterns

Anchor clips bypass the similarity/SNR gates (they are ground-truth references). Duration is constrained to 1.5–10.5 seconds.

### `run_sage_finetune.py` — The Training Driver

This script orchestrates the full 5-step GPT-SoVITS v2 fine-tuning process:

1. **Dataset preparation** — copies isolated vocal stems into the training wav directory, applies high-pass filtering, resamples to 32 kHz mono, and writes a `train.list` file mapping each clip to its transcript text
2. **Phoneme & BERT feature extraction** — runs the SoVITS data preparation pipeline using Chinese-RoBERTa-wwm-ext-large for BERT features and Chinese-HuBERT-base for HuBERT features
3. **SoVITS (vocoder) fine-tuning** — trains the acoustic model (s2G/s2D) in FP32 precision using pretrained weights from `gsv-v2final-pretrained`
4. **GPT (semantic) fine-tuning** — trains the text-to-semantic-token model using the s1bert checkpoint
5. **Weight export** — copies final `.pth` and `.ckpt` files to `/opt/gpt-sovits/custom_weights`

All training runs with `is_half=False` (FP32) and `CUDA_VISIBLE_DEVICES=0`.

---

## 3. How It's Deployed and Wired Together

### Ansible Playbooks

Two playbooks in `homelab-iac` drive the pipeline:

**`mine-sage-dataset.yml`**
- Targets `orin-nano`
- Copies `mine_and_align_sage.py` to `/opt/raphael-tts-dataset/`
- Executes it with the dataset venv Python
- Prints the mining summary to stdout

**`finetune-gpt-sovits.yml`**
- Targets `orin-nano` with `become: true`
- **Stops** `raphael-tts` and `gpt-sovits-backend` systemd services to free the Orin Nano's unified memory for training
- Ensures the training directory exists (owned by `maynard`)
- Copies `run_sage_finetune.py` to the training directory
- Runs the fine-tuning script via `/bin/bash` with explicit `LD_LIBRARY_PATH` pointing to CUDA 12.6 libraries (cudss, cusparselt, CUPTI, and NVIDIA aarch64 libs)
- Uses `async: 1800` (30-minute timeout) with `poll: 15` (checks every 15 seconds)
- **Restarts** both inference services after training completes
- **Waits** for port `9880` on `127.0.0.1` to open (120-second timeout) confirming the backend is healthy

### Data Flow

```
raw/*.wav
  → filter_pure_sage.py (Whisper + regex + UVR)
    → pure_sage/sage_*.wav + manifest.json
  → mine_and_align_sage.py (fingerprint + similarity + strict transcription)
    → isolated/*.wav (quality-gated vocal stems)
      → run_sage_finetune.py (5-step GPT-SoVITS v2 training)
        → custom_weights/*.pth + *.ckpt
          → gpt-sovits-backend restarts on :9880 with new weights
```

### Memory Management

The Orin Nano uses unified memory (CPU + GPU share the same pool). The playbook explicitly stops inference services before training to prevent OOM (Out of Memory) conditions during the FP32 training pass, then restarts them afterward.

---

## Learning Corner:

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 10:21 AM EST.*
