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

The core neural TTS model. It takes text plus a reference audio clip and produces speech that mimics the reference voice's timbre. Version 2 uses a two-stage architecture: **S1** (BERT-based text-to-semantic tokens) and **S2** (VITS-based semantic-to-waveform). The engine runs as a systemd service (`gpt-sovits-backend`) on port **9880**, exposing an HTTP API for inference and weight hot-swap endpoints (`set_gpt_weights`, `set_sovits_weights`).

### TTS Adapter Sidecar (orin-nano)

A FastAPI application (`tts_adapter_server.py`) that sits in front of the GPT-SoVITS backend. It provides:

- **Cadence normalization** — rewrites Great Sage speech patterns (e.g., `"Notice."` → `"Notice,"`) for natural prosody.
- **Weight hot-swap** — reads `/opt/gpt-sovits/custom_weights/best_voice_profile.json` and calls the backend's weight endpoints when new checkpoints are promoted.
- **Streaming synthesis** — exposes `/v1/audio/speech` (OpenAI-compatible), proxies requests to port 9880, and streams WAV chunks back to callers.
- **DSP profile** — loads `/opt/raphael-multimodal/tts/kokoro/raphael_dsp.json` for post-processing.

### Nightly Autonomous Trainer (orin-nano)

`autonomous_voice_optimizer.py` runs daily at 03:00 via `raphael-tts-nightly-train.timer`. It:

1. Stops inference services to free the Orin Nano's unified memory.
2. Fine-tunes S1 and S2 stages on the 8 verified clips using pretrained GPT-SoVITS v2 weights (`s2G2333k.pth`, `s1bert25hz-5kh-longer-epoch=12-step=369668.ckpt`).
3. Restarts the backend, synthesizes 3 benchmark prompts, and scores candidates via MFCC profile similarity.
4. Promotes the best checkpoint to `best_voice_profile.json` or rolls back to `backup_prev/`.
5. Logs results to `history.jsonl` and updates `state.json`.

### Piper TTS Server (pi4-worker-01)

A lightweight fallback using the `en_US-amy-medium` ONNX model via `onnxruntime` (CPU). The server (`/opt/piper/server.py`) applies **Raphael DSP**: a +4% pitch lift for a youthful/crystalline tone and an 11ms harmonic shimmer (18% wet mix) for the "Voice of the World" effect. It uses `espeak-ng` for phonemization and serves WAV over HTTP.

---

## 3. How It Is Deployed & Wired Together

### Ansible Playbooks

| Playbook | Target | Key Actions |
|----------|--------|-------------|
| `deploy-gpt-sovits.yml` | orin-nano | Installs system libs (ffmpeg, sox, CUDA 12.6, cuDNN 9), clones GPT-SoVITS repo, creates venv with JetPack 6 CUDA 12.6 wheels |
| `finetune-gpt-sovits.yml` | orin-nano | Stops `raphael-tts` + `gpt-sovits-backend`, prepares training directory, runs initial fine-tune |
| `nightly-tts-train.yml` | orin-nano | Deploys `autonomous_voice_optimizer.py`, configures systemd oneshot service + 03:00 timer |
| `deploy_tts.yml` | pi4-worker-01 | Writes Piper `server.py` with Raphael DSP, starts HTTP server |

### systemd Units & Timer

The nightly training runs as a **oneshot** service (`Type=oneshot`, `User=maynard`) with `LD_LIBRARY_PATH` pointing to CUDA 12.6 and NVIDIA cuDSS/cusparselt libraries inside the venv. The timer (`raphael-tts-nightly-train.timer`) fires daily at **03:00**.

### Data Flow

```
[Training]
  isolated/*.wav → ffmpeg trim → train_sage/wavs/sage_*.wav → train.list
  → S1 fine-tune (BERT features) → S2 fine-tune (VITS waveform)
  → custom_weights/raphael_sage-e*.ckpt + .pth

[Nightly Eval]
  best checkpoint → gpt-sovits-backend:9880 → benchmark WAVs
  → MFCC cosine similarity vs reference → promote or rollback

[Inference]
  Client → raphael-tts (FastAPI) → normalize cadence → sync weights
  → gpt-sovits-backend:9880 → stream WAV chunks → client
```

### Port Map

| Service | Port | Protocol |
|---------|------|----------|
| GPT-SoVITS backend | 9880 | HTTP (JSON + WAV) |
| Raphael TTS adapter | (FastAPI default) | HTTP (OpenAI-compatible `/v1/audio/speech`) |
| Piper server (pi4) | HTTP | WAV response |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 02:43 AM EST.*
