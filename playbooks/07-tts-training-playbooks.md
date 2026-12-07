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

The core neural TTS model. It takes text plus a reference audio clip and produces speech that mimics the reference voice's timbre. Version 2 uses a two-stage architecture: **S1** (BERT-based text-to-semantic tokens) and **S2** (VITS-based semantic-to-waveform). The engine runs as a systemd service (`gpt-sovits-backend`) on port **9880**, exposing an HTTP API that accepts synthesis requests with parameters like `text`, `ref_audio_path`, `prompt_text`, `top_k`, `top_p`, and `temperature`.

### TTS Adapter Sidecar (orin-nano)

A FastAPI application (`tts_adapter_server.py`) that sits in front of the raw GPT-SoVITS backend. It provides:

- **Cadence normalization** — rewrites Great Sage's characteristic sentence openers ("Notice." → "Notice,") for natural prosody.
- **Weight hot-swap** — reads `/opt/gpt-sovits/custom_weights/best_voice_profile.json` and calls the backend's `/set_gpt_weights` and `/set_sovits_weights` endpoints to load the latest promoted checkpoint without restarting the service.
- **Streaming passthrough** — proxies synthesis requests to the backend and streams 4 KB chunks back to the caller for low-latency playback.
- **DSP profile** — loads `/opt/raphael-multimodal/tts/kokoro/raphael_dsp.json` for post-processing (speed factor, default 1.06×).

The adapter exposes `/health` and `/v1/audio/speech` endpoints.

### Piper TTS Server (pi4-worker-01)

A lightweight fallback running on the Raspberry Pi 4. It uses the **en_US-amy-medium** ONNX model via `onnxruntime` with `CPUExecutionProvider`. The server (`/opt/piper/server.py`) is a `ThreadingHTTPServer` that:

1. Converts text to phoneme IDs using `espeak-ng --ipa=3`.
2. Runs the ONNX model with tuned scales: `noise_scale=0.25` (deadpan), `length_scale=0.88` (crisp), `noise_w=0.30` (even cadence).
3. Applies **Raphael DSP**: a +4% pitch lift for a youthful/crystalline tone, plus an 11 ms harmonic shimmer at 18% wet mix for the "Voice of the World" effect.
4. Returns a raw WAV byte stream.

### Nightly Training Loop (orin-nano)

The `autonomous_voice_optimizer.py` script orchestrates a full fine-tune-evaluate-promote cycle:

1. **Prepares clips** — takes 8 verified Great Sage WAVs from `/opt/raphael-tts-dataset/isolated`, applies highpass filtering at 80 Hz, silence trimming, resamples to 32 kHz mono, and writes a `train.list` file.
2. **Trains S2** (VITS waveform stage) using pretrained weights from `gsv-v2final-pretrained/s2G2333k.pth`.
3. **Trains S1** (BERT semantic stage) using `s1bert25hz-5kh-longer-epoch=12-step=369668.ckpt`.
4. **Evaluates** — synthesizes 3 benchmark prompts via the inference API, extracts MFCC profiles from reference and candidate WAVs, computes cosine similarity.
5. **Promotes** — if the candidate scores above the current best (tracked in `state.json`), copies weights to the active path and updates `best_voice_profile.json`. History is appended to `history.jsonl`.

---

## 3. How It Is Deployed & Wired Together

### Ansible Playbooks

| Playbook | Target | Key Actions |
|----------|--------|-------------|
| `deploy-gpt-sovits.yml` | orin-nano | Installs system deps (ffmpeg, sox, CUDA 12.6, cuDNN 9), clones GPT-SoVITS repo, creates venv with JetPack 6 CUDA 12.6 wheels |
| `finetune-gpt-sovits.yml` | orin-nano | Stops `raphael-tts` and `gpt-sovits-backend` to free unified memory, ensures training directory, runs initial fine-tune |
| `nightly-tts-train.yml` | orin-nano | Deploys `autonomous_voice_optimizer.py`, creates systemd oneshot service + timer at 03:00 daily |
| `deploy_tts.yml` | pi4-worker-01 | Writes Piper `server.py` with Raphael DSP, starts the HTTP server |

### systemd Units (orin-nano)

| Unit | Type | Trigger | ExecStart |
|------|------|---------|-----------|
| `raphael-tts-nightly-train.service` | oneshot | Timer at 03:00 | `/opt/gpt-sovits/venv/bin/python3 -u /opt/raphael-tts-dataset/train_sage/autonomous_voice_optimizer.py` |
| `raphael-tts-nightly-train.timer` | timer | Daily 03:00 | — |
| `gpt-sovits-backend` | service | Manual/boot | GPT-SoVITS inference API on port 9880 |
| `raphael-tts` | service | Manual/boot | TTS adapter FastAPI sidecar |

The training service runs as user `maynard` with `LD_LIBRARY_PATH` set to include CUDA 12.6 libraries, cuDSS, cuSPARSE LT, and NVIDIA platform libs for aarch64.

### Data Flow

```
[03:00 Timer] → autonomous_voice_optimizer.py
    │
    ├─ ffmpeg prep (isolated/ → train_sage/wavs/)
    ├─ GPT-SoVITS S2 training → custom_weights/raphael_sage_e*.pth
    ├─ GPT-SoVITS S1 training → custom_weights/raphael_sage-e*.ckpt
    ├─ Start gpt-sovits-backend, write tts_infer.yaml
    ├─ POST /tts → nightly_eval/cand_*.wav
    ├─ MFCC cosine similarity vs. benchmark
    └─ Promote best → best_voice_profile.json
              │
              ▼
[raphael-tts adapter] reads profile → hot-swaps weights via backend API
              │
              ▼
[Downstream consumers] → POST /v1/audio/speech → streamed WAV
```

### Port Map

| Service | Host | Port | Protocol |
|---------|------|------|----------|
| GPT-SoVITS backend | orin-nano | 9880 | HTTP |
| Raphael TTS adapter | orin-nano | (FastAPI default 8000) | HTTP |
| Piper TTS | pi4-worker-01 | (configured in server.py) | HTTP |

The training script communicates with the inference backend at `127.0.0.1:9880` for evaluation synthesis. The adapter sidecar also targets `127.0.0.1:9880` (configurable via `SOVITS_HOST`/`SOVITS_PORT` env vars). Both services co-locate on orin-nano to minimize latency and leverage the shared GPU memory pool.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 07:52 PM EST.*
