# TTS Training & Voice Model Playbooks

## Overview

The homelab maintains a custom text-to-speech voice — the **"Great Sage"** — across two machines: **orin-nano** (NVIDIA Jetson Orin Nano, primary GPU training and inference) and **pi4-worker-01** (Raspberry Pi 4, lightweight fallback). The system uses **GPT-SoVITS v2** for high-quality voice cloning on the Orin Nano and **Piper** (ONNX-based) as a lighter-weight server on the Pi 4. A nightly training loop autonomously fine-tunes the voice model, evaluates it against benchmark prompts, and promotes the best checkpoint automatically.

---

## 1. What Is Installed & Configured

| Component | Host | Path / Service | Purpose |
|-----------|------|----------------|---------|
| GPT-SoVITS v2 engine | orin-nano | `/opt/gpt-sovits/repo` | Core TTS model (voice cloning + synthesis) |
| Python venv | orin-nano | `/opt/gpt-sovits/venv` | Isolated Python 3.10 environment with CUDA 12.6 wheels |
| Training dataset | orin-nano | `/opt/raphael-tts-dataset/train_sage` | 8 verified Great Sage voice clips (WAV) + training lists |
| Isolated source audio | orin-nano | `/opt/raphael-tts-dataset/isolated` | UVR-separated vocal stems from anime source |
| Custom weights | orin-nano | `/opt/gpt-sovits/custom_weights` | Trained `.pth` / `.ckpt` checkpoints |
| Nightly eval directory | orin-nano | `/opt/raphael-tts-dataset/nightly_eval` | Candidate WAVs, `state.json`, `history.jsonl` |
| TTS adapter (sidecar) | orin-nano | `/opt/raphael-multimodal/tts` | FastAPI proxy with DSP, cadence normalization, weight hot-swap |
| Nightly training script | orin-nano | `/opt/raphael-tts-dataset/train_sage/autonomous_voice_optimizer.py` | Autonomous fine-tune + eval + promote loop |
| systemd timer | orin-nano | `raphael-tts-nightly-train.timer` | Triggers training daily at 03:00 |
| GPT-SoVITS backend | orin-nano | `gpt-sovits-backend` (systemd) | Inference API on port **9880** |
| Raphael TTS service | orin-nano | `raphael-tts` (systemd) | Adapter/sidecar service |
| Piper TTS server | pi4-worker-01 | `/opt/piper/server.py` | Lightweight ONNX TTS (en_US-amy-medium) with Raphael DSP |

---

## 2. What Each Service Does in Plain English

### GPT-SoVITS Engine (orin-nano)

The core neural TTS model. It takes text plus a reference audio clip and produces speech that mimics the reference voice's timbre. Version 2 uses a two-stage architecture: **S1** (BERT-based text-to-semantic tokens) and **S2** (VITS-based semantic-to-waveform). The engine runs as a systemd service (`gpt-sovits-backend`) on port **9880**, exposing an HTTP API for inference and weight hot-swapping.

### TTS Adapter Sidecar (orin-nano)

A FastAPI application (`tts_adapter_server.py`) that sits in front of the GPT-SoVITS backend. It provides:

- **Cadence normalization** — rewrites Sage-style sentence openers ("Notice." → "Notice,") for natural prosody.
- **Weight hot-swap** — reads `/opt/gpt-sovits/custom_weights/best_voice_profile.json` and calls the backend's `/set_gpt_weights` and `/set_sovits_weights` endpoints when new checkpoints are promoted.
- **Streaming synthesis** — proxies `/v1/audio/speech` requests to the backend, streaming 4 KB chunks back to the caller.
- **Speed factor** — applies a default 1.06× speed multiplier for the Sage voice.

### Nightly Training Loop (orin-nano)

The `autonomous_voice_optimizer.py` script (replacing the deprecated `nightly_tts_trainer.py`) runs as a oneshot systemd service triggered by `raphael-tts-nightly-train.timer` at **03:00 daily**. It:

