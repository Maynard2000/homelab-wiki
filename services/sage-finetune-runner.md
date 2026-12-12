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

This script scans every WAV file in the raw dataset directory and decides whether it contains the Great Sage's voice or Rimuru's (the protagonist whose voice must be excluded). It uses a two-pronged approach:

- **Positive matching:** A regex (`SAGE_START_RE`) looks for phrases the Great Sage character canonically uses — "Notice," "Answer," "Confirmed," "Analysis complete," "Unique skill," etc.
- **Negative matching:** A second regex (`RIMURU_NOISE_RE`) rejects clips containing casual, human-sounding language ("gonna," "dude," "heck," "awesome") that would indicate Rimuru or background dialogue.

Clips that pass both filters are then run through **UVR-MDX-NET-Inst_HQ_3** (a source separation model) to isolate the vocal stem from background music and effects. The isolated vocals are cleaned with FFmpeg (highpass at 85 Hz, FFT denoise, loudness normalization to −16 LUFS) and resampled to 32 kHz mono PCM. A JSON manifest (`pure_sage_manifest.json`) records every accepted clip with its transcript and duration.

### `mine_and_align_sage.py` — The Autonomous Miner

This is the more sophisticated, production-grade version of the filter. It adds several quality gates beyond simple regex matching:

- **Acoustic fingerprinting:** Extracts a vector embedding from each clip and computes cosine similarity against a centroid representing the Great Sage's voice. Clips below the similarity gate are rejected.
- **SNR and reverb checks:** Rejects clips with signal-to-noise ratio below 18 dB or reverb ratio above 0.58 — ensuring only clean, dry audio enters training.
- **Strict transcription:** Uses Whisper to transcribe the isolated vocal, then normalizes the text to match the Great Sage's formal cadence.
- **Cadence validation:** Rejects clips with transcription confidence below 0.78, character-per-second rate below 10, or fewer than 3 words — filtering out garbled or too-short audio.

The script writes accepted clips into the `pure_sage` directory with a `sage_` prefix and produces a rejection summary showing why clips were discarded (duration, similarity, reverb, or cadence failures).

### `run_sage_finetune.py` — The Training Driver

This script orchestrates the full 5-step GPT-SoVITS v2 fine-tuning process:

1. **Dataset preparation:** Copies isolated vocal stems into the training wav directory, applies a highpass filter at 80 Hz, resamples to 32 kHz mono, and writes a `train.list` file mapping each clip to its transcript text.
2. **Phoneme & BERT feature extraction:** Runs the GPT-SoVITS preprocessing pipeline to extract phoneme sequences and BERT/HuBERT features from the audio-text pairs.
3. **SoVITS (vocoder) fine-tuning:** Trains the SoVITS model — responsible for converting semantic representations into actual audio waveforms — using the pretrained `s2G2333k.pth` and `s2D2333k.pth` weights as starting points.
4. **GPT (semantic) fine-tuning:** Trains the GPT model — responsible for predicting semantic token sequences from text — using the pretrained `s1bert25hz` checkpoint.
5. **Weight export:** Copies the final trained weights to `/opt/gpt-sovits/custom_weights` for use by the inference servers.

All training runs in **FP32 precision** (no half-precision) to maximize quality on the Orin Nano's unified memory architecture.

---

## 3. How It Is Deployed and Wired Together

### Ansible Playbooks

Two playbooks in `homelab-iac` drive the pipeline:

**`mine-sage-dataset.yml`** — Dataset Mining:
- Targets `orin-nano`
- Copies `mine_and_align_sage.py` to `/opt/raphael-tts-dataset/`
- Executes it using the dataset-specific venv at `/opt/raphael-tts-dataset/venv/bin/python`
- Prints the mining summary to stdout

**`finetune-gpt-sovits.yml`** — Training Pipeline:
- Targets `orin-nano` with `become: true` (root access needed to stop systemd services)
- **Step 1:** Stops `raphael-tts` and `gpt-sovits-backend` systemd services to free the Orin Nano's unified memory for training
- **Step 2:** Ensures the training directory exists with correct ownership (`maynard:maynard`, mode 0755)
- **Step 3:** Copies `run_sage_finetune.py` to the training directory
- **Step 4:** Runs the fine-tuning script with a carefully constructed `LD_LIBRARY_PATH` that includes CUDA 12.6 libraries, cuDSS, cuSPARSELt, and NVIDIA platform libs. The command runs asynchronously with a 1800-second timeout and 15-second polling interval
- **Step 5:** Restarts both inference services (`gpt-sovits-backend` and `raphael-tts`) with the newly trained weights
- **Step 6:** Waits up to 120 seconds for port `127.0.0.1:9880` to open, confirming the backend is ready to serve inference with the fine-tuned model

### Data Flow

```
raw/*.wav
  → filter_pure_sage.py (Whisper + regex + UVR + FFmpeg)
    → pure_sage/sage_*.wav + manifest
      → mine_and_align_sage.py (fingerprint + SNR + cadence gates)
        → isolated

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 05:24 AM EST.*
