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

The core neural TTS model. It takes text plus a reference audio clip and produces speech that mimics the reference voice's timbre. Version 2 uses a two-stage architecture: **S1** (BERT-based text-to-semantic tokens) and **S2** (VITS-based semantic-to-waveform). The engine runs as a systemd service (`gpt-sovits-backend`) on port **9880**, exposing a local HTTP API for inference.

### TTS Adapter Sidecar (orin-nano)

A FastAPI application (`tts_adapter_server.py`) that sits in front of the GPT-SoVITS backend. It handles:

- **Cadence normalization** — rewrites Sage-style sentence openers ("Notice." → "Notice,") for natural prosody.
- **Weight hot-swap** — reads `/opt/gpt-sovits/custom_weights/best_voice_profile.json` and calls the backend's `/set_gpt_weights` and `/set_sovits_weights` endpoints to load the latest promoted checkpoint without restarting the backend.
- **Streaming** — proxies audio chunks from the backend to the caller in 4 KB increments for low-latency playback.
- **Speed control** — applies a configurable `speed_factor` (default 1.06×) to match the Great Sage's brisk delivery.

The adapter exposes `/v1/audio/speech` (POST) and `/health` (GET), running under the `raphael-tts` systemd unit.

### Piper TTS Server (pi4-worker-01)

A lightweight fallback using the **en_US-amy-medium** ONNX model via `onnxruntime` (CPU). The server (`/opt/piper/server.py`) applies the **Raphael DSP** chain:

1. **+4% pitch lift** — resamples at 1.04× index ratio for a youthful, crystalline tone.
2. **11 ms harmonic shimmer** — an 18%-wet delay echo simulating the "Voice of the World" resonance.
3. **Deadpan synthesis scales** — `noise_scale=0.25`, `length_scale=0.88`, `noise_w=0.30` for crisp, even cadence.

Phonemization uses `espeak-ng --ipa=3` piped through the model's phoneme ID map. Output is raw PCM wrapped in a RIFF/WAVE header, served over a threaded HTTP server.

### Nightly Training Loop (orin-nano)

The `autonomous_voice_optimizer.py` script (replacing the deprecated `nightly_tts_trainer.py`) orchestrates a full fine-tune-evaluate-promote cycle:

1. **Prepares** 8 verified clips from `/opt/raphael-tts-dataset/isolated` (UVR-separated vocal stems), trimming silence and resampling to 32 kHz mono.
2. **Fine-tunes** GPT-SoVITS S1 and S2 stages using pretrained models (`s2G2333k.pth`, `s1bert25hz-5kh-longer-epoch=12-step=369668.ckpt`, Chinese RoBERTa and HuBERT embeddings).
3. **Evaluates** the new checkpoint by synthesizing 3 benchmark prompts via the local inference API on port 9880, then computes MFCC similarity against the reference clip.
4. **Promotes** the best checkpoint to `best_voice_profile.json` if it scores higher than the current best (tracked in `state.json`), backing up the previous winner to `backup_prev/`.
5. **Logs** results to `history.jsonl` for trend analysis.

---

## 3. How It Is Deployed & Wired Together

### Ansible Playbooks

| Playbook | Target | Role |
|----------|--------|------|
| `deploy-gpt-sovits.yml` | orin-nano | Installs system deps (CUDA 12.6, cuDNN 9, ffmpeg, sox, git-lfs), clones `RVC-Boss/GPT-SoVITS`, creates the Python venv with JetPack 6 / CUDA 12.6 wheels |
| `finetune-gpt-sovits.yml` | orin-nano | Stops `raphael-tts` and `gpt-sovits-backend` to free unified memory, ensures training directory, runs initial fine-tune |
| `nightly-tts-train.yml` | orin-nano | Deploys `autonomous_voice_optimizer.py`, configures the systemd oneshot service and 03:00 AM timer |
| `deploy_tts.yml` | pi4-worker-01 | Writes the Piper server script with Raphael DSP, sets system clock, restarts the service |

### Systemd Units (orin-nano)

| Unit | Type | Key Details |
|------|------|-------------|
| `gpt-sovits-backend` | service | Runs the GPT-SoVITS inference API on port 9880 |
| `raphael-tts` | service | FastAPI adapter sidecar (port varies, proxied internally) |
| `raphael-tts-nightly-train.service` | oneshot | User `maynard`, working dir `/opt/raphael-tts-dataset/train_sage`, sets `LD_LIBRARY_PATH` for CUDA 12.6 libs (cudss, cusparselt, cupti), executes `autonomous_voice_optimizer.py` |
| `raphael-tts-nightly-train.timer` | timer | Fires daily at **03:00**, enabled and started |

### Data Flow

```
┌─────────────────────────────────────────────────────────────────┐
│  orin-nano                                                      │
│                                                                 │
│  [03:00 timer] → autonomous_voice_optimizer.py                 │
│       │                                                         │
│       ├─ ffmpeg trim/normalize → train_sage/wavs/              │
│       ├─ GPT-SoVITS S1+S2 fine-tune → custom_weights/          │
│       ├─ start gpt-sovits-backend (:9880)                      │
│       ├─ synth benchmark prompts → nightly_eval/cand_*.wav     │
│       ├─ MFCC eval vs reference → state.json / history.jsonl   │
│       └─ promote best → best_voice_profile.json                │
│                                                                 │
│  [caller] → raphael-tts adapter (:HTTP)                        │
│       ├─ normalize_sage_cadence(text)                          │
│       ├─ sync_backend_weights (hot-swap via :9880)             │
│       └─ stream audio chunks ← gpt-sovits-backend (:9880)     │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│  pi4-worker-01                                                  │
│                                                                 │
│  [caller] → /opt/piper/server.py (:HTTP)                       │
│       ├─ espeak-ng → phoneme IDs                               │
│       ├─ onnxruntime (en_US-amy-medium) → raw audio            │
│       └─ Raphael DSP (pitch +4%, 11ms shimmer) → WAV response  │
└─────────────────────────────────────────────────────────────────┘
```

### Key Ports & Endpoints

| Service | Port | Protocol | Endpoint |
|---------|------|----------|----------|
| GPT-SoVITS backend | 9880 | HTTP | `/tts`, `/set_gpt_weights`, `/set_sovits_weights` |
| Raphael TTS adapter | (FastAPI default) | HTTP | `POST /v1/audio/speech`, `GET /health` |
| Piper server | (HTTP) | HTTP | `GET /health`, `POST /synthesize` |

### Memory Management

The Orin Nano uses unified memory shared between CPU and GPU. The `finetune-gpt-sovits.yml` playbook explicitly **stops both inference services** before training begins, then the nightly optimizer restarts the backend after fine-tuning completes (with a 15-second warm-up sleep) to serve evaluation requests. This prevents OOM during the memory-intensive training phase.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 12:36 AM EST.*
