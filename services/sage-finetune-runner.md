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

Only clips between 2.2–12 seconds that pass both filters are kept. Each surviving clip is then run through **UVR-MDX-NET-Inst_HQ_3** (via `audio-separator`) to isolate vocals from background music/SFX. The vocal stem is post-processed with ffmpeg (highpass at 85 Hz, FFT denoise, loudness normalization to −16 LUFS) and saved to `/opt/raphael-tts-dataset/pure_sage/`. A JSON manifest (`pure_sage_manifest.json`) records all curated clips with transcripts and durations.

### `run_sage_finetune.py` — Five-Step Training Pipeline

This is the core training orchestrator. It executes five sequential steps:

| Step | Action | Details |
|------|--------|---------|
| 1/5 | Extract phonemes & BERT features | Runs GPT-SoVITS data preparation using chinese-roberta-wwm-ext-large for BERT and chinese-hubert-base for HuBERT |
| 2/5 | Fine-tune SoVITS (vocoder) | Trains the SoVITS model for 10 epochs in FP32, saving weights to `custom_weights/` |
| 3/5 | Fine-tune GPT semantic model | Trains the GPT (s1) model for 10 epochs in FP32 |
| 4/5 | Collect weights | Globs for latest `raphael_sage_e*.pth` (SoVITS) and `raphael_sage-e*.ckpt` (GPT) |
| 5/5 | Write inference config | Generates an inference YAML pointing to the custom weights and pretrained BERT/HuBERT models |

The script hardcodes 8 specific clips (IDs 0008–0161) with their exact transcripts. Each clip is re-processed from the isolated directory with ffmpeg (highpass 80 Hz, 32 kHz mono PCM) into `train_sage/wavs/`, and a `train.list` file is generated mapping paths to speaker and language.

**Key configuration detail:** The script patches `s1_train.py` to replace `process_group_backend="nccl"` with `"gloo"` — necessary because the Jetson Orin Nano lacks NCCL support for multi-GPU communication.

### `mine-sage-dataset.yml` — Autonomous Dataset Mining

An Ansible playbook that copies `mine_and_align_sage.py` to the orin-nano and executes it using a dedicated dataset venv (`/opt/raphael-tts-dataset/venv/bin/python`). This discovers new Great Sage clips from source material and aligns transcripts automatically.

### `finetune-gpt-sovits.yml` — Training Orchestration

The master Ansible playbook that ties everything together:

1. **Stops inference services** (`raphael-tts`, `gpt-sovits-backend`) to free the Orin Nano's unified memory
2. **Ensures training directory** exists with correct ownership (`maynard:maynard`)
3. **Copies** `run_sage_finetune.py` to the target
4. **Runs training** asynchronously (30-minute timeout, 15-second poll interval) with full CUDA library paths exported in `LD_LIBRARY_PATH`
5. **Restarts services** after training completes
6. **Waits for port 9880** to confirm the backend is back online (120-second timeout)

---

## 3. How It Is Deployed and Wired Together

### Deployment Flow

```
homelab-iac/playbooks/finetune-gpt-sovits.yml
  └─ copies files/run_sage_finetune.py → orin-nano:/opt/raphael-tts-dataset/train_sage/
  └─ executes via: /opt/gpt-sovits/venv/bin/python3 run_sage_finetune.py
```

### Data Flow

```
raw/*.wav
  → filter_pure_sage.py (whisper + regex + UVR separation)
  → pure_sage/sage_*.wav + isolated/raphael_*_(Vocals)_*.wav
  → run_sage_finetune.py (ffmpeg resample → train_sage/wavs/)
  → GPT-SoVITS training (s2 SoVITS + s1 GPT)
  → custom_weights/raphael_sage_e*.pth + raphael_sage-e*.ckpt
  → inference config written → services restarted on port 9880
```

### Ports and Services

| Service | Port | Role |
|---------|------|------|
| `gpt-sovits-backend` | 9880 | TTS inference API serving the fine-tuned model |
| `raphael-tts` | — | Higher-level TTS wrapper (restarts alongside backend) |

### Key Environment Details

- **CUDA libraries** are loaded from `/usr/local/cuda-12.6/` and pip-installed NVIDIA packages (cudss, cusparselt)
- **Training runs in FP32** (`is_half: False`) — no mixed precision, suitable for the Orin Nano's 8 GB unified memory
- **Async execution** with `async: 1800` prevents Ansible timeout during the ~10–20 minute training run
- **Pretrained models** used as starting points: `s2G2333k.pth`, `s2D2333k.pth`, and `s1bert25hz-5kh-longer-epoch=12-step=369668.ckpt` from the `gsv-v2final-pretrained` bundle

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 01:05 PM EST.*
