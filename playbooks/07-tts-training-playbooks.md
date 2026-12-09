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

### GPT-SoVITS v2 Engine (orin-nano)

The core synthesis engine. GPT-SoVITS v2 performs zero-shot and few-shot voice cloning: given a short reference audio clip, it can generate speech in that voice for arbitrary text. The engine exposes an HTTP API on **port 9880** with endpoints for synthesis (`/tts`), weight hot-swap (`/set_gpt_weights`, `/set_sovits_weights`), and health checks.

### TTS Adapter Sidecar (orin-nano)

A FastAPI application (`tts_adapter_server.py`) that sits in front of the GPT-SoVITS engine. It provides:

- **OpenAI-compatible endpoint** at `/v1/audio/speech` for drop-in compatibility
- **Cadence normalization** — rewrites Great Sage catchphrases ("Notice." → "Notice,") for natural prosody
- **Weight hot-swap** — reads `/opt/gpt-sovits/custom_weights/best_voice_profile.json` and syncs GPT/SoVITS weights to the backend automatically
- **DSP post-processing** — applies speed factor (default 1.06×) and optional pitch/shimmer effects
- **Streaming support** — chunks audio back to the client as it's generated

Default voice profile uses reference clip `sage_0026_trim.wav` with `top_k=5`, `top_p=0.85`, `temperature=0.55`.

### Piper TTS Server (pi4-worker-01)

A lightweight fallback using ONNX Runtime on CPU. Deployed via `deploy_tts.yml`, it:

- Loads `en_US-amy-medium.onnx` model
- Converts text → IPA phonemes via `espeak-ng`
- Applies **Raphael DSP**: +4% pitch lift (youthful/crystalline tone) and an 11ms harmonic shimmer at 18% wet mix
- Uses tuned inference scales: `noise_scale=0.25` (deadpan), `length_scale=0.88` (crisp), `noise_w=0.30` (even cadence)
- Serves WAV over a simple `ThreadingHTTPServer` with `/health` and `/synthesize` endpoints

### Piper Training Pipeline (z170n)

Deployed via `deploy_raphael_train_z170n.yml`. Installs system dependencies (ffmpeg, espeak-ng, libsndfile, build-essential) and sets up a Python venv at `/opt/raphael-train/.venv`. Downloads pre-trained Piper checkpoints from HuggingFace for continued fine-tuning on Great Sage source material.

### Nightly Training Loop (orin-nano)

`nightly_tts_trainer.py` orchestrates autonomous model improvement:

1. **Prepares training clips** — trims, high-pass filters, and resamples 8 verified Great Sage WAV clips to 32kHz mono
2. **Runs fine-tune** — invokes `run_sage_finetune.py` (5-step GPT-SoVITS pipeline: phoneme extraction → BERT features → S2 GPT training → S2D discriminator → final checkpoint export)
3. **Evaluates** — synthesizes 3 benchmark prompts, computes MFCC similarity against reference clips
4. **Promotes** — if evaluation score exceeds threshold, copies new weights to `custom_weights/` and backs up previous best to `backup_prev/`
5. **Tracks history** — appends results to `history.jsonl` and updates `state.json`

---

## 3. How It's Deployed & Wired Together

### Deployment Playbooks

| Playbook | Target | Function |
|----------|--------|----------|
| `deploy_tts.yml` | `pi4-worker-01` | Writes Piper server.py, restarts service |
| `deploy_raphael_train_z170n.yml` | `z170n` | Installs deps, sets up training venv |
| `deploy-orin-multimodal.yml` | `orin-nano` | Deploys TTS sidecar adapter |

### Data Flow & Ports

```
Client Request
      │
      ▼
┌─────────────────────────────────────────┐
│  TTS Adapter (orin-nano)               │
│  FastAPI :8080 (or configured port)    │
│  /v1/audio/speech                      │
│    • normalize cadence                 │
│    • sync weights → backend            │
│    • proxy to GPT-SoVITS              │
└───────────────┬─────────────────────────┘
                │ HTTP
                ▼
┌─────────────────────────────────────────┐
│  GPT-SoVITS v2 (orin-nano)            │
│  :9880                                 │
│  • /tts (synthesis)                    │
│  • /set_gpt_weights (hot-swap)         │
│  • /set_sovits_weights (hot-swap)      │
└─────────────────────────────────────────┘

Fallback path:
Client → Piper (pi4-worker-01) :5000
         • espeak-ng → ONNX → DSP → WAV
```

### Key File Paths

- **Voice profile**: `/opt/gpt-sovits/custom_weights/best_voice_profile.json` — controls which weights and reference audio the adapter uses
- **DSP config**: `/opt/raphael-multimodal/tts/kokoro/raphael_dsp.json` — pitch/shimmer

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 11:16 AM EST.*
