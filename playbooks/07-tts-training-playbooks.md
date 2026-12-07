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

The core neural TTS model. It takes text plus a reference audio clip and produces speech that mimics the reference voice's timbre. Version 2 uses a two-stage architecture: **S1** (BERT-based text-to-semantic tokens) and **S2** (VITS-based semantic-to-waveform). The engine runs as a systemd service (`gpt-sovits-backend`) exposing an HTTP API on port **9880**.

### TTS Adapter Sidecar (orin-nano)

A FastAPI application at `/opt/raphael-multimodal/tts` that sits in front of the GPT-SoVITS backend. It provides:

- **Cadence normalization** — rewrites Great Sage catchphrases ("Notice." → "Notice,") for consistent prosody.
- **Weight hot-swap** — reads `/opt/gpt-sovits/custom_weights/best_voice_profile.json` and calls the backend's `/set_gpt_weights` and `/set_sovits_weights` endpoints to load the latest promoted checkpoint without restarting.
- **Streaming** — proxies backend audio chunks (4096 bytes) to the client for low-latency playback.
- **DSP profile** — loads `/opt/raphael-multimodal/tts/kokoro/raphael_dsp.json` for post-processing.

The adapter exposes `/health` and `/v1/audio/speech` (POST).

### Autonomous Voice Optimizer (orin-nano)

The nightly training script (`autonomous_voice_optimizer.py`) orchestrates a full fine-tune-evaluate-promote cycle:

1. **Prepares training data** — trims and resamples the 8 verified clips (highpass 80 Hz, silence removal, 32 kHz mono PCM), writes `train.list`.
2. **Fine-tunes S1 and S2** — runs GPT-SoVITS's data-prep, S2 training, and S1 training steps using the venv's Python and CUDA.
3. **Evaluates** — synthesizes 3 benchmark prompts via the backend, computes MFCC similarity against a reference clip.
4. **Promotes or rolls back** — if the candidate scores better than the current best (tracked in `state.json`), copies weights to `custom_weights/` and updates `best_voice_profile.json`; otherwise restores from `backup_prev/`.
5. **Logs** — appends results to `history.jsonl`.

### Piper TTS Server (pi4-worker-01)

A lightweight fallback using the `en_US-amy-medium` ONNX model via `onnxruntime` (CPU). It applies **Raphael DSP**: a +4% pitch lift for a crystalline tone and an 11 ms harmonic shimmer at 18% wet mix. Phonemization uses `espeak-ng --ipa=3`. Inference scales are tuned for deadpan delivery (`noise_scale=0.25`, `length_scale=0.88`, `noise_w=0.30`). Serves WAV over HTTP.

---

## 3. How It Is Deployed & Wired Together

### Ansible Playbooks

| Playbook | Target | Key Actions |
|----------|--------|-------------|
| `deploy-gpt-sovits.yml` | orin-nano | Installs system deps (CUDA 12.6, cuDNN 9, ffmpeg, sox, cmake), clones GPT-SoVITS repo, creates venv with JetPack 6 CUDA 12.6 wheels |
| `finetune-gpt-sovits.yml` | orin-nano | Stops `raphael-tts` and `gpt-sovits-backend` to free unified memory, ensures training directory, runs initial fine-tune |
| `nightly-tts-train.yml` | orin-nano | Removes deprecated `nightly_tts_trainer.py`, deploys `autonomous_voice_optimizer.py`, creates systemd oneshot service + timer at 03:00 daily |
| `deploy_tts.yml` | pi4-worker-01 | Writes `/opt/piper/server.py` with full Piper + Raphael DSP server, sets system clock, restarts service |
| `remove-gpt-sovits.yml` | orin-nano | Teardown/cleanup playbook for GPT-SoVITS components |

### Systemd Units & Timer

The nightly training runs as a **oneshot** systemd service (`User=maynard`, `WorkingDirectory=/opt/raphael-tts-dataset/train_sage`). The `LD_LIBRARY_PATH` is set explicitly to include CUDA 12.6 libraries, cuDSS, and cuSPARSELt from the venv. A companion timer (`raphael-tts-nightly-train.timer`) fires daily at **03:00**.

### Data Flow (Nightly Cycle)

```
03:00 timer fires
  → autonomous_voice_optimizer.py starts
  → ffmpeg trims 8 isolated clips → train_sage/wavs/
  → GPT-SoVITS S2 + S1 fine-tune (CUDA, ~minutes on Orin)
  → new weights written to custom_weights/
  → gpt-sovits-backend restarted, tts_infer.yaml updated
  → 3 benchmark prompts synthesized via localhost:9880
  → MFCC cosine similarity computed vs reference
  → score compared to state.json best
  → if improved: promote weights, update best_voice_profile.json
  → if worse: restore backup_prev/
  → history.jsonl appended
```

### Port & Service Map

| Service | Port | Protocol |
|---------|------|----------|
| `gpt-sovits-backend` | 9880 | HTTP (JSON in, WAV out) |
| `raphael-tts` (adapter) | varies | HTTP (FastAPI, `/v1/audio/speech`) |
| Piper server (pi4) | varies | HTTP (WAV) |

The adapter communicates with the backend over `127.0.0.1:9880`. The nightly optimizer also hits the backend at the same address for evaluation synthesis. Weight promotion is file-based — the adapter reads `best_voice_profile.json` on each request and hot-swaps via the backend's weight-setting endpoints.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 08:24 PM EST.*
