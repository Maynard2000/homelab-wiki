# TTS Training & Voice Model Playbooks

## Overview

The homelab maintains a custom text-to-speech voice — the **"Great Sage"** — across three machines. **orin-nano** runs the primary GPT-SoVITS v2 engine for high-quality voice cloning and hosts a FastAPI sidecar adapter. **pi4-worker-01** runs a lightweight Piper ONNX-based fallback server. **z170n** (GTX 1080 Ti) hosts a supplementary Piper training pipeline. A nightly training loop autonomously fine-tunes the voice model, evaluates it against benchmark prompts, and promotes the best checkpoint automatically.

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
| Piper TTS server | `pi4-worker-01` | `/opt/piper/server.py` | Lightweight ONNX fallback synthesis |
| Piper training pipeline | `z170n` | `/opt/raphael-train` | Supplementary voice model training |

---

## 2. What Each Service Does

### GPT-SoVITS v2 (orin-nano)

The primary synthesis engine. It uses a two-stage architecture: a BERT-based text encoder feeds a GPT-style autoregressive model that generates mel spectrograms, which a SoVITS (VITS + HIFIGAN) decoder converts to waveform audio. The engine exposes a local HTTP API on **port 9880** with endpoints for synthesis (`/tts`), weight hot-swap (`/set_gpt_weights`, `/set_sovits_weights`), and health checks.

### TTS Adapter Sidecar (orin-nano)

A FastAPI application (`tts_adapter_server.py`) that sits in front of the GPT-SoVITS engine. It provides:

- **OpenAI-compatible endpoint** at `/v1/audio/speech` for drop-in compatibility
- **Cadence normalization** — rewrites "Great Sage" speech patterns (e.g., converts `"Notice. "` → `"Notice, "`)
- **Weight hot-swap** — reads `/opt/gpt-sovits/custom_weights/best_voice_profile.json` and syncs GPT/SoVITS weights to the backend automatically
- **DSP post-processing** — applies pitch and harmonic shimmer via `raphael_dsp.json`
- **Streaming** — chunks backend audio in 4 KB increments for low-latency playback

### Piper TTS Server (pi4-worker-01)

A lightweight fallback using ONNX Runtime with CPU inference. Deployed via `deploy_tts.yml`, it:

- Uses the `en_US-amy-medium` ONNX model at `/opt/piper/voices/`
- Converts text → IPA phonemes via `espeak-ng`, then maps to model IDs
- Applies **Raphael DSP**: +4% pitch lift (crystalline tone) and an 11 ms harmonic shimmer at 18% wet mix
- Synthesis parameters: `noise_scale=0.25` (deadpan), `length_scale=0.88` (crisp), `noise_w=0.30` (even cadence)
- Serves WAV over HTTP with a `/health` endpoint

### Piper Training Pipeline (z170n)

Deployed via `deploy_raphael_train_z170n.yml`. Installs system dependencies (ffmpeg, espeak-ng, libsndfile, build-essential) and sets up a Python venv at `/opt/raphael-train/.venv`. Pulls a pretrained checkpoint from HuggingFace (`rhasspy/piper-checkpoints`, amy medium, epoch 1999 / step 164000) for fine-tuning.

### Nightly Training Loop (orin-nano)

`nightly_tts_trainer.py` orchestrates autonomous fine-tuning:

1. **Prepares** 8 verified clips from `/opt/raphael-tts-dataset/isolated/` — trims silence, resamples to 32 kHz mono
2. **Fine-tunes** via `run_sage_finetune.py` (5-step pipeline: phoneme extraction → BERT features → S2 GPT training → S2 D training → S1 BERT training)
3. **Evaluates** candidate checkpoints against 3 benchmark prompts by synthesizing audio and comparing MFCC profiles (20-dim mean+std vectors) against reference clips
4. **Promotes** the best checkpoint to `/opt/gpt-sovits/custom_weights/` with previous weights backed up to `backup_prev/`
5. **Logs** results to `history.jsonl` and tracks state in `state.json`

---

## 3. How It's Deployed & Wired Together

### Deployment Playbooks

| Playbook | Target Host | What It Does |
|----------|-------------|--------------|
| `deploy_tts.yml` | `pi4-worker-01` | Writes Piper server.py, restarts service |
| `deploy_raphael_train_z170n.yml` | `z170n` | Installs deps, sets up venv, pulls checkpoint |
| `deploy-orin-multimodal.yml` | `orin-nano` | Deploys TTS sidecar adapter |

### Data Flow & Ports

- **Sidecar → Engine**: The FastAPI adapter on orin-nano proxies requests to GPT-SoVITS at `127.0.0.1:9880`
- **Weight sync**: Adapter calls `/set_gpt_weights` and `/set_sovits_weights` on the engine when `best_voice_profile.json` changes
- **Nightly eval**: `nightly_tts_trainer.py` hits `127.0.0.1:9880` directly for synthesis during benchmark evaluation
- **Piper fallback**: pi4-worker-01 serves independently; no cross-node dependency

### Key Paths Summary

- **Pretrained models**: `/opt/gpt-sovits/repo/GPT_SoVITS/pretrained_models/` (s2G2333k, s2D2333k, s1bert25hz, chinese-roberta, chinese-hubert)
- **Training list**: `/opt/raphael-tts-dataset/train_sage/train.list` (pipe-delimited: wav path | experiment name | language | transcript)
- **Voice profile**: `/opt/gpt-sovits/custom_weights/best_voice_profile.json` (gpt_weights, sovits_weights, ref_audio_path, top_k, top_p, temperature, speed_factor)
- **DSP config**: `/opt/raphael-multimodal/tts/kokoro/raphael_dsp

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 02:22 PM EST.*
