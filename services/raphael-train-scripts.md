# Raphael Train Scripts & Fine-Tuning

## Overview

Raphael's voice training pipeline fine-tunes TTS models to produce the **Great Sage** voice persona across two hardware targets: an **NVIDIA Orin Nano** (ARM, unified memory) running **GPT-SoVITS v2**, and a **z170n workstation** (GTX 1080 Ti) running **Piper**. Both are orchestrated via Ansible playbooks from `homelab-iac`, with Python scripts handling dataset preparation, training, and nightly quality evaluation.

---

## 1. What Is Installed & Configured

| Component | Host | Path | Purpose |
|---|---|---|---|
| GPT-SoVITS v2 repo | `orin-nano` | `/opt/gpt-sovits/repo` | Upstream model code |
| GPT-SoVITS venv | `orin-nano` | `/opt/gpt-sovits/venv` | Python 3.10 + CUDA 12.6 |
| Fine-tune script | `orin-nano` | `/opt/raphael-tts-dataset/train_sage/run_sage_finetune.py` | 5-step training pipeline |
| Custom weights | `orin-nano` | `/opt/gpt-sovits/custom_weights/` | `.pth` / `.ckpt` checkpoints |
| Nightly trainer | `orin-nano` | `nightly_tts_trainer.py` | Re-eval & re-train loop |
| Nightly eval state | `orin-nano` | `/opt/raphael-tts-dataset/nightly_eval/state.json` | Quality history |
| Piper repo | `z170n` | `/opt/raphael-train/piper` | Piper TTS framework |
| Piper venv | `z170n` | `/opt/raphael-train/.venv` | PyTorch, librosa, demucs, etc. |
| Base checkpoint | `z170n` | `/opt/raphael-train/base_ckpt/amy_medium.ckpt` | Transfer-learning base |
| Training runner | `z170n` | `/opt/raphael-train/run_training.sh` | Pauses llama-server during training |
| TTS synthesis worker | `pi4-worker-01` (`192.168.1.196`) | `/opt/raphael-tts/` | ONNX inference on port 8880 |
| Kokoro TTS | `orin-nano` | `/opt/raphael-tts/` | Kokoro model engine |

---

## 2. What Each Component Does

### GPT-SoVITS Fine-Tuning (Orin Nano)

`run_sage_finetune.py` executes a **5-step pipeline** against eight verified Great Sage voice clips (IDs 0008–0161):

1. **Dataset prep** — Extracts vocals from isolated stems via UVR-MDX-NET, applies highpass filtering at 80 Hz, resamples to 32 kHz mono PCM, and writes a `train.list` manifest.
2. **Phoneme & BERT feature extraction** — Runs GPT-SoVITS's built-in preprocessing using `chinese-roberta-wwm-ext-large` for BERT and `chinese-hubert-base` for HuBERT features.
3. **SoVITS (s2) fine-tuning** — Trains the acoustic model from pretrained `s2G2333k.pth` / `s2D2333k.pth` in FP32 mode.
4. **GPT (s1) fine-tuning** — Trains the text-to-semantic-token model from `s1bert25hz-5kh-longer-epoch=12-step=369668.ckpt`.
5. **Weight export** — Copies final `.pth` / `.ckpt` files into `/opt/gpt-sovits/custom_weights/`.

The Ansible playbook `finetune-gpt-sovits.yml` automates this: it **stops** `raphael-tts` and `gpt-sovits-backend` systemd services to free the Orin Nano's unified memory, runs the script asynchronously (30-minute timeout), then **restarts** both services and waits for port **9880** to open.

### Nightly Quality Evaluation (`nightly_tts_trainer.py`)

A nightly loop that:

- Synthesizes **benchmark prompts** via the local GPT-SoVITS backend on `127.0.0.1:9880`.
- Computes **MFCC profiles** (20 coefficients, mean + std, L2-normalized) from reference clips using `librosa`.
- Compares candidate output against reference embeddings to score quality.
- Logs results to `state.json` and `history.jsonl` under `/opt/raphael-tts-dataset/nightly_eval/`.
- Triggers re-training if quality drops below threshold, backing up previous weights to `backup_prev/`.

### Piper Training (z170n)

Deployed by `deploy_raphael_train_z170n.yml`. The playbook:

- Installs system dependencies (ffmpeg, espeak-ng, libsndfile, build-essential).
- Clones the **Piper** repo from `rhasspy/piper` on GitHub.
- Creates a Python venv with the full ML/audio stack: PyTorch, librosa, demucs, speechbrain, faster-whisper, pytorch-lightning, onnxruntime.
- Installs `piper-train` in editable mode and builds the `monotonic_align` Cython extension.
- Downloads the **en_US-amy-medium** base checkpoint from HuggingFace for transfer learning.
- Deploys `run_training.sh`, a wrapper that **pauses llama-server** during training to reclaim GPU memory, then resumes it afterward.

### TTS Synthesis Worker (pi4-worker-01)

Deployed via `deploy_raphael_tts_alpine.yml` on `pi4-worker-01` (`192.168.1.196`). Runs an **OpenRC** service (`raphael-tts`) on port **8880** using native `py3-onnxruntime` + `espeak-ng` with the `en_US-amy-medium.onnx` model. The `raphael_speak.py` wrapper handles text normalization, ONNX inference, and WAV output.

### Kokoro TTS (Orin Nano)

Deployed via `deploy-orin-kokoro.yml`. Provides a Kokoro model engine at `/opt/raphael-tts/` on the Orin Nano with lazy-loaded model initialization.

---

## 3. How It's Wired Together

### Deployment Flow

```
homelab-iac/
├── finetune-gpt-sovits.yml    → orin-nano (GPT-SoVITS training)
├── deploy_raphael_train_z170n.yml → z170n (Piper training)
├── deploy_raphael_tts_alpine.yml  → pi4-worker-01 (ONNX inference)
└── deploy-orin-kokoro.yml     → orin-nano (Kokoro engine)
```

### Key Ports & Services

- **9880** — GPT-SoVITS backend on `orin-nano` (inference + eval API)
- **8880** — ONNX TTS synthesis on `pi4-worker-01` (`192.168.1.196`)
- **8090** — Raphael Great Sage HUD on `ai-master` (`127.0.0.1`)

### Data Flow

1. **Raw audio** → UVR stem isolation → `/opt/raphael-tts-dataset/isolated/`
2. **Isolated stems** → `run_sage_finetune.py` → fine-tuned weights in `/opt/gpt-sovits/custom_weights/`
3. **Nightly eval** → synthesizes via port 988

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 06:31 AM EST.*
