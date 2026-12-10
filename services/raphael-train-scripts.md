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
| TTS synthesis worker | `pi4-worker-01` (`192.168.1.196`) | ONNX inference on port 8880 |
| Kokoro TTS | `orin-nano` | Kokoro model engine at `/opt/raphael-tts/` |

---

## 2. What Each Component Does

### GPT-SoVITS Fine-Tuning (Orin Nano)

`run_sage_finetune.py` executes a **5-step pipeline** against eight verified Great Sage voice clips (IDs 0008–0161):

1. **Dataset prep** — Isolates vocals via ffmpeg (highpass 80 Hz, resample to 32 kHz mono PCM), writes a `train.list` manifest mapping each WAV to its transcript.
2. **Phoneme & BERT feature extraction** — Runs GPT-SoVITS's `prepare_all` using Chinese-RoBERTa-wwm-ext-large for BERT and Chinese-HuBERT-base for HuBERT features.
3. **SoVITS (s2) fine-tune** — Trains the VITS-based acoustic model from pretrained `s2G2333k.pth` / `s2D2333k.pth` checkpoints in FP32 (no half-precision on ARM).
4. **GPT (s1) fine-tune** — Trains the text-to-semantic-token model from `s1bert25hz-5kh-longer` checkpoint.
5. **Weight export** — Copies final `.pth` / `.ckpt` into `/opt/gpt-sovits/custom_weights/` for the inference backend.

The Ansible playbook `finetune-gpt-sovits.yml` automates this end-to-end: it **stops** `raphael-tts` and `gpt-sovits-backend` systemd services to free the Orin Nano's unified memory, runs the script asynchronously (30-minute timeout, 15-second poll), then **restarts** both services and waits for port **9880** to open.

### Nightly Quality Evaluation (`nightly_tts_trainer.py`)

A self-contained evaluation loop that:

- **Synthesizes** three benchmark prompts via the GPT-SoVITS API at `127.0.0.1:9880` using a reference clip.
- **Scores** output quality by extracting 20-dim MFCC profiles (mean + std, L2-normalized) from both reference and candidate WAVs via `librosa`, then computing cosine similarity.
- **Tracks state** in `/opt/raphael-tts-dataset/nightly_eval/state.json` and appends to `history.jsonl`.
- **Triggers re-training** if quality drops below threshold, backing up current weights to `backup_prev/` before launching a new fine-tune cycle.

### Piper Training Pipeline (z170n)

Deployed by `deploy_raphael_train_z170n.yml`, this playbook:

- Installs system dependencies (ffmpeg, espeak-ng, libsndfile, build-essential).
- Creates `/opt/raphael-train/` with `work/` and `base_ckpt/` subdirectories.
- Copies `raw_dataset.zip` from ai-master, clones the Piper repo, and builds a Python venv with the full ML stack (PyTorch, librosa, demucs, speechbrain, faster-whisper, pytorch-lightning, onnxruntime).
- Installs `piper-train` in editable mode and compiles the `monotonic_align` Cython extension.
- Downloads the `en_US-amy-medium` checkpoint (epoch 1999, step 164000) as the transfer-learning base.
- Deploys `run_training.sh`, a wrapper that **pauses llama-server** during training to reclaim GPU memory, then resumes it afterward.

### TTS Synthesis Worker (pi4-worker-01)

Deployed via `deploy_raphael_tts_alpine.yml` on Alpine Linux. Runs a native ONNX Runtime + espeak-ng synthesis wrapper (`raphael_speak.py`) serving on **port 8880** as an OpenRC service (`raphael-tts`). Uses `en_US-amy-medium.onnx` for lightweight inference. A reference clip (`raphael_ref_predator.wav`) is preprocessed with ffmpeg noise reduction (highpass, denoise, mono 22050 Hz) for voice cloning prompts.

### Kokoro TTS (Orin Nano)

Deployed via `deploy-orin-kokoro.yml`. Provides a Kokoro model engine at `/opt/raphael-tts/` with a lazy-loaded singleton pattern — the engine initializes on first request if model and voice files exist, avoiding startup overhead.

---

## 3. How It's Wired Together

### Deployment Flow

```
homelab-iac/
├── finetune-gpt-sovits.yml    → orin-nano (GPT-SoVITS fine-tune)
├── deploy_raphael_train_z170n.yml → z170n (Piper training)
├── deploy_raphael_tts_alpine.yml  → pi4-worker-01 (ONNX inference)
└── deploy-orin-kokoro.yml     → orin-nano (Kokoro engine)
```

### Key Ports & Services

| Service | Host | Port |
|---|---|---|
| GPT-SoVITS backend | `orin-nano` | 9880 |
| TTS synthesis (ONNX) | `pi4-worker-01` (`192.168.1.196`) | 8880 |
| Raphael HUD | `ai-master` (`127.0.0.1`) | 8090 |

### Data Flow

1. **Raw voice clips** live in `/opt/raphael-tts-dataset/isolated/` on the Orin Nano, pre-isolated via UVR-MDX-NET

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 10:47 PM EST.*
