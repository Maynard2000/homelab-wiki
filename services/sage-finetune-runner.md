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

### `filter_pure_sage.py` — Voice Isolation & Filtering

This script is the quality gate. It:

- Scans all WAV files in `/opt/raphael-tts-dataset/raw`
- Transcribes each clip using **faster-whisper** (`small.en` model, CPU int8)
- Applies two regex filters:
  - **SAGE_START_RE**: matches known Great Sage phrases ("notice", "confirmed", "analysis", "unique skill", etc.)
  - **RIMURU_NOISE_RE**: rejects clips containing Rimuru's casual speech patterns ("gonna", "dude", "heck", etc.)
- Only clips that match SAGE patterns **and** contain no Rimuru noise pass through
- Runs **UVR-MDX-NET-Inst_HQ_3** (via `audio-separator`) to isolate vocals from background music/SFX
- Post-processes with ffmpeg: highpass at 85 Hz, FFT denoise, loudness normalization to -16 LUFS, resampled to 32 kHz mono PCM
- Outputs a `pure_sage_manifest.json` with transcripts and file paths

### `mine_and_align_sage.py` — Autonomous Dataset Mining

Deployed via the `mine-sage-dataset.yml` playbook. This script autonomously discovers new source audio, extracts candidate clips, and aligns transcripts to audio boundaries. It runs on orin-nano using the dataset venv at `/opt/raphael-tts-dataset/venv/bin/python`.

### `run_sage_finetune.py` — 5-Step Training Pipeline

The core training driver. It executes a sequential 5-step process:

1. **Dataset preparation** — copies isolated vocal stems into `train_sage/wavs/`, applies highpass filtering, generates a `train.list` manifest with pipe-delimited format (`path|experiment|language|transcript`)
2. **Phoneme & BERT feature extraction** — uses Chinese-RoBERTa-wwm-ext-large and Chinese-HuBERT-base pretrained models to extract semantic features
3. **SoVITS (vocoder) fine-tuning** — trains the audio generation model from pretrained weights (`s2G2333k.pth`, `s2D2333k.pth`)
4. **GPT (semantic) fine-tuning** — trains the text-to-semantic-token model from `s1bert25hz-5kh-longer-epoch=12-step=369668.ckpt`
5. **Weight export** — saves final `.pth`/`.ckpt` files to `/opt/gpt-sovits/custom_weights`

All training runs in **FP32** (`is_half: False`) on CUDA device 0, with `PYTHONPATH` set to include both the repo root and GPT_SoVITS directory.

---

## 3. How It's Deployed and Wired Together

### Ansible Playbook Flow

The pipeline is orchestrated by two playbooks targeting `orin-nano`:

**`mine-sage-dataset.yml`** (dataset preparation):
- Copies `mine_and_align_sage.py` to `/opt/raphael-tts-dataset/`
- Executes it with the dataset venv Python interpreter
- Outputs mining summary for review

**`finetune-gpt-sovits.yml`** (training execution):
1. **Stops inference services** — halts `raphael-tts` and `gpt-sovits-backend` systemd units to free the Orin Nano's unified memory for training
2. **Ensures training directory** exists at `/opt/raphael-tts-dataset/train_sage` (owned by `maynard`)
3. **Copies** `run_sage_finetune.py` into the training directory
4. **Runs training** — sets `LD_LIBRARY_PATH` to include CUDA 12.6 libraries (cudss, cusparselt, CUPTI) and executes the fine-tune script. Runs asynchronously with 1800s timeout and 15s poll interval
5. **Restarts inference** — brings `gpt-sovits-backend` and `raphael-tts` back online with the new fine-tuned weights
6. **Health check** — waits up to 120s for port `127.0.0.1:9880` to open, confirming the backend is serving

### Data Flow

```
raw/*.wav → filter_pure_sage.py → isolated/ (UVR vocals)
                                         ↓
                              pure_sage/ (cleaned, normalized)
                                         ↓
                    train_sage/wavs/ (highpass, 32kHz mono)
                                         ↓
                    train_sage/train.list (manifest)
                                         ↓
              run_sage_finetune.py → custom_weights/*.pth
                                         ↓
                    gpt-sovits-backend loads new weights
```

### Key Ports & Services

- **`gpt-sovits-backend`** — systemd service serving the inference API on `127.0.0.1:9880`
- **`raphael-tts`** — systemd service for TTS orchestration (depends on backend)
- Both are stopped during training to reclaim GPU/unified memory on the Jetson Orin Nano's shared architecture

### CUDA Library Path

The training environment requires explicit `LD_LIBRARY_PATH` configuration pointing to:
- `/opt/gpt-sovits/venv/lib/python3.10/site-packages/nvidia/cudss/lib`
- `/opt/gpt-sovits/venv/lib/python3.10/site-packages/nvidia/cusparselt/lib`
- `/usr/local/cuda/lib64`
- `/usr/local/cuda-12.6/targets

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 04:11 PM EST.*
