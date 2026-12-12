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

This script scans every WAV file in `/opt/raphael-tts-dataset/raw` and decides whether it contains the Great Sage's voice or Rimuru's. It uses **Faster-Whisper** (`small.en` model, CPU int8) to transcribe each clip, then applies two regex filters:

- **`SAGE_START_RE`** — matches canonical Great Sage phrases ("Notice…", "Answer…", "Confirmed…", "Analysis complete…", etc.)
- **`RIMURU_NOISE_RE`** — rejects clips containing Rimuru's casual speech patterns ("gonna", "dude", "heck", "awesome", etc.)

Clips that pass both filters are then run through **UVR-MDX-NET-Inst_HQ_3** (an ONNX-based vocal separator) to isolate the vocal stem from background music/SFX. The isolated vocals are post-processed with FFmpeg (highpass at 85 Hz, FFT denoise, loudness normalization to −16 LUFS, resampled to 32 kHz mono PCM S16LE) and saved to `/opt/raphael-tts-dataset/pure_sage/`. A JSON manifest (`pure_sage_manifest.json`) records all curated clips with transcripts.

### `mine_and_align_sage.py` — The Autonomous Miner

This is the next-generation version of the filter. It adds **acoustic fingerprinting** and **strict cadence validation**:

- Extracts an acoustic fingerprint (embedding vector, SNR, reverb ratio, duration) from each isolated clip.
- Computes **cosine similarity** against a centroid embedding of known Great Sage clips — rejects anything below a similarity gate.
- Enforces quality thresholds: SNR ≥ 18 dB, reverb ratio ≤ 0.58, duration 1.5–10.5 s.
- Runs **strict transcription** (`transcribe_strict`) and normalizes the text to Great Sage cadence (`normalize_sage_cadence`).
- Rejects clips with transcription confidence < 0.78, characters-per-second < 10, or fewer than 3 words.

This ensures only high-fidelity, in-character clips enter the training set.

### `run_sage_finetune.py` — The Training Driver

This script orchestrates the full 5-step GPT-SoVITS v2 fine-tuning pipeline:

1. **Dataset prep** — copies isolated vocals into `train_sage/wavs/`, applies highpass filtering, resamples to 32 kHz mono, and writes a `train.list` file mapping each clip to its transcript.
2. **Phoneme & BERT feature extraction** — uses Chinese-RoBERTa-wwm-ext-large for BERT features and Chinese-HuBERT-base for HuBERT features.
3. **SoVITS (vocoder) fine-tuning** — trains the acoustic model from the `s2G2333k.pth` pretrained checkpoint in FP32 (`is_half: False`).
4. **GPT (semantic) fine-tuning** — trains the text-to-semantic-token model from the `s1bert25hz` pretrained checkpoint.
5. **Weight export** — copies final `.pth` and `.ckpt` files to `/opt/gpt-sovits/custom_weights/`.

All steps run with `CUDA_VISIBLE_DEVICES=0` on the Orin Nano's GPU.

---

## 3. How It's Deployed and Wired Together

### Ansible Playbooks

Two playbooks in `homelab-iac/playbooks/` drive the pipeline:

**`mine-sage-dataset.yml`** — copies `mine_and_align_sage.py` to `orin-nano` and executes it using the dataset venv (`/opt/raphael-tts-dataset/venv/bin/python`). Outputs a mining summary to stdout.

**`finetune-gpt-sovits.yml`** — the full training orchestration:

1. **Stops inference services** (`raphael-tts`, `gpt-sovits-backend`) to free the Orin Nano's unified memory for training.
2. **Ensures** the training directory exists (owned by `maynard`).
3. **Copies** `run_sage_finetune.py` to the training directory.
4. **Runs** the fine-tuning script with explicit `LD_LIBRARY_PATH` pointing to CUDA 12.6 libs (cudss, cusparselt, CUPTI) and the aarch64 NVIDIA runtime. Executed asynchronously with a 1800 s timeout and 15 s poll interval.
5. **Restarts** both inference services with the new fine-tuned weights.
6. **Waits** for port `9880` on `127.0.0.1` to open (120 s timeout), confirming the backend is healthy.

### Data Flow

```
raw/*.wav
  → filter_pure_sage.py (Whisper + regex + UVR)
    → isolated/*(Vocals)*.wav
      → mine_and_align_sage.py (fingerprint + cadence gate)
        → pure_sage/sage_*.wav + manifest
          → run_sage_finetune.py (train.list → 5-step GPT-SoVITS)
            → custom_weights/*.pth, *.ckpt
              → gpt-sovits-backend restart on :9880
```

### Key Ports & Services

- **`127.0.0.1:9880`** — GPT-SoVITS inference API (localhost only). The backend loads custom weights from `/opt/gpt-sovits/custom_weights/` on startup.
- **Systemd units**: `raphael-tts` (TTS

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 12:55 PM EST.*