1. Stops inference services to free the Orin Nano's unified memory.
2. Fine-tunes S1 and S2 stages on the 8 verified Great Sage clips.
3. Evaluates the new checkpoint against 3 benchmark prompts via the inference API.
4. Computes MFCC-based similarity scores and compares against historical results in `history.jsonl`.
5. Promotes the best checkpoint to `best_voice_profile.json` or rolls back.

### Piper TTS Server (pi4-worker-01)

A lightweight fallback running on the Raspberry Pi 4. It uses the **en_US-amy-medium** ONNX model with `onnxruntime` (CPU). The server applies **Raphael DSP**: a +4% pitch lift for a youthful/crystalline tone and an 11 ms harmonic shimmer at 18% wet mix. It exposes a simple HTTP server with `/health` and synthesis endpoints.

---

## 3. How It Is Deployed & Wired Together

### Ansible Playbooks

| Playbook | Target | Key Actions |
|----------|--------|-------------|
| `deploy-gpt-sovits.yml` | orin-nano | Installs system deps (git, cmake, ffmpeg, sox, CUDA 12.6, cuDNN 9), clones GPT-SoVITS repo, creates venv with JetPack 6 CUDA 12.6 wheels |
| `finetune-gpt-sovits.yml` | orin-nano | Stops `raphael-tts` and `gpt-sovits-backend`, prepares training directory, runs initial fine-tune on Great Sage clips |
| `nightly-tts-train.yml` | orin-nano | Removes deprecated trainer, deploys `autonomous_voice_optimizer.py`, configures systemd oneshot service + 03:00 timer |
| `deploy_tts.yml` | pi4-worker-01 | Writes `/opt/piper/server.py` with Piper ONNX inference + Raphael DSP, restarts service |

### systemd Units & Timer

The nightly training service is defined as:

```ini
[Service]
Type=oneshot
User=maynard
WorkingDirectory=/opt/raphael-tts-dataset/train_sage
Environment=LD_LIBRARY_PATH=/opt/gpt-sovits/venv/lib/python3.10/site-packages/nvidia/cudss/lib:...
ExecStart=/opt/gpt-sovits/venv/bin/python3 -u /opt/raphael-tts-dataset/train_sage/autonomous_voice_optimizer.py
```

The timer (`raphael-tts-nightly-train.timer`) is enabled and started at 03:00 daily.

### Data Flow

1. **Source audio** lives in `/opt/raphael-tts-dataset/isolated/` as UVR-separated vocal stems (e.g., `raphael_0008_(Vocals)_UVR-MDX-NET-Inst_HQ_3.wav`).
2. **Training preparation** (`run_sage_finetune.py`) applies ffmpeg highpass filtering at 80 Hz, resamples to 32 kHz mono, and writes `train.list` with clip IDs, speaker name, language, and transcript text.
3. **Fine-tuning** runs S2 (VITS) and S1 (BERT) stages using pretrained models from `gsv-v2final-pretrained/`, outputting checkpoints to `/opt/gpt-sovits/custom_weights/`.
4. **Evaluation** synthesizes 3 benchmark prompts via the inference API on port 9880, extracts MFCC profiles from reference and candidate WAVs, and computes cosine similarity.
5. **Promotion** writes the best checkpoint paths to `best_voice_profile.json`, which the TTS adapter reads on each request.

### Port Map

| Service | Port | Protocol |
|---------|------|----------|
| GPT-SoVITS backend | 9880 | HTTP (inference + weight control) |
| Raphael TTS adapter | (FastAPI default) | HTTP (streaming synthesis) |
| Piper TTS server | (custom) | HTTP (synthesis + health) |

The nightly trainer communicates with the backend at `127.0.0.1:9880` for evaluation, then restarts the backend with new weights via the `/set_gpt_weights` and `/set_sovits_weights` endpoints.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 11:23 AM EST.*
