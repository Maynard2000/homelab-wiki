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

1. **Dataset prep** — Each source clip (isolated via UVR-MDX-NET) is resampled to 32 kHz mono PCM via `ffmpeg`, then written into a `train.list` manifest with the format `path|experiment_name|language|transcript`.
2. **Phoneme & BERT feature extraction** — GPT-SoVITS extracts HuBERT features and BERT token embeddings from the reference audio and text pairs.
3. **SoVITS (s2) fine-tune** — The s2G/s2D generator-discriminator pair is fine-tuned in FP32 (no half-precision on ARM) using the pretrained `s2G2333k.pth` / `s2D2333k.pth` checkpoints.
4. **GPT (s1) fine-tune** — The s1 BERT-based text-to-semantic-token model is fine-tuned from `s1bert25hz-5kh-longer` checkpoint.
5. **Weight export** — Final `.pth` and `.ckpt` files are copied into `/opt/gpt-sovits/custom_weights/`.

The Ansible playbook `finetune-gpt-sovits.yml` orchestrates this end-to-end: it **stops** the `raphael-tts` and `gpt-sovits-backend` systemd services to free the Orin Nano's unified memory, runs the training script asynchronously (up to 1800 s), then **restarts** both services and waits for port **9880** to open.

### Nightly Quality Evaluation (`nightly_tts_trainer.py`)

A nightly loop that:

- Synthesizes three **benchmark prompts** through the local GPT-SoVITS backend (port 9880).
- Computes **MFCC profiles** (20 coefficients, mean + std, L2-normalized) for each candidate output and the reference clip using `librosa`.
- Scores cosine similarity between candidate and reference embeddings.
- Appends results to `history.jsonl` and updates `state.json` with the latest quality metrics.
- Backs up previous weights to `backup_prev/` before any re-training cycle.

### Piper Training (z170n)

The `deploy_raphael_train_z170n.yml` playbook sets up a complete Piper training environment:

- Installs system dependencies (`ffmpeg`, `espeak-ng`, `libsndfile1`, build tools).
- Clones the `rhasspy/piper` repo and builds the `monotonic_align` Cython extension.
- Downloads the **en_US-amy-medium** base checkpoint for transfer learning.
- Creates a Python venv with the full ML/audio stack: PyTorch, `librosa`, `demucs`, `speechbrain`, `faster-whisper`, `pytorch-lightning`, `onnxruntime`.
- Deploys `run_training.sh`, a wrapper that **pauses llama-server** during training to avoid GPU memory contention on the shared GTX 1080 Ti.

### Frontend Cue Splitter (Voice Pipeline)

Per `VOICE_PIPELINE.md`, responses open with one of **10 canonical Great Sage markers** (`Notice.`, `Answer.`, `Affirmative.`, etc.). Each opener is a pre-generated WAV file served from `/static/openers/` with:

- Comma-carrier prosody and 65% F0 pitch-contour flattening (via `parselmouth`).
- RVC v2 voice conversion.
- Whisper `word_end` trimming.
- 0 ms load time + 380 ms cadence pause before the spoken body.

This achieves **0.645 ECAPA-TDNN cosine similarity** against the 68-clip verified English dub centroid.

---

## 3. How It Is Deployed & Wired Together

### Ports & Services

| Service | Port | Host |
|---|---|---|
| GPT-SoVITS backend | 9880 | `orin-nano` |
| Kokoro TTS | (varies) | `orin-nano` |

- `gpt-sovits-backend` — systemd unit serving the fine-tuned model on port 9880. The nightly trainer and the Ansible playbook both target this port for synthesis and health checks.
- `raphael-tts` — systemd unit for the Kokoro TTS engine, stopped during GPT-SoVITS fine-tuning to free memory.

### Ansible Playbook Flow

1. **`finetune-gpt-sovits.yml`** → targets `orin-nano`, stops inference services, copies `run_sage_finetune.py`, runs training (async, 1800 s timeout), restarts services, waits for port 9880.
2. **`deploy_raphael_train_z170n.yml`** → targets `z170n` (or `target_worker` variable), installs deps, clones Piper, builds Cython extensions, downloads base checkpoint, deploys `run_training.sh`.

### Data Flow

```
Source clips (UVR-isolated) → ffmpeg resample → train.list manifest
  → GPT-SoVITS 5-step pipeline → custom_weights/*.pth
  → nightly_tts_trainer.py evaluates via port 9880
  → history.jsonl + state.json track quality over time
```

### Key Paths

- **Training scripts:** `/opt/raphael-tts-dataset/train_sage/` (Orin), `/opt/raphael-train/` (z170n)
- **Weights:** `/opt/gpt-sovits/custom_weights/` with `backup_prev/

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 05:02 AM EST.*
