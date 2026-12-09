# Raphael Train – Fine-Tuning Orchestrator

## Overview

Raphael Train is a multi-node voice-model fine-tuning pipeline that produces custom TTS (text-to-speech) voice models for the Raphael homelab assistant. It orchestrates two parallel training tracks across dedicated GPU hardware: a **Piper** voice pipeline on `z170n` (GTX 1080 Ti) and a **GPT-SoVITS v2** pipeline on `orin-nano` (Jetson Orin Nano). Both tracks are driven by Ansible playbooks from `homelab-iac`, use isolated Python virtual environments, and coordinate with running inference services to avoid GPU memory contention.

---

## 1. What Is Installed and Configured

### Hardware Targets

| Node (`IP`) | GPU | Role |
|---|---|---|
| `z170n` | NVIDIA GTX 1080 Ti | Piper voice training |
| `orin-nano` | Jetson Orin Nano | GPT-SoVITS v2 fine-tuning |

### Directory Layout

| Path | Node | Purpose |
|---|---|---|
| `/opt/raphael-train/` | `z170n` | Root of Piper training pipeline |
| `/opt/raphael-train/.venv/` | `z170n` | Python virtualenv (ML/audio stack) |
| `/opt/raphael-train/piper/` | `z170n` | Cloned Piper repo (`master`) |
| `/opt/raphael-train/base_ckpt/` | `z170n` | Base checkpoint (`amy_medium.ckpt`) |
| `/opt/raphael-train/work/` | `z170n` | Working directory for training runs |
| `/opt/raphael-tts-dataset/` | `orin-nano` | Shared dataset root |
| `/opt/raphael-tts-dataset/isolated/` | `orin-nano` | UVR-isolated vocal stems |
| `/opt/raphael-tts-dataset/train_sage/` | `orin-nano` | Prepared clips, logs, lists |
| `/opt/gpt-sovits/repo/` | `orin-nano` | GPT-SoVITS source repository |
| `/opt/gpt-sovits/venv/` | `orin-nano` | Python virtualenv for GPT-SoVITS |
| `/opt/gpt-sovits/custom_weights/` | `orin-nano` | Fine-tuned model weights output |

---

## 2. What Each Service/Component Does

### Piper Training Pipeline (`z170n`)

The Piper track fine-tunes a neural TTS voice using the **Piper** framework (rhasspy/piper). It starts from a pre-trained `en_US-amy-medium` checkpoint (epoch 1999, step 164000) downloaded from Hugging Face and performs transfer learning on a custom dataset. The pipeline installs a full ML/audio stack—PyTorch Lightning, librosa, demucs, faster-whisper, speechbrain, ONNX Runtime—inside an isolated virtualenv. A Cython extension (`monotonic_align`) is compiled from source for the VITS alignment layer.

A wrapper script (`run_training.sh`) pauses `llama-server` during training to free GPU VRAM, then restarts it afterward.

### GPT-SoVITS v2 Fine-Tuning (`orin-nano`)

The GPT-SoVITS track produces a custom voice model for the "Great Sage" persona. The pipeline:

- **Dataset mining** (`mine_and_align_sage.py`): Extracts and aligns vocal clips from source audio using UVR-MDX-NET isolation.
- **Clip preparation**: Each isolated vocal stem is processed through `ffmpeg` (highpass filter at 80 Hz, resampled to 32 kHz mono PCM S16LE) and written into a `train.list` manifest.
- **5-stage fine-tuning** (`run_sage_finetune.py`):
  1. Phoneme & BERT feature extraction (Chinese RoBERTa WWM Ext Large + Chinese HuBERT Base)
  2. Self-supervised feature preparation
  3. SoVITS (s2) model training from pretrained `s2G2333k.pth` / `s2D2333k.pth`
  4. GPT (s1) model training from `s1bert25hz-5kh-longer` checkpoint
  5. Weight export to `/opt/gpt-sovits/custom_weights/`

All stages run in FP32 on CUDA device 0 with `LD_LIBRARY_PATH` configured for Jetson CUDA 12.6 libraries.

### Inference Services (orin-nano)

Two systemd services serve the trained model at runtime:

- **`gpt-sovits-backend`** — Inference server on port **9880** (localhost)
- **`raphael-tts`** — TTS front-end that calls the backend

The fine-tuning playbook stops both services before training (to reclaim unified memory on the Orin Nano) and restarts them afterward with the new weights.

---

## 3. How It Is Deployed and Wired Together

### Ansible Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy_raphael_train_z170n.yml` | `z170n` | Full Piper pipeline setup |
| `mine-sage-dataset.yml` | `orin-nano` | Dataset mining & alignment |
| `finetune-gpt-sovits.yml` | `orin-nano` | GPT-SoVITS fine-tuning |

### Deployment Flow

**z170n (Piper):**
1. Install system deps (`ffmpeg`, `espeak-ng`, `libsndfile1`, `build-essential`, etc.)
2. Create directory structure under `/opt/raphael-train/`
3. Copy `raw_dataset.zip` from control node (`/tmp/raw_dataset.zip`)
4. Clone Piper repo, create virtualenv, install ML stack
5. Build `monotonic_align` Cython extension
6. Download base checkpoint via base64-encoded Hugging Face URL
7. Deploy `run_training.sh` wrapper (pauses `llama-server` during training)

**orin-nano (GPT-SoVITS):**
1. Copy and run `mine_and_align_sage.py` in dataset venv
2. Stop `raphael-tts` and `gpt-sovits-backend` systemd units
3. Copy `run_sage_finetune.py` to training directory
4. Execute 5-stage fine-tuning (async, 1800s timeout, 15s poll)
5. Restart both inference services
6. Wait for port **9880** on `127.0.0.1` (120s timeout)

### Data Flow

```
Source Audio → UVR Isolation → /opt/raphael-tts-dataset/isolated/
    → ffmpeg prep → /opt/raphael-tts-dataset/train_sage/wavs/
    → train.list manifest → GPT-SoVITS 5-stage pipeline
    → /opt/gpt-sovits/custom_weights/ → inference restart
```

### Key Ports & Services

- **9880** (orin-nano, localhost) — GPT-SoVITS inference backend
- **systemd units**: `raphael-tts`, `gpt-sovits-backend` (orin-nano)
- **llama-server** (z170n) — paused/resumed by training wrapper

### Recent Changes

Recent commits added a 4-zone KV cache architecture with thread lifecycle management and a context-aware `create_tool` gate to the orchestrator, plus a harness cap of 2 retries on consecutive tool parse/lint errors. Wiki tooling now enforces a max 4-column mobile table linter via `_wiki_guard` with centralized path/markdown linting and defensive JSON/Markdown parsing with

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 06:16 PM EST.*
