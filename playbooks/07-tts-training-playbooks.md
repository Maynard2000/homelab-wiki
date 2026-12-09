# TTS Training & Voice Model Playbooks

## Overview

The homelab maintains a custom text-to-speech voice — the **"Great Sage"** — across three machines. **orin-nano** (NVIDIA Jetson Orin Nano) runs the primary GPT-SoVITS v2 engine for high-quality voice cloning and hosts a FastAPI sidecar adapter. **pi4-worker-01** (Raspberry Pi 4) runs a lightweight Piper ONNX-based fallback server. **z170n** (GTX 1080 Ti) hosts a supplementary Piper training pipeline. A nightly training loop autonomously fine-tunes the voice model, evaluates it against benchmark prompts, and promotes the best checkpoint automatically.

---

## 1. What Is Installed & Configured

| Component | Host (`IP`) | Path / Service | Purpose |
|-----------|-------------|----------------|---------|
| GPT-SoVITS v2 engine | `orin-nano` | `/opt/gpt-sovits/repo` | Core TTS model (voice cloning + synthesis) |
| Python venv | `orin-nano` | `/opt/gpt-sovits/venv` | Isolated Python 3.10 env with CUDA |
| Training dataset | `orin-nano` | `/opt/raphael-tts-dataset/train_sage` | 8 verified Great Sage clips (WAV) |
| Isolated source audio | `orin-nano` | `/opt/raphael-tts-dataset/isolated` | UVR-separated vocal stems |
| Custom weights | `orin-nano` | `/opt/gpt-sovits/custom_weights` | Trained `.pth` / `.ckpt` checkpoints |
| Nightly eval directory | `orin-nano` | `/opt/raphael-tts-dataset/nightly_eval` | Candidate WAVs, `state.json`, `history.jsonl` |
| TTS adapter (sidecar) | `orin-nano` | `/opt/raphael-multimodal/tts` | FastAPI proxy with DSP & weight hot-swap |
| Nightly training script | `orin-nano` | `nightly_tts_trainer.py` | Fine-tune + eval + promote loop |
| Fine-tune runner | `orin-nano` | `run_sage_finetune.py` | 5-step GPT-SoVITS fine-tune pipeline |
| Piper TTS server | `pi4-worker-01` | `/opt/piper/server.py` | Lightweight ONNX TTS fallback |
| Piper voice model | `pi4-worker-01` | `/opt/piper/voices/en_US-amy-medium.onnx` | Base Piper voice model |
| Piper training pipeline | `z170n` | `/opt/raphael-train` | Supplementary Piper training on GPU |

---

## 2. What Each Service Does

### GPT-SoVITS v2 (orin-nano)

The primary voice engine. GPT-SoVITS v2 performs zero-shot and few-shot voice cloning — given a short reference clip, it can synthesize new speech in that voice. The system uses **8 verified Great Sage clips** (IDs 0008, 0009, 0021, 0026, 0038, 0113, 0134, 0161) as the training corpus.

### TTS Adapter Sidecar (orin-nano)

A FastAPI server (`tts_adapter_server.py`) that sits in front of the GPT-SoVITS backend on port **9880**. It provides:

- **`/health`** — returns engine status, active weights, and voice profile
- **`/v1/audio/speech`** — accepts text, normalizes "Great Sage" cadence (e.g., converts `"Notice."` → `"Notice,"`), syncs backend weights via hot-swap, and streams WAV audio back
- **Voice profile** loaded from `/opt/gpt-sovits/custom_weights/best_voice_profile.json` with defaults: `top_k=5`, `top_p=0.85`, `temperature=0.55`, `speed_factor=1.06`
- **DSP config** at `/opt/raphael-multimodal/tts/kokoro/raphael_dsp.json`

### Piper Fallback Server (pi4-worker-01)

A lightweight Python HTTP server using `onnxruntime` with `CPUExecutionProvider`. It:

- Converts text to phoneme IDs via `espeak-ng --ipa=3`
- Runs inference with tuned scales: `noise_scale=0.25` (deadpan), `length_scale=0.88` (crisp), `noise_w=0.30` (even cadence)
- Applies **Raphael DSP**: +4% pitch lift for a crystalline tone, plus an 11ms harmonic shimmer at 18% wet mix
- Outputs 16-bit mono WAV with proper RIFF headers

### Nightly Training Loop (orin-nano)

`nightly_tts_trainer.py` orchestrates the autonomous fine-tune cycle:

1. **Prepares** training WAVs — trims silence, applies highpass at 80Hz, resamples to 32kHz mono
2. **Fine-tunes** via `run_sage_finetune.py` (5-step pipeline: phoneme/BERT extraction → S2 pretrain → S2 finetune → S1 finetune → weight export)
3. **Evaluates** candidate output against 3 benchmark prompts using MFCC profile comparison
4. **Promotes** the best checkpoint to `custom_weights/` with backup of previous weights to `backup_prev/`
5. **Tracks** state in `state.json` and appends history to `history.jsonl`

### Piper Training Pipeline (z170n)

Deployed via `deploy_raphael_train_z170n.yml`. Installs system dependencies (ffmpeg, espeak-ng, libsndfile, build-essential), creates a Python venv at `/opt/raphael-train/.venv`, and downloads a pretrained Piper checkpoint from HuggingFace for further fine-tuning on the GTX 1080 Ti.

---

## 3. How It's Deployed & Wired Together

### Deployment Playbooks

| Playbook | Target | Role |
|----------|--------|------|
| `deploy_tts.yml` | `pi4-worker-01` | Writes `server.py`, restarts Piper |
| `deploy_raphael_train_z170n.yml` | `z170n` | Full Piper training env setup |
| `deploy-orin-multimodal.yml` | `orin-nano` | TTS sidecar + multimodal stack |

### Port & Data Flow

- **GPT-SoVITS backend** listens on `127.0.0.1:9880` on orin-nano
- **TTS adapter** proxies to the backend, exposing `/v1/audio/speech` for upstream consumers
- **Weight hot-swap**: the adapter calls `set_gpt_weights` and `set_sovits_weights` endpoints on the backend when the voice profile changes
- **Piper server** on pi4-worker-01 serves independently via its own HTTP handler
- **Nightly trainer** communicates with the GPT-SoVITS backend at `127.0.0.1:9880` for evaluation synthesis

### Fine-Tune Pipeline (run_sage_finetune.py)

The 5-step process uses pretrained models from `/opt/gpt-sovits/repo/GPT_SoVITS/pretrained_models/`:

- **BERT**: `chinese-roberta-wwm-ext-large`
- **HuBERT**: `chinese-hubert-base`
- **S2 Generator**: `s2G2333k.pth`
- **S2 Discriminator**: `s2D2333k.pth`
- **S1 BERT**: `s1bert25hz-5kh-longer-epoch=12-step=369668.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 05:03 AM EST.*
