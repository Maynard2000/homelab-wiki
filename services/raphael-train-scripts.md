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

1. **Dataset prep** — Each source clip (isolated via UVR-MDX-NET) is resampled to 32 kHz mono PCM via `ffmpeg` with an 80 Hz highpass filter. A `train.list` file maps each WAV to its transcript and language code.
2. **Phoneme & BERT feature extraction** — Uses `chinese-roberta-wwm-ext-large` for BERT embeddings and `chinese-hubert-base` for HuBERT features. Runs in FP32 (`is_half=False`) to avoid ARM precision issues.
3. **SoVITS (s2) training** — Fine-tunes the semantic-to-acoustic model starting from `s2G2333k.pth` / `s2D2333k.pth` pretrained weights.
4. **GPT (s1) training** — Fine-tunes the text-to-semantic token model from `s1bert25hz-5kh-longer-epoch=12-step=369668.ckpt`.
5. **Weight export** — Copies final `.pth` / `.ckpt` files to `/opt/gpt-sovits/custom_weights/`.

The Ansible playbook `finetune-gpt-sovits.yml` orchestrates this by:
- Stopping `raphael-tts` and `gpt-sovits-backend` systemd services to free the Orin Nano's unified memory.
- Running the training script asynchronously (up to 1800 s, polling every 15 s).
- Restarting both services and waiting for port **9880** to open (120 s timeout).

### Nightly Quality Evaluation (`nightly_tts_trainer.py`)

A standalone Python script that runs a closed-loop eval-and-retrain cycle:

- **MFCC profiling** — Extracts 20-dimensional MFCC features (mean + std, L2-normalized) from each verified reference clip using `librosa`.
- **Benchmark synthesis** — Generates speech for three canonical Great Sage prompts via the GPT-SoVITS backend at `127.0.0.1:9880` (top_k=5, top_p=0.85, temperature=0.6).
- **State tracking** — Writes quality scores to `state.json` and appends to `history.jsonl` in `/opt/raphael-tts-dataset/nightly_eval/`.
- **Backup rotation** — Preserves previous weights in `custom_weights/backup_prev/` before overwriting.

### Piper Training (z170n)

Deployed via `deploy_raphael_train_z170n.yml`:

- Installs system dependencies (`ffmpeg`, `espeak-ng`, `libsndfile1`, `build-essential`).
- Clones the `rhasspy/piper` repo and installs `piper-train` in editable mode with a custom `monotonic_align` Cython extension.
- Downloads the `en_US-amy-medium` checkpoint from Hugging Face for transfer learning.
- Deploys `run_training.sh`, which **pauses llama-server** during training to avoid GPU contention on the shared GTX 1080 Ti.

---

## 3. How It Is Wired Together

### Deployment Flow

```
homelab-iac/
├── playbooks/
│   ├── finetune-gpt-sovits.yml   → orin-nano (GPT-SoVITS)
│   └── deploy_raphael_train_z170n.yml → z170n (Piper)
└── files/
    └── run_sage_finetune.py      → copied to orin-nano
```

### Key Ports & Services

| Service | Host | Port | Role |
|---|---|---|---|
| `gpt-sovits-backend` | `orin-nano` | 9880 | Inference API for TTS synthesis |
| `raphael-tts` | `orin-nano` | — | Frontend TTS service |
| `llama-server` | `z170n` | — | LLM inference (paused during Piper training) |

### Data Flow

1. **Source audio** lives in `/opt/raphael-tts-dataset/isolated/` (UVR-MDX-NET vocal-isolated stems).
2. **Training scripts** resample, filter, and index clips into `train_sage/wavs/`.
3. **Ansible** stops inference services → runs training → restarts services → health-checks port 9880.
4. **Nightly trainer** evaluates output quality via MFCC similarity, logs results, and triggers retraining if quality degrades.
5. **Frontend** (`static/app.js`) serves pre-cached Great Sage openers from `/static/openers/` at 0 ms latency, followed by a 380 ms cadence pause before streaming the synthesized body.

### Memory & Resource Management

- **Orin Nano**: Unified memory architecture means inference services must be stopped before training to avoid OOM. The playbook explicitly halts `raphael-tts` and `gpt-sovits-backend`.
- **z170n**: The GTX 1080 Ti is shared between llama-server and Piper training. `run_training.sh` detects and pauses llama-server, then resumes it after training completes.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **TTS** | Text-to-Speech | The core capability—converting text to the Great

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 12:32 PM EST.*
