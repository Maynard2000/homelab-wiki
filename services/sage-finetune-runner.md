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

### Data Pipeline Scripts

- **`filter_pure_sage.py`** — Scans all WAVs in `/opt/raphael-tts-dataset/raw`, transcribes each with `faster-whisper` (small.en model, CPU/int8), and applies two regex gates:
  - **SAGE_START_RE**: keeps only clips beginning with canonical Great Sage phrases ("notice", "answer", "confirmed", "analysis", etc.)
  - **RIMURU_NOISE_RE**: rejects clips containing Rimuru's casual speech patterns ("gonna", "dude", "heck", etc.)
  - Duration gate: 2.2–12.0 seconds only.
  - Matched clips are passed through **UVR-MDX-NET-Inst_HQ_3** (audio-separator) to isolate vocals, then post-processed with ffmpeg (highpass 85 Hz, FFT denoise, loudness normalization to −16 LUFS, resampled to 32 kHz mono PCM S16LE). Output lands in `/opt/raphael-tts-dataset/pure_sage` with a `pure_sage_manifest.json`.

- **`mine_and_align_sage.py`** — Deployed by the `mine-sage-dataset.yml` playbook. Performs autonomous clip discovery and strict transcript alignment against the dataset root. Runs via the dataset-specific venv at `/opt/raphael-tts-dataset/venv/bin/python`.

- **`run_sage_finetune.py`** — The core training driver. Executes a 5-step GPT-SoVITS v2 pipeline:
  1. **Phoneme & BERT feature extraction** — Uses `chinese-roberta-wwm-ext-large` and `chinese-hubert-base` pretrained models.
  2. **SoVITS (vocoder) fine-tuning** — Trains from `s2G2333k.pth` / `s2D2333k.pth` pretrained weights.
  3. **GPT (semantic) fine-tuning** — Trains from `s1bert25hz-5kh-longer` checkpoint.
  4. **Weight export** — Copies final `.pth`/`.ckpt` to `/opt/gpt-sovits/custom_weights`.
  5. **Validation** — Confirms model loads and generates test output.

  All training runs in **FP32** (`is_half: False`) on CUDA device 0. The script hardcodes a curated clip list (IDs 0008–0161) with exact transcripts, re-processes each through ffmpeg (highpass 80 Hz, 32 kHz mono), and writes a `train.list` file in GPT-SoVITS format (`path|experiment|language|text`).

### Systemd Services

- **`raphael-tts`** — TTS inference server serving the Great Sage voice model.
- **`gpt-sovits-backend`** — GPT-SoVITS API backend on `127.0.0.1:9880`. Both services are **stopped** during training to free the Orin Nano's unified memory, then **restarted** with fine-tuned weights after training completes.

---

## 3. How It Is Deployed and Wired Together

### Ansible Playbook Flow

The pipeline is orchestrated through three playbooks in `homelab-iac`:

1. **`mine-sage-dataset.yml`** — Targets `orin-nano`, copies `mine_and_align_sage.py` to the dataset root, and executes it. Outputs mining summary via debug task.

2. **`finetune-gpt-sovits.yml`** — The main training playbook:
   - **Stop** `raphael-tts` and `gpt-sovits-backend` systemd units.
   - Ensure `/opt/raphael-tts-dataset/train_sage` exists (owned by `maynard`).
   - Copy `run_sage_finetune.py` from `homelab-iac/files/` to the training directory.
   - **Run** the fine-tuning script with explicit `LD_LIBRARY_PATH` pointing to CUDA 12.6 libs (cudss, cusparselt, CUPTI) and NVIDIA aarch64 drivers. Executed as `maynard` (not root), async with 1800s timeout and 15s poll interval.
   - **Restart** both systemd services with new weights.
   - **Wait** for port `9880` on `127.0.0.1` (120s timeout) to confirm the backend is live.

### Data Flow

```
raw/*.wav
  → filter_pure_sage.py (Whisper + regex + UVR + ffmpeg)
    → pure_sage/sage_*.wav + manifest.json
      → mine_and_align_sage.py (alignment)
        → isolated/*_(Vocals)_UVR-MDX-NET-Inst_HQ_3.wav
          → run_sage_finetune.py (ffmpeg reprocess → train.list)
            → train_sage/wavs/sage_*.wav
              → GPT-SoVITS 5-step training
                → /opt/gpt-sovits/custom_weights/*.pth
                  → gpt-sovits-backend restarts on :9880
```

### Key Ports & Paths

- **Inference API**: `127.0.0.1:9880` (gpt-sovits-backend)
- **Pretrained weights**: `/opt/gpt-sovits/repo/GPT_SoVITS/pretrained_models/gsv-v2final-pretrained/`
- **

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 11:36 PM EST.*
