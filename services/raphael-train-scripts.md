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

1. **Dataset prep** — Each source clip is isolated via UVR-MDX-NET (vocal separation), then re-processed through `ffmpeg`: highpass at 80 Hz, resampled to 32 kHz mono PCM S16LE. A `train.list` file maps each WAV to its transcript and language code.
2. **Phoneme & BERT feature extraction** — Uses `chinese-roberta-wwm-ext-large` for BERT embeddings and `chinese-hubert-base` for HuBERT features. These capture linguistic and prosodic structure.
3. **SoVITS (s2) training** — Fine-tunes the semantic-to-acoustic model (`s2G2333k.pth` / `s2D2333k.pth`) in FP32 mode (`is_half=False`) to fit the Great Sage timbre.
4. **GPT (s1) training** — Fine-tunes the autoregressive token model (`s1bert25hz-5kh-longer-epoch=12-step=369668.ckpt`) for prosody and pacing.
5. **Weight export** — Final `.pth` and `.ckpt` files are copied to `/opt/gpt-sovits/custom_weights/` with a backup of the previous generation in `backup_prev/`.

The Ansible playbook `finetune-gpt-sovits.yml` orchestrates this end-to-end: it **stops** `raphael-tts` and `gpt-sovits-backend` systemd services to free the Orin Nano's unified memory, runs the training script asynchronously (1800 s timeout, 15 s poll), then **restarts** both services and waits for port **9880** to open.

### Nightly Quality Evaluation & Re-Training (`nightly_tts_trainer.py`)

This script runs on a nightly schedule and performs a closed-loop quality cycle:

- **Synthesis** — Sends three benchmark prompts (e.g., *"Notice, power distribution across all cluster nodes is stable…"*) to the GPT-SoVITS backend on `127.0.0.1:9880` with `top_k=5`, `top_p=0.85`, `temperature=0.6`.
- **MFCC scoring** — Extracts 20-bin MFCC profiles (mean + std, L2-normalized) from both the reference clip and each candidate output using `librosa`. Cosine similarity against the reference determines quality.
- **State tracking** — Writes results to `state.json` and appends to `history.jsonl` in `/opt/raphael-tts-dataset/nightly_eval/`. If quality drops below threshold, it triggers a re-training run.

### Piper Training (z170n)

The `deploy_raphael_train_z170n.yml` playbook sets up a full Piper training environment:

- Installs system dependencies (`ffmpeg`, `espeak-ng`, `libsndfile1`, `build-essential`).
- Clones the `rhasspy/piper` repo and creates a Python venv with the full ML stack: PyTorch, `librosa`, `demucs`, `speechbrain`, `faster-whisper`, `pytorch-lightning`, `onnxruntime`.
- Builds the `monotonic_align` Cython extension required by VITS-based Piper training.
- Downloads the `en_US-amy-medium` checkpoint from Hugging Face as a transfer-learning base.
- Deploys `run_training.sh`, a wrapper that **pauses llama-server** during training to avoid GPU memory contention, then resumes it afterward.

### Multimodal Voice Pipeline (Frontend)

Per `VOICE_PIPELINE.md`, Raphael uses a **two-hop acoustic synthesis pipeline**:

- Responses open with one of **10 canonical markers** (`Notice.`, `Answer.`, `Affirmative.`, etc.), each pre-generated as a WAV with 65% F0 pitch flattening (via `parselmouth`), RVC v2 conversion, and Whisper `word_end` trimming.
- Openers are served from `/static/openers/` at **0 ms latency**, followed by a **380 ms cadence pause**.
- The spoken body is synthesized by the fine-tuned backend model.
- Achieved **0.645 ECAPA-TDNN cosine similarity** against the 68-clip verified English dub centroid.

---

## 3. How It's Deployed & Wired Together

### Ports & Services

| Service | Port | Host |
|---|---|---|
| GPT-SoVITS backend | 9880 | `orin-nano` |
| TTS synthesis (ONNX) | 8880 | `worker-01` (`192.168.1.196`) |

- **`raphael-tts`** and **`gpt-sovits-backend`** are systemd units on `orin-nano`. The Ansible playbook stops them before training and restarts them after, using `ansible.builtin.systemd` and `ansible.builtin.wait_for` (120 s timeout on port 9880).
- On `z170n`, `run_training.sh` wraps the Piper training run with a llama-server pause/resume cycle to prevent OOM on the shared GTX 1080 Ti.

### Data Flow

1. **Source audio** → UVR-MDX-NET vocal isolation → `/opt/raphael-tts

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 06:15 AM EST.*
