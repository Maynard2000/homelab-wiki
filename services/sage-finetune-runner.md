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
| Training directory | `/opt/raphael-tts-dataset/train_sage` | Prepared wavs, logs, and config YAMLs |
| Fine-tune script | `/opt/raphael-tts-dataset/train_sage/run_sage_finetune.py` | Deployed by Ansible; drives the 5-step training |
| Dataset miner script | `/opt/raphael-tts-dataset/mine_and_align_sage.py` | Autonomous clip discovery and alignment |
| Systemd services | `raphael-tts`, `gpt-sovits-backend` | Inference servers (stopped during training, restarted after) |
| Inference port | `127.0.0.1:9880` | GPT-SoVITS backend API endpoint |

---

## 2. What Each Service and Component Does

### `filter_pure_sage.py` — Voice Filtering & Isolation

This script scans all WAV files in `/opt/raphael-tts-dataset/raw`, transcribes them using **faster-whisper** (small.en model, CPU/int8), and applies two regex filters:

- **`SAGE_START_RE`** — matches lines that begin with canonical Great Sage phrases ("notice", "answer", "confirmed", "analysis", etc.)
- **`RIMURU_NOISE_RE`** — rejects clips containing Rimuru's casual speech patterns ("gonna", "dude", "slime", etc.)

Only clips between 2.2–12 seconds that pass both filters are kept. Each surviving clip is then run through **UVR-MDX-NET-Inst_HQ_3** (via `audio-separator`) to isolate vocals from background music/SFX. The vocal stem is post-processed with ffmpeg (highpass at 85 Hz, FFT denoise, loudness normalization to −16 LUFS) and written to `/opt/raphael-tts-dataset/pure_sage/`. A JSON manifest (`pure_sage_manifest.json`) records every curated clip with its transcript and duration.

### `mine_and_align_sage.py` — Autonomous Dataset Miner

Deployed by the `mine-sage-dataset.yml` Ansible playbook, this script runs on orin-nano using a dedicated dataset venv (`/opt/raphael-tts-dataset/venv/bin/python`). It discovers new source clips, aligns transcripts, and populates the isolated vocal directory so the fine-tune pipeline always has fresh material.

### `run_sage_finetune.py` — Five-Step Training Pipeline

This is the core training driver. It executes five sequential steps, all in FP32 (`is_half: False`):

| Step | Action | Key Details |
|------|--------|-------------|
| **1/5** | Extract phonemes & BERT features | Runs GPT-SoVITS dataset prep using `chinese-roberta-wwm-ext-large` for BERT and `chinese-hubert-base` for HuBERT features. Produces `name2text.txt` and `name2semantic.tsv` in the experiment log directory. |
| **2/5** | Fine-tune SoVITS (Stage 2) vocoder | Uses pretrained `s2G2333k.pth` and `s2D2333k.pth` as starting weights. Trains on the prepared wav list. Saves intermediate `.pth` checkpoints to `/opt/gpt-sovits/custom_weights/`. |
| **3/5** | Fine-tune SoVITS (Stage 2) discriminator | Continues discriminator training from the same pretrained base. |
| **4/5** | Prepare GPT semantic config | Generates `s1_raphael.yaml` pointing at the semantic TSV and phoneme text files produced in step 1. Patches `s1_train.py` to replace `process_group_backend="nccl"` with `"gloo"` (required on single-GPU Jetson without NCCL). |
| **5/5** | Fine-tune GPT semantic model | Trains for 10 epochs using pretrained `s1bert25hz-5kh-longer-epoch=12-step=369668.ckpt`. Saves `.ckpt` checkpoints to the custom weights directory. |

After training, the script locates the latest `.pth` (SoVITS) and `.ckpt` (GPT) files by modification time and writes an inference config YAML referencing the pretrained BERT and HuBERT base paths alongside the new custom weights.

### Data Preparation Inside `run_sage_finetune.py`

Before training begins, the script processes eight hardcoded clips (IDs `0008` through `0161`). Each isolated vocal file from `/opt/raphael-tts-dataset/isolated/` is re-encoded via ffmpeg to 32 kHz mono PCM S16LE with an 80 Hz highpass filter, then written to `/opt/raphael-tts-dataset/train_sage/wavs/`. A `train.list` file is generated mapping each wav path to the experiment name `raphael_sage`, language `en`, and the exact transcript text.

---

## 3. How It Is Deployed and Wired Together

### Ansible Orchestration

Two playbooks in `homelab-iac` coordinate the full workflow:

**`mine-sage-dataset.yml`** — Runs first to populate fresh vocal data:

1. Copies `mine_and_align_sage.py` to `/opt/raphael-tts-dataset/` (mode `0755`).
2. Executes it with the dataset venv Python.
3. Prints the mining summary from stdout.

**`finetune-gpt-sovits.yml`** — Runs the training pipeline:

1. **Stops inference services** (`raphael-tts`, `gpt-sovits-backend`) via `systemd` to free the Orin Nano's unified memory for training.
2. **Ensures** the training directory exists (owner `maynard`, mode `0755`).
3. **Copies** `run_sage_finetune.py` from the repo's `files/` directory to the training directory.
4. **Runs** the training script as user `maynard` (not root) with a carefully constructed `LD_LIBRARY_PATH` that includes CUDA 12.6 libraries, NVIDIA cuDSS, cuSPARSE, and Tegra-specific paths. The task runs asynchronously with a 1800-second timeout and 15-second polling interval.
5. **Restarts** both `gpt-sovits-backend` and `raphael-tts` systemd services so inference picks up the new fine-tuned weights.
6. **Waits** for port `127.0.0.1:9880` to open (up to 120 seconds), confirming the backend is healthy.

### Runtime Environment

| Aspect | Detail |
|--------|--------|
| CUDA version | 12.6 (aarch64) |
| Precision | FP32 throughout (`is_half: False`) |
| GPU visibility | Single device (`_CUDA_VISIBLE_DEVICES: 0`) |
| Process group backend | `gloo` (patched from `nccl` for single-GPU Jetson) |
| Python | 3.10 from `/opt/gpt-sovits/venv` |
| PYTHONPATH | Set to include both `/opt/gpt-sovits/repo` and `GPT_SoVITS` subdirectory |
| Audio format | 32 kHz, mono, PCM S16LE WAV |
| Pretrained models used | `s2G2333k.pth`, `s2D2333k.pth`, `s1bert25hz-5kh-longer-epoch=12-step=369668.ckpt`, `chinese-roberta-wwm-ext-large`, `chinese-hubert-base` |

### Data Flow Summary

```
Raw WAVs (/raw)
  → filter_pure_sage.py (whisper + regex + UVR separation)
    → Isolated vocals (/isolated)
      → run_sage_finetune.py (ffmpeg re-encode → train.list)
        → Training wavs (/train_sage/wavs)
          → Step 1: BERT/HuBERT feature extraction
          → Steps 2-3: SoVITS vocoder + discriminator fine-tune
          → Steps 4-5: GPT semantic fine-tune
            → Custom weights (/opt/gpt-sovits/custom_weights)
              → Inference config YAML
                → gpt-sovits-backend restart on :9880
```

The entire pipeline is self-contained on orin-nano, requires no external GPU nodes, and integrates cleanly with the existing systemd service lifecycle — stopping inference during training and restarting it automatically once new weights are available.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 03:35 PM EST.*
