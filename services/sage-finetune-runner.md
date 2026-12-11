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

This script scans every WAV file in the raw dataset directory and decides whether it contains the Great Sage's voice or Rimuru's. It uses a two-pronged approach:

- **Whisper transcription** (`faster-whisper` with the `small.en` model on CPU/INT8) converts each clip to text.
- **Regex matching** checks for Great Sage signature phrases (e.g., "Notice," "Confirmed," "Analysis complete") via `SAGE_START_RE`, while rejecting clips containing Rimuru-era colloquialisms ("gonna," "dude," "awesome") via `RIMURU_NOISE_RE`.
- Clips that pass are run through **UVR-MDX-NET-Inst_HQ_3** (a source separation model) to isolate vocals from background music/SFX.
- The isolated vocal stem is then cleaned with `ffmpeg`: highpass at 85 Hz, FFT denoise, loudness normalization to −16 LUFS, resampled to 32 kHz mono PCM S16LE.
- Output lands in `/opt/raphael-tts-dataset/pure_sage/` with a `pure_sage_manifest.json` index.

### `mine_and_align_sage.py` — The Autonomous Miner

This is the evolved, stricter version of the filter. It adds quality gates beyond simple text matching:

- **Acoustic fingerprinting**: extracts a feature vector, duration, SNR, and reverb ratio from each clip.
- **Cosine similarity gate**: compares each clip's fingerprint against a centroid of known Great Sage clips; rejects clips below the similarity threshold.
- **SNR/reverb gate**: requires SNR ≥ 18 dB and reverb ratio ≤ 0.58 for non-anchor clips.
- **Strict transcription & cadence check**: uses `transcribe_strict()` to get word-level confidence; rejects clips with average confidence < 0.78, character-per-second rate < 10, or fewer than 3 words.
- **Duration gate**: only keeps clips between 1.5 s and 10.5 s.

This multi-layer filtering ensures only high-quality, unmistakably Great Sage audio enters the training set.

### `run_sage_finetune.py` — The Training Driver

This script orchestrates the full 5-step fine-tuning process:

1. **Dataset preparation**: copies isolated vocal stems into the training wav directory, applies a highpass filter at 80 Hz, resamples to 32 kHz mono, and writes a `train.list` file mapping each clip to its transcript.
2. **Phoneme & BERT feature extraction**: runs GPT-SoVITS's data preparation pipeline using Chinese-RoBERTa-wwm-ext-large for BERT features and Chinese-HuBERT-base for HuBERT features.
3. **SoVITS (vocoder) fine-tuning**: trains the S2G and S2D models starting from pretrained checkpoints (`s2G2333k.pth`, `s2D2333k.pth`) in FP32 (`is_half: False`).
4. **GPT (semantic) fine-tuning**: trains the S1 BERT-based model starting from `s1bert25hz-5kh-longer-epoch=12-step=369668.ckpt`.
5. **Weight export**: copies final `.pth` and `.ckpt` files to `/opt/gpt-sovits/custom_weights/`.

All steps run with `CUDA_VISIBLE_DEVICES=0` on the Orin Nano's GPU.

---

## 3. How It's Deployed and Wired Together

### Ansible Playbooks

Two playbooks in `homelab-iac/playbooks/` drive the pipeline:

**`mine-sage-dataset.yml`** — Dataset mining:
- Copies `mine_and_align_sage.py` to `orin-nano`
- Executes it using the dataset venv (`/opt/raphael-tts-dataset/venv/bin/python`)
- Prints the mining summary to stdout

**`finetune-gpt-sovits.yml`** — Full fine-tune run:
- **Stops** `raphael-tts` and `gpt-sovits-backend` systemd services to free the Orin Nano's unified memory
- Ensures the training directory exists (owned by `maynard`)
- Copies `run_sage_finetune.py` to the node
- Runs the training script via `/bin/bash` with explicit `LD_LIBRARY_PATH` pointing to CUDA 12.6 libraries on aarch64
- Uses `async: 1800` / `poll: 15` (up to 30 minutes, polling every 15 s)
- **Restarts** both inference services after training completes
- **Waits** for port 9880 on `127.0.0.1` to confirm the backend is back up (120 s timeout)

### Data Flow

```
raw/*.wav
  → filter_pure_sage.py (Whisper + regex + UVR)
    → pure_sage/sage_*.wav + manifest.json
  → mine_and_align_sage.py (fingerprint + similarity + cadence gates)
    → isolated/*(Vocals)*.wav
  → run_sage_finetune.py (5-step GPT-SoVITS v2 training)
    → custom_weights/*.pth, *.ckpt
  → systemd restart → inference on 127.0.0.1:9880
```

### Key Ports & Services

- **`gpt-sovits-backend`** — systemd unit serving the GPT-SoVITS inference API on `127.0.0.1:9880`
-

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 05:56 PM EST.*
