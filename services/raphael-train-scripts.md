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
| Kokoro TTS | `orin-nano` | Kokoro model engine at `/opt/raphael-tts/` |

---

## 2. What Each Component Does

### GPT-SoVITS Fine-Tuning (Orin Nano)

`run_sage_finetune.py` executes a **5-step pipeline** against eight verified Great Sage voice clips (IDs 0008–0161):

1. **Dataset prep** — Each source clip (isolated via UVR-MDX-NET) is resampled to 32 kHz mono PCM via `ffmpeg` with an 80 Hz highpass filter. A `train.list` manifest is written mapping each WAV to the experiment name `raphael_sage`, language `en`, and its ground-truth transcript.
2. **Phoneme & BERT feature extraction** — Uses `chinese-roberta-wwm-ext-large` for BERT embeddings and `chinese-hubert-base` for HuBERT features. Runs in FP32 (`is_half=False`) on GPU 0.
3. **SoVITS (s2) fine-tuning** — Trains the acoustic model from pretrained checkpoints `s2G2333k.pth` / `s2D2333k.pth` using the config at `configs/s2.json`.
4. **GPT (s1) fine-tuning** — Trains the text-to-semantic-token model from `s1bert25hz-5kh-longer-epoch=12-step=369668.ckpt`.
5. **Weight export** — Final `.pth` / `.ckpt` files are written to `/opt/gpt-sovits/custom_weights/`.

### Nightly Quality Evaluation & Re-Training (`nightly_tts_trainer.py`)

This script runs a continuous eval-train loop:

- **MFCC profiling** — Extracts 20-bin MFCC mean+std vectors from each reference clip using `librosa`, L2-normalized for comparison.
- **Benchmark synthesis** — Generates speech for three canonical benchmark prompts via the GPT-SoVITS backend API at `127.0.0.1:9880` (top_k=5, top_p=0.85, temperature=0.6).
- **State tracking** — Writes quality scores to `state.json` and appends to `history.jsonl` in `/opt/raphael-tts-dataset/nightly_eval/`.
- **Backup rotation** — Previous weights are backed up to `backup_prev/` before new weights are promoted.

### Piper Training (z170n)

Deployed via `deploy_raphael_train_z170n.yml`:

- Installs system deps (`ffmpeg`, `espeak-ng`, `libsndfile1`, `build-essential`).
- Clones `rhasspy/piper` and builds the `monotonic_align` Cython extension.
- Downloads the `en_US-amy-medium` checkpoint from Hugging Face for transfer learning.
- Installs the full ML stack: PyTorch, `speechbrain`, `faster-whisper`, `pytorch-lightning`, `onnxruntime`, `demucs`.
- `run_training.sh` pauses `llama-server` during training to free GPU VRAM, then resumes it afterward.

---

## 3. How It Is Deployed & Wired Together

### Ansible Playbooks

| Playbook | Target | Key Action |
|---|---|---|
| `finetune-gpt-sovits.yml` | `orin-nano` | Stop services → train → restart |
| `deploy_raphael_train_z170n.yml` | `z170n` | Full Piper env setup |

**Orin Nano deployment flow:**

1. Stops `raphael-tts` and `gpt-sovits-backend` systemd units to free unified memory.
2. Copies `run_sage_finetune.py` to `/opt/raphael-tts-dataset/train_sage/`.
3. Runs the script with `LD_LIBRARY_PATH` pointing to CUDA 12.6 and NVIDIA cuDSS/cusparselt libs. Async with 1800s timeout, polling every 15s.
4. Restarts both systemd services with fine-tuned weights.
5. Waits for port **9880** (GPT-SoVITS backend) to open (120s timeout).

**z170n deployment flow:**

1. Installs system packages and creates `/opt/raphael-train/` directory tree.
2. Copies `raw_dataset.zip` from `ai-master`, clones Piper repo.
3. Creates venv, installs ML/audio Python packages, builds Cython extension.
4. Downloads base checkpoint via base64-encoded URL.
5. Deploys `run_training.sh` wrapper that stops `llama-server` before training and restarts it after.

### Data Flow Summary

- **Source audio** → UVR-MDX-NET isolation → `/opt/raphael-tts-dataset/isolated/`
- **Prepared WAVs** → `train_sage/wavs/` + `train.list` manifest
- **Training logs** → `train_sage/logs/raphael_sage/`
- **Exported weights** → `/opt/gpt-sovits/custom_weights/`
- **Eval outputs** → `nightly_eval/cand_*.wav` + `state.json` + `history.jsonl`

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| TTS | Text-to-Speech | Core capability — converting Raphael's text responses into the Great Sage voice |
| MFCC | Mel-Frequency Cepstral Coefficients | Audio feature representation used to evaluate voice similarity between reference and generated clips |
| BERT | Bidirectional Encoder Representations from Transformers | Provides linguistic embeddings so the model understands phoneme context |
| HuBERT | Hidden-Unit BERT | Extracts self

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 08:47 AM EST.*
