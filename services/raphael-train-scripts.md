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

1. **Dataset prep** — Each source clip from `/opt/raphael-tts-dataset/isolated/` (vocal-isolated via UVR-MDX-NET) is resampled to 32 kHz mono PCM via `ffmpeg` with an 80 Hz high-pass filter, then written into a `train.list` manifest.
2. **Phoneme & BERT feature extraction** — Uses `chinese-roberta-wwm-ext-large` for BERT embeddings and `chinese-hubert-base` for HuBERT features.
3. **SoVITS (s2) fine-tuning** — Trains the acoustic model from pretrained checkpoints `s2G2333k.pth` / `s2D2333k.pth` in FP32 mode (`is_half=False`).
4. **GPT (s1) fine-tuning** — Trains the text-to-semantic-token model from `s1bert25hz-5kh-longer-epoch=12-step=369668.ckpt`.
5. **Weight export** — Copies final `.pth` / `.ckpt` into `/opt/gpt-sovits/custom_weights/`.

The Ansible playbook `finetune-gpt-sovits.yml` orchestrates this end-to-end: it **stops** `raphael-tts` and `gpt-sovits-backend` systemd services to free the Orin Nano's unified memory, runs the script asynchronously (up to 1800 s), then **restarts** both services and waits for port **9880** to open.

### Nightly Quality Evaluation (`nightly_tts_trainer.py`)

A nightly loop that:

- **Synthesizes** three benchmark prompts via the GPT-SoVITS backend on `127.0.0.1:9880`.
- **Scores** each candidate WAV against a reference clip using **MFCC** (Mel-Frequency Cepstral Coefficients) profile cosine similarity (20 coefficients, mean + std, L2-normalized).
- **Persists** results to `state.json` and appends to `history.jsonl` in `/opt/raphael-tts-dataset/nightly_eval/`.
- **Backs up** previous weights to `backup_prev/` before any re-training cycle.

### Piper Training (z170n)

The `deploy_raphael_train_z170n.yml` playbook sets up a full Piper training environment:

- Installs system dependencies (`ffmpeg`, `espeak-ng`, `libsndfile1`, `build-essential`).
- Clones the `rhasspy/piper` repo and installs `piper-train` in editable mode with a Cython-built `monotonic_align` extension.
- Downloads the `en_US-amy-medium` checkpoint (epoch 1999, step 164000) as a transfer-learning base.
- Deploys `run_training.sh`, a wrapper that **pauses `llama-server`** during training to reclaim GPU memory, then resumes it afterward.

### Two-Hop Acoustic Synthesis (Runtime)

At inference time, Raphael uses a **frontend cue splitter**: responses open with one of 10 canonical markers (`Notice.`, `Answer.`, `Confirmed.`, etc.) served as pre-generated WAV files from `/static/openers/` (0 ms latency + 380 ms cadence pause). The spoken body is then synthesized by the fine-tuned model. Openers use comma-carrier prosody, 65% F0 pitch-contour flattening via `parselmouth`, RVC v2 conversion, and Whisper `word_end` trimming. Current similarity: **0.645** ECAPA-TDNN cosine against the 68-clip verified English dub centroid.

---

## 3. How It's Wired Together

### Ports & Services

| Service | Port | Host |
|---|---|---|
| GPT-SoVITS backend | 9880 | `orin-nano` |
| TTS synthesis (ONNX) | 8880 | `worker-01` (`192.168.1.196`) |

### Data Flow

1. **Source audio** → UVR-MDX-NET vocal isolation → `/opt/raphael-tts-dataset/isolated/`
2. **Isolated clips** → `ffmpeg` resample → `train.list` manifest
3. **Manifest** → GPT-SoVITS 5-step pipeline → custom weights in `/opt/gpt-sovits/custom_weights/`
4. **Nightly eval** → hits `127.0.0.1:9880` → MFCC scoring → `state.json` / `history.jsonl`
5. **Ansible** stops services → runs training → restarts services → waits for port 9880

### Key Paths

- **Training scripts**: `/opt/raphael-tts-dataset/train_sage/` (Orin), `/opt/raphael-train/` (z170n)
- **Weights**: `/opt/gpt-sovits/custom_weights/` with `backup_prev/` for rollback
- **Eval state**: `/opt/raphael-tts-dataset/nightly_eval/` (`state.json`, `history.jsonl`)
- **Pretrained models**: `/opt/gpt-sovits/repo/GPT_SoVITS/pretrained_models/`

---

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 05:33 PM EST.*
