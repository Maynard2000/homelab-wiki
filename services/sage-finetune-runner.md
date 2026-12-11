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

This script scans every WAV file in the raw dataset directory and decides whether it contains Great Sage dialogue. It uses **faster-whisper** (a lightweight Whisper model running on CPU with INT8 quantization) to transcribe each clip with word-level timestamps. Two regex filters then apply:

- **`SAGE_START_RE`** — matches canonical Great Sage opening phrases like *"Notice"*, *"Answer"*, *"Confirmed"*, *"Analysis"*, *"Warning"*, etc.
- **`RIMURU_NOISE_RE`** — rejects clips containing Rimuru's casual speech patterns (*"gonna"*, *"dude"*, *"heck"*, *"awesome"*).

Clips that pass both filters are then run through **UVR-MDX-NET-Inst_HQ_3** (an ONNX-based vocal separator) to isolate the voice stem from background music and effects. The isolated vocal is post-processed with FFmpeg: high-pass filter at 85 Hz, FFT denoise, loudness normalization to −16 LUFS, resampled to 32 kHz mono PCM. A JSON manifest (`pure_sage_manifest.json`) records all curated clips with transcripts.

### `mine_and_align_sage.py` — The Autonomous Miner

This is the more sophisticated, quality-gated version of the filter. It applies a multi-stage rejection pipeline:

- **Duration gate** — clips must be 1.5–10.5 seconds.
- **Acoustic fingerprint** — extracts a feature vector and computes cosine similarity against a centroid of known Great Sage clips. Non-anchor clips below the similarity gate are rejected.
- **SNR & reverb gate** — requires SNR ≥ 18 dB and reverb ratio ≤ 0.58 for non-anchor clips.
- **Strict transcription** — uses a confidence-gated transcriber; rejects clips with average confidence < 0.78, characters-per-second < 10, or fewer than 3 words.
- **Cadence normalization** — applies `normalize_sage_cadence()` to align text to Great Sage's formal speech patterns.

It deploys via the `mine-sage-dataset.yml` Ansible playbook, which copies the script to `orin-nano` and runs it using a dedicated dataset venv.

### `run_sage_finetune.py` — The Training Driver

This script orchestrates the full 5-step GPT-SoVITS v2 fine-tuning process:

1. **Dataset preparation** — copies isolated vocal stems into the training wav directory, applies high-pass filtering, and writes a `train.list` file mapping each clip to its transcript.
2. **Phoneme & BERT feature extraction** — runs GPT-SoVITS's data preparation using Chinese-RoBERTa and HuBERT pretrained models for text and audio feature extraction.
3. **SoVITS (vocoder) fine-tuning** — trains the acoustic model (s2G/s2D weights) in FP32 precision on the Orin Nano's GPU.
4. **GPT (semantic) fine-tuning** — trains the text-to-semantic-token model using the s1bert checkpoint.
5. **Weight export** — copies final `.pth` and `.ckpt` files to `/opt/gpt-sovits/custom_weights`.

The script sets `PYTHONPATH` to include both the repo root and `GPT_SoVITS` directory, and configures `LD_LIBRARY_PATH` for CUDA 12.6 shared libraries (cudss, cusparselt, CUPTI).

---

## 3. How It's Deployed and Wired Together

### Ansible Playbooks

| Playbook | Target | What It Does |
|----------|--------|--------------|
| `finetune-gpt-sovits.yml` | `orin-nano` | Full training pipeline |
| `mine-sage-dataset.yml` | `orin-nano` | Dataset mining only |

### Deployment Flow (`finetune-gpt-sovits.yml`)

1. **Stop services** — `raphael-tts` and `gpt-sovits-backend` are stopped via systemd to free the Orin Nano's unified memory for training.
2. **Ensure directories** — creates `/opt/raphael-tts-dataset/train_sage` owned by `maynard`.
3. **Copy script** — pushes `run_sage_finetune.py` to the training directory.
4. **Run training** — executes the fine-tune script with full CUDA library paths, running asynchronously with a 1800-second timeout and 15-second poll interval.
5. **Restart services** — brings `gpt-sovits-backend` and `raphael-tts` back up with the new fine-tuned weights.
6. **Health check** — waits up to 120 seconds for port `9880` on `127.0.0.1` to open, confirming the backend is serving.

### Data Flow

```
raw/*.wav
  → filter_pure_sage.py (Whisper + regex + UVR)
    → isolated/*_Vocals*.wav
      → mine_and_align_sage.py (similarity + SNR + cadence gates)
        → pure_sage/sage_*.wav + manifest
          → run_sage_finetune.py (5-step GPT-SoVITS v2 training)
            → custom_weights/*.pth + *.ckpt
              → gpt-sovits-backend serves on :9880
```

### Key Technical Details

- **Precision**: FP32 (`is_half: False`) — the Orin Nano's 8 GB unified memory is the constraint; FP32 avoids mixed-precision bugs on aarch64.
- **Pretrained models used**: `s2G2333k

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 02:10 PM EST.*
