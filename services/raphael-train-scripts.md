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

1. **Dataset prep** — ffmpeg trims each isolated vocal clip to 32 kHz mono PCM, writes a `train.list` manifest.
2. **Phoneme & BERT feature extraction** — runs GPT-SoVITS `s2_pretrain` pipeline with Chinese-RoBERTa and HuBERT pretrained models.
3. **SoVITS (s2) fine-tune** — FP32 training of the VITS acoustic model using the extracted features.
4. **GPT (s1) fine-tune** — trains the text-to-semantic-token GPT stage.
5. **Weight export** — copies final `.pth` / `.ckpt` files into `/opt/gpt-sovits/custom_weights/`.

The Ansible playbook `finetune-gpt-sovits.yml` automates this end-to-end: it **stops** `raphael-tts` and `gpt-sovits-backend` systemd services to free the Orin Nano's unified memory, runs the script asynchronously (up to 1800 s), then **restarts** both services and waits for port **9880** to reopen.

### Nightly Quality Evaluation & Re-Training (Orin Nano)

`nightly_tts_trainer.py` runs a continuous quality loop:

- **MFCC benchmarking** — extracts 20-bin MFCC profiles from a reference clip and synthesizes three benchmark prompts via the GPT-SoVITS backend on `127.0.0.1:9880`.
- **Cosine similarity scoring** — compares candidate MFCC vectors against the reference; results are appended to `history.jsonl` and current state saved in `state.json`.
- **Automatic re-training** — if quality drops below threshold, the script triggers a fresh fine-tune cycle and backs up previous weights to `backup_prev/`.

### Piper Training Pipeline (z170n)

Deployed by `deploy_raphael_train_z170n.yml`:

- Installs system dependencies (ffmpeg, espeak-ng, libsndfile, build-essential).
- Clones the **Piper** repo from `rhasspy/piper` into `/opt/raphael-train/piper`.
- Creates a Python venv with the full ML/audio stack: PyTorch, librosa, demucs, speechbrain, faster-whisper, pytorch-lightning, onnxruntime.
- Builds the `monotonic_align` Cython extension required by Piper's VITS trainer.
- Downloads the **en_US-amy-medium** base checkpoint for transfer learning.
- Deploys `run_training.sh`, a wrapper that **pauses llama-server** during training to avoid GPU memory contention, then resumes it afterward.

### Raphael TTS Synthesis (Alpine / worker-01)

`deploy_raphael_tts_alpine.yml` deploys a lightweight ONNX-based synthesis wrapper:

- Prepares a clean reference clip (`raphael_ref_predator.wav`) via ffmpeg with noise reduction and resampling to 22050 Hz mono.
- Deploys `raphael_speak.py`, a Python script using **onnxruntime** and **espeak-ng** for phonemization, loading the voice model from `/opt/raphael-tts/models/`.

---

## 3. How It Is Deployed & Wired Together

### Deployment Flow

| Playbook | Target | Key Action |
|---|---|---|
| `finetune-gpt-sovits.yml` | `orin-nano` | Stop services → train → restart |
| `deploy_raphael_train_z170n.yml` | `z170n` | Full Piper env setup |
| `deploy_raphael_tts_alpine.yml` | Alpine worker | ONNX synth wrapper |

### Data Flow

1. **Source audio** lives in `/opt/raphael-tts-dataset/isolated/` on `orin-nano` (vocal-separated clips from UVR-MDX-NET).
2. `run_sage_finetune.py` preprocesses clips → trains → exports weights to `/opt/gpt-sovits/custom_weights/`.
3. `gpt-sovits-backend` (systemd) loads the latest weights and serves inference on **port 9880**.
4. `nightly_tts_trainer.py` queries port 9880, scores output quality, and triggers re-training if needed.
5. On `z170n`, `run_training.sh` pauses llama-server, runs Piper training against the amy-medium base, then resumes llama-server.
6. The Alpine worker (`worker-01`, `192.168.1.196`) runs lightweight ONNX inference on **port 8880** for fast TTS synthesis without heavy GPU dependency.

### Key Ports & Services

- **9880** — GPT-SoVITS v2 inference backend (orin-nano)
- **8880** — ONNX TTS synthesis (worker-01)
- **llama-server** — paused/resumed by `run_training.sh` on z170n during Piper training

All deployments are reproducible via `homelab-iac` Ansible playbooks, ensuring zero-drift configuration across nodes.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 03:58 AM EST.*
