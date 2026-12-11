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

1. **Dataset prep** — Isolates vocals from source clips via ffmpeg (highpass 80 Hz, resample to 32 kHz mono PCM), writes a `train.list` manifest mapping each WAV to its transcript.
2. **Phoneme & BERT feature extraction** — Runs GPT-SoVITS's text frontend using `chinese-roberta-wwm-ext-large` for BERT embeddings and `chinese-hubert-base` for HuBERT features.
3. **SoVITS (s2) training** — Fine-tunes the acoustic model from pretrained `s2G2333k.pth` / `s2D2333k.pth` checkpoints in FP32 mode (`is_half=False`) to preserve quality on the Orin's ARM GPU.
4. **GPT (s1) training** — Fine-tunes the duration/pitch predictor from `s1bert25hz-5kh-longer` checkpoint.
5. **Weight export** — Copies final `.pth` / `.ckpt` files into `/opt/gpt-sovits/custom_weights/` for the inference backend to load.

The Ansible playbook `finetune-gpt-sovits.yml` wraps this: it **stops** `raphael-tts` and `gpt-sovits-backend` systemd services to free the Orin Nano's unified memory, runs the script asynchronously (30-minute timeout, 15-second poll), then **restarts** both services and waits for port **9880** to open.

### Nightly Quality Evaluation & Re-Training (Orin Nano)

`nightly_tts_trainer.py` runs on a schedule and performs:

- **MFCC profiling** — Extracts 20-bin MFCC mean+std vectors from reference WAVs using librosa, L2-normalized for cosine similarity.
- **Synthesis benchmark** — Sends three fixed benchmark prompts to the GPT-SoVITS backend at `127.0.0.1:9880` (HTTP), collecting candidate WAVs.
- **Similarity scoring** — Compares candidate MFCC profiles against reference profiles; writes results to `state.json` and appends to `history.jsonl`.
- **Conditional re-training** — If quality drops below threshold, triggers a fresh fine-tune cycle and backs up previous weights to `backup_prev/`.

### Piper Training Pipeline (z170n)

Deployed by `deploy_raphael_train_z170n.yml`, this sets up a full Piper training environment:

- **System deps** — ffmpeg, espeak-ng, libsndfile, build-essential, python3-venv.
- **Python stack** — PyTorch, librosa, demucs, speechbrain, faster-whisper, pytorch-lightning, onnxruntime installed into `/opt/raphael-train/.venv`.
- **Piper source** — Cloned from `github.com/rhasspy/piper` (master), with `piper-train` installed `--no-deps` and the `monotonic_align` Cython extension compiled.
- **Base checkpoint** — Downloads `en_US-amy-medium` (epoch 1999, step 164000) from HuggingFace for transfer learning.
- **Resource management** — `run_training.sh` pauses `llama-server` during training to avoid GPU memory contention on the GTX 1080 Ti.

### TTS Synthesis (worker-01)

The `deploy_raphael_tts_alpine.yml` playbook deploys a lightweight ONNX-based synthesis wrapper (`raphael_speak.py`) using `onnxruntime` and espeak-ng phonemization. It processes text through a reference clip (`raphael_ref_predator.wav`, 22050 Hz mono) and outputs synthesized speech.

---

## 3. How It's Wired Together

### Deployment Flow

```
homelab-iac/
├── playbooks/
│   ├── deploy_raphael_train_z170n.yml   → z170n Piper setup
│   ├── deploy_raphael_tts_alpine.yml    → worker-01 ONNX synthesis
│   └── finetune-gpt-sovits.yml          → orin-nano fine-tune run
├── files/
│   └── run_sage_finetune.py             → 5-step training script
```

### Key Ports & Services

- **`orin-nano`** — GPT-SoVITS backend listens on **port 9880** (HTTP). Systemd units: `gpt-sovits-backend`, `raphael-tts`.
- **`worker-01`** (`192.168.1.196`) — ONNX TTS inference on **port 8880**.
- **`z170n`** — Training-only; `llama-server` is paused during training windows.

### Data Flow

1. Raw voice clips live in `/opt/raphael-tts-dataset/isolated/` on `orin-nano`.
2. `run_sage_finetune.py` preprocesses → trains → exports weights to `/opt/gpt-sovits/custom_weights/`.
3. `gpt-sovits-backend` loads the latest weights and serves synthesis on port 9880.
4. `nightly_tts_trainer.py` benchmarks quality nightly; triggers re-training if scores degrade.
5. On `z

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 09:28 PM EST.*
