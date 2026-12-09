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

### GPT-SoVITS v2 Engine (`orin-nano`)

The primary synthesis engine. It performs zero-shot and few-shot voice cloning using a reference audio clip plus its transcript. The engine exposes a local HTTP API on **port 9880** with endpoints for synthesis (`/tts`), weight hot-swap (`/set_gpt_weights`, `/set_sovits_weights`), and health checks.

### TTS Adapter Sidecar (`orin-nano`)

A FastAPI application (`tts_adapter_server.py`) that sits in front of the GPT-SoVITS engine. It provides:

- **OpenAI-compatible endpoint** at `POST /v1/audio/speech`
- **Cadence normalization** — rewrites "Great Sage" sentence openers (Notice, Answer, Confirmed, etc.) to a consistent comma-delimited style
- **Weight hot-swap** — reads `/opt/gpt-sovits/custom_weights/best_voice_profile.json` and pushes updated GPT/SoVITS weights to the backend automatically
- **Streaming** — chunks backend audio in 4 KB increments for low-latency playback
- **DSP profile** — loads `/opt/raphael-multimodal/tts/kokoro/raphael_dsp.json` for post-processing

Default voice profile uses `sage_0026_trim.wav` as the reference clip, `top_k=5`, `top_p=0.85`, `temperature=0.55`, and `speed_factor=1.06`.

### Piper TTS Server (`pi4-worker-01`)

A lightweight fallback using `onnxruntime` with the `en_US-amy-medium` ONNX model. Deployed via `deploy_tts.yml`. It applies custom **Raphael DSP**:

- **+4% pitch lift** for a crystalline tone
- **11 ms harmonic shimmer** at 18% wet mix (delay-based echo)
- **Deadpan synthesis scales**: `noise_scale=0.25`, `length_scale=0.88`, `noise_w=0.30`

Phonemization uses `espeak-ng --ipa=3` piped through the model's phoneme ID map.

### Piper Training Pipeline (`z170n`)

Deployed via `deploy_raphael_train_z170n.yml`. Installs `ffmpeg`, `espeak-ng`, `libsndfile1`, and build tools. Downloads a base checkpoint from HuggingFace (`rhasspy/piper-checkpoints`) and runs fine-tuning on the GTX 1080 Ti.

---

## 3. How It's Wired Together

### Nightly Training Loop (`nightly_tts_trainer.py`)

The autonomous fine-tune cycle on `orin-nano`:

1. **Prepare** — Trims and resamples 8 verified clips from `/opt/raphael-tts-dataset/isolated` to 32 kHz mono WAV via `ffmpeg`
2. **Fine-tune** — Invokes `run_sage_finetune.py` (5-step GPT-SoVITS pipeline: phoneme extraction → BERT features → S2 training → S1 training → weight export)
3. **Evaluate** — Synthesizes 3 benchmark prompts via the local engine on `127.0.0.1:9880`, computes MFCC similarity against reference clips using `librosa`
4. **Promote** — If the candidate scores higher than the current best (tracked in `state.json`), copies weights to `custom_weights/` and backs up the previous best to `backup_prev/`
5. **Log** — Appends results to `history.jsonl`

### Fine-Tune Pipeline (`run_sage_finetune.py`)

Five sequential steps executed inside `GPT_SoVITS/`:

1. Extract phonemes & BERT features (Chinese-RoBERTa + HuBERT)
2. Prepare S2 (VITS) training data
3. Train S2G (generator) from `s2G2333k.pth` pretrained weights
4. Train S1 (BERT predictor) from `s1bert25hz` checkpoint
5. Export final weights to `/opt/gpt-sovits/custom_weights/`

### Deployment Playbooks

| Playbook | Target | Role |
|----------|--------|------|
| `deploy_tts.yml` | `pi4-worker-01` | Writes Piper server, restarts service |
| `deploy_raphael_train_z170n.yml` | `z170n` | Installs deps, downloads checkpoint, sets up training venv |
| `deploy-orin-multimodal.yml` | `orin-nano` | Deploys TTS sidecar and multimodal stack |

### Data Flow Summary

```
[Source Audio (UVR stems)]
        │
        ▼
  orin-nano: run_sage_finetune.py ──► custom_weights/
        │                                    │
        ▼                                    ▼
  nightly_tts_trainer.py ◄── eval via :9880   tts_adapter_server.py
        │                                    │
        ▼                                    ▼
  state.json / history.jsonl         POST /v1/audio/speech
                                     (OpenAI-compatible)

  pi4-worker-01: Piper ONNX ──► fallback synthesis (no GPU needed)
  z170n: Piper training ──► supplementary model checkpoints

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 05:29 PM EST.*
