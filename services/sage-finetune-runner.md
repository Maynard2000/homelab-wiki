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

Only clips between 2.2–12 seconds that pass both filters are kept. Each surviving clip is then run through **UVR-MDX-NET-Inst_HQ_3** (via `audio-separator`) to isolate vocals from background music/SFX. The vocal stem is post-processed with ffmpeg (highpass at 85 Hz, FFT denoise, loudness normalization to −16 LUFS, resampled to 32 kHz mono PCM s16le) and written to `/opt/raphael-tts-dataset/pure_sage/`. A JSON manifest (`pure_sage_manifest.json`) records every curated clip with its transcript and duration.

### `mine_and_align_sage.py` — Autonomous Dataset Mining

Deployed by the `mine-sage-dataset.yml` Ansible playbook, this script runs independently on orin-nano to discover new candidate clips, align transcripts, and populate the isolated-vocal directory. It uses its own venv at `/opt/raphael-tts-dataset/venv/bin/python`.

### `run_sage_finetune.py` — Five-Step Training Pipeline

This is the core training driver. It executes five sequential steps:

| Step | Action | Key Details |
|------|--------|-------------|
| 1/5 | Extract phonemes & BERT features | Runs GPT-SoVITS dataset-prep scripts; uses Chinese RoBERTa and HuBERT pretrained models for feature extraction |
| 2/5 | (Intermediate prep) | Generates name-to-semantic TSV and name-to-text mapping files |
| 3/5 | Fine-tune SoVITS vocoder (Stage 2) | Trains the acoustic model using `s2G2333k.pth` and `s2D2333k.pth` pretrained weights; saves `.pth` checkpoints to `WEIGHTS_DIR` |
| 4/5 | (Config generation) | Writes `s1_raphael.yaml` with semantic training config |
| 5/5 | Fine-tune GPT semantic model (Stage 1) | Trains the text-to-semantic model using `s1bert25hz-5kh-longer-epoch=12-step=369668.ckpt`; saves `.ckpt` checkpoints |

The script hardcodes eight curated clip IDs (0008, 0009, 0021, 0026, 0038, 0113, 0134, 0161) with their exact transcripts. Each clip is re-processed from the isolated directory through ffmpeg (highpass 80 Hz, 32 kHz mono) into `train_sage/wavs/`, and a `train.list` file is generated mapping each WAV to its transcript text.

A notable detail: the script patches `s1_train.py` to replace `process_group_backend="nccl"` with `process_group_backend="gloo"` — necessary because the Jetson Orin Nano lacks NCCL support.

---

## 3. How It Is Deployed and Wired Together

### Ansible Playbook: `finetune-gpt-sovits.yml`

The playbook targets `orin-nano` and executes in strict order:

1. **Stop inference services** — `raphael-tts` and `gpt-sovits-backend` are stopped via `systemd` to free the Orin Nano's unified memory for training.
2. **Ensure training directory** — creates `/opt/raphael-tts-dataset/train_sage` owned by user `maynard`.
3. **Copy script** — deploys `run_sage_finetune.py` from the repo to the target.
4. **Run training** — executes the script as user `maynard` (not root) with a carefully constructed `LD_LIBRARY_PATH` pointing to CUDA 12.6 libraries, cuDSS, cuSPARSELt, and NVIDIA Tegra drivers. The task runs asynchronously with a 1800-second timeout and 15-second poll interval.
5. **Restart services** — both `gpt-sovits-backend` and `raphael-tts` are restarted to pick up the new weights.
6. **Health check** — waits up to 120 seconds for port `127.0.0.1:9880` to open, confirming the backend is serving with the fine-tuned model.

### Data Flow Summary

```
raw/*.wav
  → filter_pure_sage.py (whisper + regex + UVR)
    → isolated/*_(Vocals)_*.wav
      → run_sage_finetune.py (ffmpeg prep + train.list)
        → train_sage/wavs/*.wav
          → GPT-SoVITS s2 training → custom_weights/raphael_sage_e*.pth
          → GPT-SoVITS s1 training → custom_weights/raphael_sage-e*.ckpt
            → inference backend loads weights on port 9880
```

### Key Environment Details

- **CUDA path**: `/usr/local/cuda-12.6/` with aarch64-linux targets
- **Pretrained models**: `gsv-v2final-pretrained/` directory contains `s2G2333k.pth`, `s2D2333k.pth`, and `s1bert25hz-5kh-longer-epoch=12-step=369668.ckpt`
- **Experiment name**: `raphael_sage` — all output files are prefixed with this
- **Precision**: FP32 throughout (`is_half: False`) — no mixed-precision training on the Orin Nano
- **Ownership**: All files owned by `maynard:maynard` with mode `0755`

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 01:13 PM EST.*
