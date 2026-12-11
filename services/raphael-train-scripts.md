# Raphael Train Scripts & Fine-Tuning

## Overview

Raphael's voice training pipeline fine-tunes TTS models to produce the **Great Sage** voice persona across two hardware targets: an **NVIDIA Orin Nano** (ARM, unified memory) running **GPT-SoVITS v2**, and a **z170n workstation** (GTX 1080 Ti) running **Piper**. Both are orchestrated via Ansible playbooks from `homelab-iac`, with Python scripts handling dataset preparation, training, and nightly quality evaluation.

---

## 1. What Is Installed & Configured

| Component | Host | Purpose |
|---|---|---|
| GPT-SoVITS v2 repo | `orin-nano` | Upstream model code at `/opt/gpt-sovits/repo` |
| GPT-SoVITS venv | `orin-nano` | Python 3.10 + CUDA 12.6 at `/opt/gpt-sovits/venv` |
| Fine-tune script | `orin-nano` | 5-step pipeline at `/opt/raphael-tts-dataset/train_sage/` |
| Custom weights | `orin-nano` | `.pth` / `.ckpt` in `/opt/gpt-sovits/custom_weights/` |
| Nightly trainer | `orin-nano` | Re-eval & re-train loop (`nightly_tts_trainer.py`) |
| Nightly eval state | `orin-nano` | Quality history in `/opt/raphael-tts-dataset/nightly_eval/` |
| Piper repo | `z170n` | Piper TTS framework at `/opt/raphael-train/piper` |
| Piper venv | `z170n` | PyTorch, librosa, demucs at `/opt/raphael-train/.venv` |
| Base checkpoint | `z170n` | Transfer-learning base `amy_medium.ckpt` |
| Training runner | `z170n` | Pauses llama-server during training (`run_training.sh`) |
| TTS synthesis worker | `worker-01` (`192.168.1.196`) | ONNX inference on port 8880 |
| Kokoro TTS | `orin-nano` | Kokoro model engine at `/opt/raphael-tts/` |

---

## 2. What Each Component Does

### GPT-SoVITS Fine-Tuning (Orin Nano)

`run_sage_finetune.py` executes a **5-step pipeline** against eight verified Great Sage voice clips (IDs 0008–0161):

1. **Dataset prep** — Each source clip from `/opt/raphael-tts-dataset/isolated/` (UVR-isolated vocals) is resampled to 32 kHz mono PCM via `ffmpeg` with an 80 Hz highpass filter. A `train.list` manifest is written mapping each WAV to the experiment name `raphael_sage`, language `en`, and the verified transcript text.

2. **BERT & HuBERT feature extraction** — Phoneme and BERT features are extracted using `chinese-roberta-wwm-ext-large` and `chinese-hubert-base` pretrained models. These provide the text-to-phoneme alignment and self-supervised speech representations that GPT-SoVITS v2 needs for conditioning.

3. **SoVITS (s2) fine-tuning** — The s2G and s2D modules are fine-tuned in FP32 mode (`is_half=False`) starting from `s2G2333k.pth` / `s2D2333k.pth` pretrained weights. This trains the VITS-based acoustic model to match the Great Sage timbre.

4. **GPT (s1) fine-tuning** — The s1 BERT-based text-to-semantic-token model is fine-tuned from `s1bert25hz-5kh-longer-epoch=12-step=369668.ckpt`. This teaches the model the prosody and pacing patterns of the Great Sage voice.

5. **Weight export** — Final `.pth` and `.ckpt` files are copied to `/opt/gpt-sovits/custom_weights/` for the inference backend to load.

The Ansible playbook `finetune-gpt-sovits.yml` orchestrates this by:
- Stopping `raphael-tts` and `gpt-sovits-backend` systemd services to free the Orin Nano's unified memory
- Setting `LD_LIBRARY_PATH` for CUDA 12.6 aarch64 libraries
- Running the script asynchronously (30-minute timeout, 15-second poll)
- Restarting both services and waiting for port **9880** to open

### Nightly Quality Evaluation (`nightly_tts_trainer.py`)

This script runs a continuous **evaluate → compare → re-train** loop:

- **MFCC profiling** — Extracts 20-dimensional MFCC mean+std vectors from reference WAVs using `librosa`, L2-normalized for cosine comparison.
- **Benchmark synthesis** — Generates speech for three canonical Great Sage prompts (e.g., *"Notice, power distribution across all cluster nodes is stable…"*) via the GPT-SoVITS backend on `127.0.0.1:9880`.
- **State tracking** — Writes quality scores to `state.json` and appends to `history.jsonl` in `/opt/raphael-tts-dataset/nightly_eval/`.
- **Weight backup** — Previous weights are preserved in `backup_prev/` before any re-training cycle.

### Piper Training (z170n)

The `deploy_raphael_train_z170n.yml` playbook sets up a complete Piper training environment:

- Installs system dependencies (`ffmpeg`, `espeak-ng`, `libsndfile1`, build tools)
- Clones the `rhasspy/piper` repository
- Creates a Python venv with the full ML stack: PyTorch, `librosa`, `demucs`, `speechbrain`, `faster-whisper`, `pytorch-lightning`, `onnxruntime`
- Builds the `monotonic_align` Cython extension required by VITS
- Downloads the `en_US-amy-medium` checkpoint (epoch 1999, step 164000) as the transfer-learning base
- Deploys `run_training.sh`, which **pauses `llama-server`** during training to free GPU VRAM, then resumes it afterward

---

## 3. How It's Wired Together

### Data Flow

```
Source anime clips
  → UVR vocal isolation → /opt/raphael-tts-dataset/isolated/
  → ffmpeg resample (32kHz mono) → train_sage/wavs/
  → GPT-SoVITS 5-step pipeline → custom_weights/
  → gpt-sovits-backend (port 9880) serves inference
  → nightly_tts_trainer.py evaluates quality
  → re-train if quality drops
```

### Key Ports & Services

- **Port 9880** — GPT-SoVITS inference backend on `orin-nano` (systemd: `gpt-sovits-backend`)
- **Port 8880** — ONNX TTS synthesis on `worker-01` (`192.168.1.196`)
- **Systemd: `raphael-tts`** — Frontend TTS service on `orin-nano`, stopped during training

### Deployment Model

Everything is **IaC-driven** via Ansible playbooks in `homelab-iac`:

- `finetune-gpt-sovits.yml` — Full fine-tune cycle on `orin-nano`
- `deploy_raphael_train_z170n.yml` — Environment setup on `z170n`

The nightly trainer runs independently on `orin-nano` as a long-lived process, reading/writing state files and invoking the GPT-SoVITS backend for synthesis benchmarks.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 02:30 AM EST.*
