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

1. **Dataset prep** — Each source clip from `/opt/raphael-tts-dataset/isolated/` (isolated via UVR-MDX-NET vocal separation) is resampled to 32 kHz mono PCM via `ffmpeg` with an 80 Hz high-pass filter. A `train.list` manifest is written mapping each WAV to the experiment name, language code `en`, and its ground-truth transcript.
2. **Phoneme & BERT feature extraction** — GPT-SoVITS's built-in data-prep module extracts HuBERT features and BERT token embeddings using the `chinese-roberta-wwm-ext-large` and `chinese-hubert-base` pretrained models.
3. **SoVITS (s2) training** — Fine-tunes the semantic-to-acoustic decoder (`s2G2333k.pth` / `s2D2333k.pth` pretrained weights) in FP32 mode (`is_half=False`) for the Orin Nano's ARM architecture.
4. **GPT (s1) training** — Fine-tunes the autoregressive text-to-token model (`s1bert25hz-5kh-longer` checkpoint) to learn the Great Sage's prosody and pacing.
5. **Weight export** — Final `.pth` and `.ckpt` files are copied into `/opt/gpt-sovits/custom_weights/` for the inference backend to load.

The Ansible playbook `finetune-gpt-sovits.yml` orchestrates this end-to-end: it **stops** the `raphael-tts` and `gpt-sovits-backend` systemd services to free the Orin Nano's unified memory, runs the training script asynchronously (up to 1800 s, polling every 15 s), then **restarts** both services and waits for port **9880** to open.

### Nightly Quality Evaluation (`nightly_tts_trainer.py`)

This script runs a continuous **evaluate → decide → re-train** loop:

- **Benchmark synthesis** — Three canonical Great Sage prompts are synthesized via the local GPT-SoVITS API at `127.0.0.1:9880` using the current weights.
- **MFCC profiling** — Each candidate WAV is compared against a reference clip using 20-dimensional MFCC (Mel-frequency cepstral coefficients) vectors (mean + std, L2-normalized) extracted via `librosa`.
- **State tracking** — Quality scores are appended to `history.jsonl` and the latest state is persisted in `state.json` under `/opt/raphael-tts-dataset/nightly_eval/`.
- **Backup & rollback** — Previous weights are backed up to `custom_weights/backup_prev/` before any re-training cycle, enabling rollback if quality degrades.

### Piper Training (z170n)

The `deploy_raphael_train_z170n.yml` playbook sets up a complete Piper training environment:

- **System deps** — Installs `ffmpeg`, `espeak-ng`, `libsndfile`, build tools, and Python 3 venv.
- **Python stack** — Creates a virtualenv at `/opt/raphael-train/.venv` with PyTorch, `librosa`, `demucs` (vocal separation), `speechbrain`, `faster-whisper`, `pytorch-lightning`, and `onnxruntime`.
- **Piper-train** — Clones the `rhasspy/piper` repo, installs `piper-train` in editable mode, and builds the `monotonic_align` Cython extension (required for VITS attention alignment).
- **Base checkpoint** — Downloads `amy_medium.ckpt` (164k steps, en_US) from Hugging Face as the transfer-learning starting point.
- **Resource management** — `run_training.sh` pauses `llama-server` during training to avoid GPU memory contention on the GTX 1080 Ti, then resumes it afterward.

### Two-Hop Acoustic Synthesis (Runtime)

At inference time, Raphael uses a **two-hop pipeline** with pre-cached openers:

- Responses begin with one of 10 canonical markers (`Notice.`, `Answer.`, `Confirmed.`, etc.), each served as a pre-generated WAV from `/static/openers/` with 65% F0 pitch flattening (via `parselmouth`), RVC v2 conversion, and Whisper `word_end` trimming — delivered in **0 ms** with a 380 ms cadence pause.
- The spoken body is then synthesized by the active TTS backend (GPT-SoVITS or Piper/Kokoro).
- Current quality: **0.645** ECAPA-TDNN cosine similarity against the 68-clip verified English dub centroid.

---

## 3. How It's Wired Together

### Deployment Flow

```
homelab-iac/
├── playbooks/
│   ├── finetune-gpt-sovits.yml    → orin-nano (GPT-SoVITS v2)
│   └── deploy_raphael_train_z170n.yml → z170n (Piper)
├── files/
│   └── run_sage_finetune.py       → copied to orin-nano
```

### Key Ports & Services

- **Port 9880** (`orin-nano`) — GPT-SoVITS inference API; the nightly trainer and the frontend

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 09:25 PM EST.*
