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

1. **Dataset prep** — Isolates vocals from source clips via ffmpeg (highpass 80 Hz, resample to 32 kHz mono PCM), writes `train.list` with pipe-delimited path/text entries.
2. **Phoneme & BERT feature extraction** — Runs GPT-SoVITS `data_preparation` using `chinese-roberta-wwm-ext-large` for BERT and `chinese-hubert-base` for HuBERT features.
3. **SoVITS (s2) fine-tuning** — Trains the VITS-based acoustic model from pretrained `s2G2333k.pth` / `s2D2333k.pth` discriminators in FP32 (`is_half=False`) on CUDA device 0.
4. **GPT (s1) fine-tuning** — Trains the text-to-semantic-token model from `s1bert25hz-5kh-longer` checkpoint.
5. **Weight export** — Copies final `.pth` / `.ckpt` into `/opt/gpt-sovits/custom_weights/` for the inference backend.

The Ansible playbook `finetune-gpt-sovits.yml` automates this end-to-end: it **stops** `raphael-tts` and `gpt-sovits-backend` systemd services to free the Orin Nano's unified memory, runs the script asynchronously (30-minute timeout, 15-second poll), then **restarts** both services and waits for port **9880** to open.

### Nightly Quality Evaluation (`nightly_tts_trainer.py`)

A standalone Python script that runs on a schedule against the GPT-SoVITS backend at `127.0.0.1:9880`:

- **MFCC profiling** — Extracts 20-bin MFCC mean+std vectors from reference clips using `librosa` for similarity scoring.
- **Benchmark synthesis** — Generates speech for three fixed benchmark prompts via the TTS API (top_k=5, top_p=0.85, temperature=0.6).
- **State tracking** — Writes per-run results to `state.json` and appends to `history.jsonl` in `/opt/raphael-tts-dataset/nightly_eval/`.
- **Re-training trigger** — If quality degrades, backs up current weights to `backup_prev/` and re-runs the fine-tune pipeline.

### Piper Training (z170n)

Deployed by `deploy_raphael_train_z170n.yml`:

- Installs system dependencies (ffmpeg, espeak-ng, libsndfile, build-essential).
- Clones the `rhasspy/piper` repo and installs `piper-train` in editable mode with a Cython `monotonic_align` extension.
- Downloads the `en_US-amy-medium` base checkpoint (~164k steps) for transfer learning.
- `run_training.sh` wraps execution: it **pauses llama-server** before training and resumes it afterward, preventing GPU contention on the shared GTX 1080 Ti.

### TTS Synthesis Worker (pi4-worker-01)

Deployed via `deploy_raphael_tts_alpine.yml` on Alpine Linux with OpenRC. Runs `raphael_speak.py`, a native ONNX Runtime wrapper using `en_US-amy-medium.onnx` + espeak-ng phonemization on **port 8880**. A reference clip (`raphael_ref_predator.wav`) is preprocessed with ffmpeg (highpass, silence removal, resample to 22050 Hz mono) for voice cloning.

### Kokoro TTS (Orin Nano)

Deployed via `deploy-orin-kokoro.yml`. Provides a lazy-loaded Kokoro engine singleton (`get_engine()`) that initializes from model and voice files at `/opt/raphael-tts/`, raising `RuntimeError` if either is missing.

---

## 3. How It's Wired Together

### Ports & Services

| Service | Host | Port |
|---|---|---|
| GPT-SoVITS backend | `orin-nano` | 9880 |
| TTS synthesis (ONNX) | `pi4-worker-01` (`192.168.1.196`) | 8880 |

### Data Flow

1. **Source clips** live in `/opt/raphael-tts-dataset/isolated/` (UVR-separated vocals).
2. `run_sage_finetune.py` preprocesses → trains → exports weights to `/opt/gpt-sovits/custom_weights/`.
3. `gpt-sovits-backend` loads the latest weights and serves synthesis on port 9880.
4. `nightly_tts_trainer.py` hits port 9880, scores output quality, and triggers re-training if needed.
5. On z170n, Piper training runs independently with the amy_medium base checkpoint, producing a fine-tuned Piper voice model.
6. The pi4-worker-01 synthesis worker serves lightweight ONNX inference for edge use cases.

### Deployment Orchestration

All deployments are **Ansible playbooks** in `homelab-iac`:

- `finetune-gpt-sovits.yml` — targets `orin-nano`, manages service lifecycle around training.
- `deploy_raphael_train_z170n.yml` — targets `z170n`,

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 06:58 PM EST.*
