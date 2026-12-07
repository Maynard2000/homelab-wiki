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

### TTS Adapter / Sidecar (orin-nano)

A FastAPI application (`tts_adapter_server.py`) that sits in front of the raw GPT-SoVITS backend. It provides:

- **Cadence normalization** — rewrites Sage-style sentence openers ("Notice." → "Notice,") for natural prosody.
- **Weight hot-swap** — reads `/opt/gpt-sovits/custom_weights/best_voice_profile.json` and calls the backend's `set_gpt_weights` / `set_sovits_weights` endpoints when the profile changes, avoiding a full restart.
- **DSP post-processing** — applies Raphael-specific audio shaping (pitch lift, harmonic shimmer) defined in `raphael_dsp.json`.
- **Streaming** — chunks backend audio in 4 KB pieces for low-latency playback.

It exposes `/health` and `/v1/audio/speech` endpoints.

### Nightly Autonomous Trainer (orin-nano)

`autonomous_voice_optimizer.py` (replacing the deprecated `nightly_tts_trainer.py`) runs daily at **03:00** via a systemd timer. Its loop:

1. **Fine-tunes** GPT-SoVITS on the 8 verified Great Sage clips (UVR-isolated vocal stems, trimmed and resampled to 32 kHz mono).
2. **Evaluates** the new checkpoint by synthesizing 3 benchmark prompts through the local inference API (port 9880).
3. **Scores** output quality using MFCC profile similarity against the reference clip.
4. **Promotes** the best checkpoint — copying weights to the active path and updating `best_voice_profile.json`.
5. **Logs** results to `history.jsonl` and maintains `state.json` for idempotent re-runs.

### Fine-Tune Pipeline (orin-nano)

`run_sage_finetune.py` orchestrates the five-stage GPT-SoVITS training:

| Stage | Action |
|-------|--------|
| 1/5 | Extract phonemes & BERT features from training clips |
| 2/5 | Prepare HuBERT semantic tokens |
| 3/5 | Train S2 (VITS waveform generator) |
| 4/5 | Train S1 (BERT text-to-semantic model) |
| 5/5 | Copy final weights to `/opt/gpt-sovits/custom_weights` |

The Ansible playbook `finetune-gpt-sovits.yml` stops both `raphael-tts` and `gpt-sovits-backend` before training to free the Orin Nano's unified memory, then restarts them afterward.

### Piper TTS Server (pi4-worker-01)

A lightweight fallback using the **en_US-amy-medium** ONNX model via `onnxruntime` (CPU). The server (`/opt/piper/server.py`) applies Raphael DSP:

- **+4% pitch lift** for a youthful/crystalline tone.
- **11 ms harmonic shimmer** at 18% wet mix (subtle "Voice of the World" echo).
- **Deadpan synthesis** — noise_scale 0.25, length_scale 0.88, noise_w 0.30 for crisp, even cadence.

It exposes a simple HTTP server with `/health` and `/synthesize` endpoints.

---

## 3. How It Is Deployed & Wired Together

### Ansible Playbooks

| Playbook | Target | Role |
|----------|--------|------|
| `deploy-gpt-sovits.yml` | orin-nano | Installs system deps (CUDA 12.6, cuDNN 9, ffmpeg, sox, cmake), clones GPT-SoVITS repo, creates venv with Jetson-compatible wheels |
| `finetune-gpt-sovits.yml` | orin-nano | Stops services, prepares training directory, runs the fine-tune pipeline |
| `nightly-tts-train.yml` | orin-nano | Deploys `autonomous_voice_optimizer.py`, configures the systemd oneshot service + 03:00 daily timer |
| `deploy_tts.yml` | pi4-worker-01 | Writes Piper `server.py`, sets up ONNX model and voice config |

### systemd Units (orin-nano)

| Unit | Type | Trigger | ExecStart |
|------|------|---------|-----------|
| `gpt-sovits-backend` | service | Boot / manual | GPT-SoVITS inference API on port 9880 |
| `raphael-tts` | service | Boot / manual | FastAPI adapter sidecar |
| `raphael-tts-nightly-train.service` | oneshot | Timer | `autonomous_voice_optimizer.py` |
| `raphael-tts-nightly-train.timer` | timer | Daily 03:00 | Activates the oneshot above |

The nightly service runs as user `maynard` with `LD_LIBRARY_PATH` pointing to CUDA 12.6 libraries, cuDNN, and Jetson-specific NVIDIA packages (cudss, cusparselt).

### Data Flow

```
[Anime source audio]
        │
        ▼  UVR-MDX-NET separation
/opt/raphael-tts-dataset/isolated/  (vocal stems)
        │
        ▼  ffmpeg trim + resample (32kHz mono)
/opt/raphael-tts-dataset/train_sage/wavs/
        │
        ▼  run_sage_finetune.py (5-stage pipeline)
/opt/gpt-sovits/custom_weights/  (S1 .ckpt + S2 .pth)
        │
        ▼  nightly eval scores & promotes
best_voice_profile.json ──► raphael-tts adapter reads on each request
        │
        ▼  hot-swaps weights via backend API
gpt-sovits-backend :9880 ──► synthesized WAV ──► adapter DSP ──► client
```

### Port Map

| Port | Host | Service |
|------|------|---------|
| 9880 | orin-nano | GPT-SoVITS inference backend |
| (adapter port) | orin-nano | Raphael TTS sidecar (FastAPI) |
| (Piper port) | pi4-worker-01 | Piper ONNX TTS server |

The adapter communicates with the backend over `127.0.0.1:9880` using plain HTTP. The nightly trainer also hits this same endpoint to evaluate candidate checkpoints before deciding whether to promote them.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 09:16 AM EST.*
