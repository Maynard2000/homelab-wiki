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
| Pure SAGE clips | `/opt/raphael-tts-dataset/pure_sage` | Filtered, cleaned Great Sage-only audio |
| Training directory | `/opt/raphael-tts-dataset/train_sage` | Prepared wavs, logs, and config YAMLs |
| Fine-tune script | `/opt/raphael-tts-dataset/train_sage/run_sage_finetune.py` | Deployed by Ansible; drives the 5-step training |
| Dataset miner script | `/opt/raphael-tts-dataset/mine_and_align_sage.py` | Autonomous clip discovery and alignment |
| Systemd services | `raphael-tts`, `gpt-sovits-backend` | Inference servers (stopped during training, restarted after) |
| Inference port | `127.0.0.1:9880` | GPT-SoVITS backend API endpoint |

---

## 2. What Each Component Does (Plain English)

### Dataset Pipeline

- **`mine_and_align_sage.py`** — Scans source media for Great Sage dialogue, extracts candidate clips, and aligns transcripts to audio. Deployed and executed via the `mine-sage-dataset.yml` Ansible playbook.
- **`filter_pure_sage.py`** — The quality gate. It transcribes each raw WAV using `faster-whisper` (small.en model, CPU/int8), then applies two regex filters:
  - **`SAGE_START_RE`** — The clip must begin with a known Great Sage phrase (e.g., "notice", "confirmed", "analysis", "unique skill").
  - **`RIMURU_NOISE_RE`** — The clip must *not* contain Rimuru's casual speech patterns ("gonna", "dude", "heck").
  - Only clips 2.2–12 seconds long that pass both filters proceed. Each is then run through **UVR-MDX-NET-Inst_HQ_3** (vocal separator) to strip background music/noise, followed by ffmpeg post-processing: highpass at 85 Hz, FFT denoise, loudness normalization to −16 LUFS, resampled to 32 kHz mono PCM. Output lands in `/opt/raphael-tts-dataset/pure_sage/` with a `pure_sage_manifest.json` index.

### Training Pipeline

- **`run_sage_finetune.py`** — The core training driver. It executes a 5-step process:
  1. **Dataset prep** — Copies isolated vocal stems into `train_sage/wavs/`, applies highpass filtering, and writes a `train.list` manifest mapping each clip to its transcript.
  2. **Phoneme & BERT feature extraction** — Runs GPT-SoVITS's data preparation using Chinese-RoBERTa-wwm-ext-large for BERT features and Chinese-HuBERT-base for HuBERT features.
  3. **SoVITS (vocoder) fine-tuning** — Trains the S2 vocoder model in FP32 (`is_half: False`) using pretrained weights `s2G2333k.pth` / `s2D2333k.pth`.
  4. **GPT (semantic) fine-tuning** — Trains the S1 semantic model using pretrained checkpoint `s1bert25hz-5kh-longer-epoch=12-step=369668.ckpt`.
  5. **Weight export** — Final `.pth` and `.ckpt` files are written to `/opt/gpt-sovits/custom_weights/`.

### Inference Services

- **`gpt-sovits-backend`** — Systemd service serving the GPT-SoVITS inference API on `127.0.0.1:9880`.
- **`raphael-tts`** — Systemd service wrapping the TTS pipeline for Raphael's voice responses.

---

## 3. How It Is Deployed and Wired Together

### Ansible Playbook Flow

The pipeline is orchestrated by two primary playbooks targeting `orin-nano`:

**`mine-sage-dataset.yml`**
1. Copies `mine_and_align_sage.py` to `/opt/raphael-tts-dataset/`.
2. Executes it using the dataset venv (`/opt/raphael-tts-dataset/venv/bin/python`).
3. Prints the mining summary from stdout.

**`finetune-gpt-sovits.yml`**
1. **Stops** `raphael-tts` and `gpt-sovits-backend` to free the Orin Nano's unified memory for training.
2. Ensures `/opt/raphael-tts-dataset/train_sage/` exists (owned by `maynard`).
3. Copies `run_sage_finetune.py` from the repo's `files/` directory to the training directory.
4. Runs the fine-tuning script with a full CUDA `LD_LIBRARY_PATH` pointing to:
   - `nvidia/cudss/lib`, `nvidia/cusparselt/lib` (from the venv)
   - `/usr/local/cuda/lib64`, `/usr/local/cuda-12.6/targets/aarch64-linux/lib`
   - `/usr/lib/aarch64-linux-gnu/nvidia`
5. The shell task runs **asynchronously** (30-minute timeout, 15-second poll interval) since FP32 training on the Orin Nano is memory-intensive.
6. **Restarts** both `gpt-sovits-backend` and `raphael-tts` with the newly trained weights.
7. **Waits** for port `9880` on `127.0.0.1` to open (120-second timeout), confirming the backend is serving the fine-tuned model.

### Data Flow Summary

```
Raw WAVs (/raw)
  → filter_pure_sage.py (Whisper + regex + UVR + ffmpeg)
    → Pure clips (/pure_sage) + manifest JSON
      → mine_and_align_sage.py (alignment)
        → Isolated vocals (/isolated)
          → run_sage_finetune.py (5-step GPT-SoVITS v2 training)
            → Custom weights (/custom_weights)
              → gpt-sovits-backend restart on :9880
```

### Key Technical Details

- **Precision**: FP32 throughout (`is_half: False`) — critical for the Orin Nano's 8 GB unified memory budget.
- **Pretrained models used**: `gsv-v2final-pretrained` suite (s2G, s2D, s1bert checkpoints), Chinese-RoBERTa-wwm-ext

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 03:46 AM EST.*
