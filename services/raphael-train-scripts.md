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

1. **Dataset prep** — Each source clip (isolated via UVR-MDX-NET) is resampled to 32 kHz mono PCM via `ffmpeg` with an 80 Hz highpass filter, then written into a `train.list` manifest.
2. **Phoneme & BERT feature extraction** — Uses `chinese-roberta-wwm-ext-large` and `chinese-hubert-base` pretrained models to extract phoneme sequences and HuBERT features from the reference audio.
3. **SoVITS (s2) fine-tuning** — Trains the acoustic model (`s2G2333k.pth` / `s2D2333k.pth` pretrained) in FP32 mode (`is_half=False`) on the Orin's unified memory.
4. **GPT (s1) fine-tuning** — Trains the text-to-semantic-token model (`s1bert25hz-5kh-longer-epoch=12-step=369668.ckpt`) to learn the Great Sage prosody and pacing.
5. **Weight export** — Final `.pth` and `.ckpt` files are copied to `/opt/gpt-sovits/custom_weights/` for inference.

The Ansible playbook `finetune-gpt-sovits.yml` orchestrates this by:
- Stopping `raphael-tts` and `gpt-sovits-backend` systemd services to free unified memory.
- Running the training script asynchronously (30-minute timeout, 15-second poll).
- Restarting both services and waiting for port **9880** to open.

### Nightly Quality Evaluation (`nightly_tts_trainer.py`)

A continuous improvement loop that:
- Synthesizes three **benchmark prompts** using the current model via the GPT-SoVITS API at `127.0.0.1:9880`.
- Extracts **MFCC profiles** (20 coefficients, mean + std) from both reference and candidate audio using `librosa`.
- Computes cosine similarity between reference and candidate embeddings.
- Logs results to `state.json` and `history.jsonl` in `/opt/raphael-tts-dataset/nightly_eval/`.
- Backs up previous weights to `backup_prev/` before any re-training cycle.

### Piper Training (z170n)

Deployed via `deploy_raphael_train_z170n.yml`:
- Installs system dependencies (`ffmpeg`, `espeak-ng`, `libsndfile1`, `build-essential`).
- Clones the `rhasspy/piper` repository and builds the `monotonic_align` Cython extension.
- Downloads the `en_US-amy-medium` checkpoint from Hugging Face as a transfer-learning base.
- Installs the full ML/audio stack: `pytorch-lightning`, `speechbrain`, `faster-whisper`, `demucs`, `onnxruntime`.
- Deploys `run_training.sh`, which **pauses `llama-server`** during training to free GPU VRAM, then resumes it afterward.

---

## 3. How It Is Wired Together

### Data Flow

```
Source anime clips
  → UVR-MDX-NET vocal isolation → /opt/raphael-tts-dataset/isolated/
    → ffmpeg resample (32kHz mono) → train_sage/wavs/
      → GPT-SoVITS 5-step pipeline → custom_weights/
        → gpt-sovits-backend (port 9880) → raphael-tts service
```

### Key Ports & Services

- **Port 9880** — GPT-SoVITS inference API on `orin-nano` (localhost only). Used by both the nightly evaluator and the live TTS frontend.
- **systemd: `raphael-tts`** — Frontend TTS service on `orin-nano`; stopped during training, restarted with new weights.
- **systemd: `gpt-sovits-backend`** — Model serving backend on `orin-nano`; same stop/restart lifecycle.
- **llama-server** — LLM inference on `z170n`; paused by `run_training.sh` to avoid VRAM contention with Piper training.

### Ansible Playbooks

| Playbook | Target | Role |
|---|---|---|
| `finetune-gpt-sovits.yml` | `orin-nano` | Stop services → train → restart → health-check |
| `deploy_raphael_train_z170n.yml` | `z170n` | Full Piper environment setup from scratch |

### Verified Training Clips

Eight clips form the Great Sage voice dataset:

- **0008** — "Attainment of both heat resistance and cold resistance…"
- **0009** — "Deletion of data via electronic current has failed…"
- **0021** — "It allows you to ingest objects and analyze them…"
- **0026** — "Confirmed. Analysis complete. It is a Hippokite herb…"
- **0038** — "Answer. Because you have the pain notification skill…"
- **0113** — "Menace Attack Damage Report sixteen people fled."
- **0134** — "Answer. Due to thermal fluctuation resistance…"
- **0161** — "Success! Unify the completed artificial superior spirit…"

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **TTS** | Text

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 04:18 PM EST.*
