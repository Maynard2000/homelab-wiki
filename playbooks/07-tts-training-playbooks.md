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

The primary synthesis engine. It uses a two-stage architecture: a BERT-based text encoder feeds a GPT-style autoregressive model that generates mel spectrograms, which a SoVITS decoder converts to waveform audio. The engine listens on **port 9880** and exposes endpoints for synthesis, weight hot-swap (`/set_gpt_weights`, `/set_sovits_weights`), and health checks.

### TTS Adapter Sidecar (orin-nano)

A FastAPI application at `/opt/raphael-multimodal/tts` that sits in front of the GPT-SoVITS backend. It provides:

- **Voice profile management** — loads `/opt/gpt-sovits/custom_weights/best_voice_profile.json` for reference audio, sampling parameters (top_k=5, top_p=0.85, temperature=0.55), and speed factor (1.06×).
- **Weight hot-swap** — before each synthesis request, it checks whether the profile's GPT/SoVITS weight paths differ from what's currently loaded and calls the backend's swap endpoints if needed.
- **Cadence normalization** — rewrites "Great Sage" speech patterns (e.g., converting "Notice." to "Notice," for natural prosody).
- **Streaming responses** — chunks backend audio in 4096-byte segments for low-latency playback.

### Piper TTS Server (pi4-worker-01)

A lightweight fallback using the `en_US-amy-medium` ONNX model via `onnxruntime` with CPU execution. It applies custom DSP:

- **+4% pitch lift** for a youthful/crystalline tone
- **11ms harmonic shimmer** at 18% wet mix for a subtle "Voice of the World" effect
- **Deadpan synthesis scales**: noise_scale=0.25, length_scale=0.88, noise_w=0.30

Text is phonemized via `espeak-ng` IPA output, mapped through the model's phoneme ID map, then fed to the ONNX session.

### Piper Training Pipeline (z170n)

Deployed via `deploy_raphael_train_z170n.yml`. Installs system dependencies (ffmpeg, espeak-ng, libsndfile, build-essential), creates a Python venv at `/opt/raphael-train/.venv`, and downloads a base checkpoint from Hugging Face (`rhasspy/piper-checkpoints`). Used for supplementary voice model experiments on the GTX 1080 Ti.

### Nightly Training Loop (orin-nano)

`nightly_tts_trainer.py` orchestrates autonomous fine-tuning:

1. **Prepares** 8 verified clips (IDs 0008–0161) — trims silence, applies 80Hz highpass, resamples to 32kHz mono.
2. **Fine-tunes** via `run_sage_finetune.py` (5-step pipeline: phoneme extraction → BERT features → GPT training → SoVITS training → weight export).
3. **Evaluates** candidate output against 3 benchmark prompts using MFCC profile similarity (20-dim MFCC mean+std vectors, cosine-normalized).
4. **Promotes** the best checkpoint to `custom_weights/` with a backup of the previous best in `backup_prev/`.
5. **Tracks** state in `state.json` and appends history to `history.jsonl`.

---

## 3. How It's Deployed & Wired Together

### Ansible Playbooks

| Playbook | Target | Function |
|----------|--------|----------|
| `deploy_tts.yml` | `pi4-worker-01` | Writes Piper server.py, restarts service |
| `deploy_raphael_train_z170n.yml` | `z170n` | Full training env setup |
| `deploy-orin-multimodal.yml` | `orin-nano` | Deploys TTS sidecar + multimodal stack |

### Data Flow

```
User Request
    → TTS Adapter (orin-nano, FastAPI)
        → normalize text cadence
        → sync weights to GPT-SoVITS backend (port 9880)
        → stream synthesis response
    ← WAV chunks (4096 bytes each)

Fallback Path:
User Request
    → Piper Server (pi4-worker-01)
        → espeak-ng phonemization
        → ONNX inference (CPU)
        → DSP (pitch + shimmer)
    ← WAV bytes
```

### Key Ports & Endpoints

- **GPT-SoVITS backend**: `127.0.0.1:9880` on orin-nano (internal only)
- **TTS Adapter**: exposed via the multimodal stack on orin-nano
- **Piper server**: `pi4-worker-01` (HTTP, ThreadingHTTPServer)

### Training Data Pipeline

Source audio lives in `/opt/raphael-tts-dataset/isolated/` as UVR-separated vocal stems (MDX-NET-Inst_HQ_3). The fine-tune runner copies and processes these into `/opt/raphael-tts-dataset/train_sage/wavs/` with naming convention `sage_{clip_id}.wav`. A `train.list` file maps each WAV to its transcript text for supervised training.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 08:10 AM EST.*
