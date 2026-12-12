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

This script scans every WAV file in the raw dataset directory and decides whether it contains the Great Sage's voice. It uses a two-pronged approach:

- **Regex matching**: A `SAGE_START_RE` pattern looks for characteristic Great Sage opening phrases ("Notice", "Answer", "Confirmed", "Analysis complete", etc.). A `RIMURU_NOISE_RE` pattern rejects clips containing Rimuru's casual speech patterns ("gonna", "dude", "heck", etc.).
- **Whisper transcription**: Uses `faster-whisper` (small.en model, int8 quantized on CPU) to transcribe each clip with word-level timestamps, then applies the regex filters to the resulting text.

Clips that pass both filters are then run through **UVR-MDX-NET-Inst_HQ_3** (a source separation model) to isolate vocals from background music/SFX. The isolated vocal stem is post-processed with `ffmpeg`: high-pass at 85 Hz, FFT denoise, loudness normalization to −16 LUFS, resampled to 32 kHz mono PCM. Output is written to `/opt/raphael-tts-dataset/pure_sage/` with a JSON manifest.

### `mine_and_align_sage.py` — The Autonomous Miner

This is the more sophisticated, quality-gated version of the filter. It adds several acoustic quality checks:

- **Duration gate**: Rejects clips shorter than 1.5 s or longer than 10.5 s.
- **Cosine similarity gate**: Computes an acoustic fingerprint (embedding vector) and compares it against a centroid of known Great Sage clips. Non-anchor clips below the similarity threshold are rejected.
- **SNR & reverb gate**: Rejects clips with signal-to-noise ratio below 18 dB or reverb ratio above 0.58.
- **Strict transcription & cadence check**: Transcribes the isolated clip, normalizes the text to Great Sage's formal cadence, then rejects clips with average confidence below 0.78, characters-per-second below 10, or fewer than 3 words.

This multi-stage filtering ensures only high-quality, character-accurate clips enter the training set.

### `run_sage_finetune.py` — The Training Driver

This script orchestrates the full 5-step GPT-SoVITS v2 fine-tuning process:

1. **Dataset preparation**: Copies isolated vocal stems, applies high-pass filtering at 80 Hz, resamples to 32 kHz mono, and generates a `train.list` file mapping each clip to its transcript text.
2. **Phoneme & BERT feature extraction**: Runs the GPT-SoVITS preprocessing pipeline using Chinese-RoBERTa-wwm-ext-large for BERT features and Chinese-HuBERT-base for HuBERT features.
3. **SoVITS (vocoder) fine-tuning**: Trains the acoustic model (s2G + s2D weights) in FP32 precision.
4. **GPT (semantic) fine-tuning**: Trains the text-to-semantic-token model using the s1bert checkpoint.
5. **Weight export**: Copies final `.pth` and `.ckpt` files to `/opt/gpt-sovits/custom_weights/`.

All training runs with `is_half=False` (FP32) and `_CUDA_VISIBLE_DEVICES=0` to use the single GPU on the Orin Nano.

---

## 3. How It's Deployed and Wired Together

### Ansible Playbooks

Two playbooks in `homelab-iac` drive the pipeline:

**`mine-sage-dataset.yml`** — Deploys and runs the miner:
- Copies `mine_and_align_sage.py` to `/opt/raphael-tts-dataset/`
- Executes it using the dataset venv (`/opt/raphael-tts-dataset/venv/bin/python`)
- Prints the mining summary to stdout

**`finetune-gpt-sovits.yml`** — Runs the full training cycle:
- **Stops** `raphael-tts` and `gpt-sovits-backend` systemd services to free the Orin Nano's unified memory for training
- Ensures the training directory exists (owned by `maynard`)
- Copies `run_sage_finetune.py` to the training directory
- Runs the fine-tuning script with explicit `LD_LIBRARY_PATH` pointing to CUDA 12.6 libraries (cudss, cusparselt, CUPTI) and NVIDIA aarch64 drivers
- Uses `async: 1800` (30-minute timeout) with `poll: 15` to avoid blocking
- **Restarts** both inference services after training completes
- **Waits** for port `9880` on `127.0.0.1` to confirm the backend is back up (120 s timeout)

### Data Flow

```
raw/*.wav
  → filter_pure_sage.py (Whisper + regex + UVR)
    → pure_sage/sage_*.wav + manifest.json
  → mine_and_align_sage.py (acoustic gates + strict transcription)
    → isolated/ (quality-verified vocal stems)
      → run_sage_finetune.py (5-step GPT-SoVITS v2 training)
        → custom_weights/*.pth + *.ckpt
          → gpt-sovits-backend restarts on :9880 with new weights
```

### Key Ports & Services

- **`127.0.0.1:9880`** — GPT-SoVITS inference API (localhost only)
- **systemd `raphael-tts`** — TTS frontend service
- **systemd `gpt-sovits-backend`

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 01:35 AM EST.*
