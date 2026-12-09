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

1. **Dataset prep** — Isolates vocals from source clips via ffmpeg (highpass 80 Hz, resample to 32 kHz mono PCM), writes a `train.list` manifest.
2. **Phoneme & BERT feature extraction** — Runs GPT-SoVITS S2 preprocessing with Chinese-RoBERTa and HuBERT pretrained models.
3. **SoVITS (s2G) fine-tune** — Trains the VITS-based speech generation model in FP32 on the Orin's unified memory.
4. **GPT (s1bert) fine-tune** — Trains the autoregressive text-to-semantic-token model.
5. **Weight export** — Copies final `.pth`/`.ckpt` files to `/opt/gpt-sovits/custom_weights/`.

The Ansible playbook `finetune-gpt-sovits.yml` automates this end-to-end: it **stops** `raphael-tts` and `gpt-sovits-backend` systemd services to free unified memory, runs the training script asynchronously (30-minute timeout), then **restarts** both services and waits for port **9880** to open.

### Nightly Quality Evaluation (`nightly_tts_trainer.py`)

A self-contained loop that:

- Synthesizes **three benchmark prompts** via the GPT-SoVITS backend on `127.0.0.1:9880`.
- Extracts **MFCC profiles** (20 coefficients, mean + std, L2-normalized) from a reference clip and each candidate output using `librosa`.
- Computes **cosine similarity** between reference and candidate embeddings.
- Appends results to `history.jsonl` and updates `state.json` with the latest score.
- If quality drops below threshold, triggers a **re-train** cycle using the same `run_sage_finetune.py` pipeline, backing up previous weights to `backup_prev/`.

### Piper Training (z170n)

Deployed by `deploy_raphael_train_z170n.yml`:

- Installs system dependencies (ffmpeg, espeak-ng, libsndfile, build-essential).
- Clones the **Piper** repo from `rhasspy/piper` into `/opt/raphael-train/piper`.
- Creates a Python venv with the full ML stack: PyTorch, librosa, demucs, speechbrain, faster-whisper, pytorch-lightning, onnxruntime.
- Builds the `monotonic_align` Cython extension required by Piper's VITS training.
- Downloads the **en_US-amy-medium** base checkpoint for transfer learning.
- Deploys `run_training.sh`, which **pauses llama-server** during training to avoid GPU contention, then resumes it afterward.

### TTS Synthesis Worker (pi4-worker-01)

Deployed via `deploy_raphael_tts_alpine.yml` on Alpine Linux with OpenRC:

- Runs a native **ONNX Runtime** + **espeak-ng** synthesis wrapper (`raphael_speak.py`) on port **8880**.
- Uses `en_US-amy-medium.onnx` for inference.
- A reference clip (`raphael_ref_predator.wav`) is pre-processed with ffmpeg (highpass, silence removal, resample to 22050 Hz mono) for voice cloning prompts.

### Kokoro TTS (Orin Nano)

Deployed via `deploy-orin-kokoro.yml`, providing an alternative Kokoro model engine at `/opt/raphael-tts/` with a lazy-loaded singleton pattern (`get_engine()`) that validates model and voice files exist before initialization.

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

- **9880** — GPT-SoVITS inference backend on `orin-nano` (systemd: `gpt-sovits-backend`)
- **8880** — ONNX TTS synthesis on `pi4-worker-01` (`192.168.1.196`, OpenRC: `raphael-tts`)

### Data Flow

1. **Source audio** lives in `/opt/raphael-tts-dataset/isolated/` on `orin-nano` (UVR-separated vocal stems).
2. `run_sage_finetune.py` preprocesses clips → trains → exports weights to `/opt/gpt-sovits/custom_weights/`.
3. `gpt-sovits-backend` loads the latest weights and serves synthesis on port 9880.
4. `nightly_tts_trainer.py` queries port 9880, scores outputs against MFCC reference profiles, and triggers re-training if quality degrades.
5. On `z170n`, the Piper pipeline independently fine-tunes from the amy-medium base checkpoint, with `run_training.sh` managing GPU exclusivity against llama-server.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 03:50 PM EST.*
