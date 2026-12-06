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

### Raphael TTS Adapter (orin-nano)

A FastAPI sidecar (`tts_adapter_server.py`) that sits in front of the GPT-SoVITS backend. It provides:

- **Cadence normalization** — rewrites Sage-style sentence openers ("Notice. …" → "Notice, …") for natural prosody.
- **Weight hot-swap** — reads `/opt/gpt-sovits/custom_weights/best_voice_profile.json` and calls the backend's weight endpoints when a new checkpoint is promoted, without restarting the service.
- **Streaming synthesis** — proxies chunked audio from the backend to clients via `/v1/audio/speech`.
- **DSP profile** — loads `raphael_dsp.json` for post-processing (pitch, shimmer, speed factor defaulting to 1.06).

### Nightly Training Loop (orin-nano)

The `autonomous_voice_optimizer.py` script (replacing the deprecated `nightly_tts_trainer.py`) runs daily at **03:00** via a systemd timer. It performs a full cycle:

1. **Fine-tune** — runs GPT-SoVITS S1 and S2 training steps on the 8 verified clips using the GPT-SoVITS venv and CUDA GPU.
2. **Evaluate** — synthesizes 3 benchmark prompts ("Notice, power distribution across all cluster nodes is stable…", etc.) using the latest checkpoint, then scores output quality via MFCC profile comparison against a reference clip.
3. **Promote** — if the candidate scores better than the current best (tracked in `state.json` and `history.jsonl`), it copies the new weights into the active slot and updates `best_voice_profile.json`. Previous weights are backed up to `backup_prev/`.

### Piper TTS Server (pi4-worker-01)

A lightweight fallback using the **en_US-amy-medium** ONNX model. The server (`/opt/piper/server.py`) runs a `ThreadingHTTPServer` and applies **Raphael DSP**: a +4% pitch lift for a youthful/crystalline tone, an 11ms harmonic shimmer at 18% wet mix, and tuned inference scales (`noise_scale=0.25`, `length_scale=0.88`, `noise_w=0.30`) for a deadpan, crisp delivery. Phonemization uses `espeak-ng` with IPA output mapped through the model's phoneme ID map.

---

## 3. How It Is Deployed & Wired Together

### Ansible Playbooks

| Playbook | Target | What It Does |
|----------|--------|--------------|
| `deploy-gpt-sovits.yml` | orin-nano | Installs system deps (git-lfs, cmake, ffmpeg, sox, CUDA 12.6 libs, cuDNN 9), clones the GPT-SoVITS repo, creates the Python venv with JetPack 6 CUDA 12.6 wheels |
| `finetune-gpt-sovits.yml` | orin-nano | Stops `raphael-tts` and `gpt-sovits-backend` to free unified memory, ensures training directory exists, then runs the fine-tune pipeline |
| `nightly-tts-train.yml` | orin-nano | Removes deprecated `nightly_tts_trainer.py`, deploys `autonomous_voice_optimizer.py`, creates the systemd oneshot service and 03:00 daily timer |
| `deploy_tts.yml` | pi4-worker-01 | Writes the Piper `server.py` with Raphael DSP tuning, restarts the service |

### Systemd Units & Timer

The nightly training service is a **oneshot** unit running as user `maynard`:

```
ExecStart=/opt/gpt-sovits/venv/bin/python3 -u /opt/raphael-tts-dataset/train_sage/autonomous_voice_optimizer.py
```

It sets `LD_LIBRARY_PATH` to include CUDA 12.6 libraries, cuDSS, cuSPARSE LT, and NVIDIA Tegra paths. The companion timer (`raphael-tts-nightly-train.timer`) fires daily at **03:00**.

### Data Flow & Port Map

```
Client Request
      │
      ▼
raphael-tts (FastAPI adapter, orin-nano)
      │  cadence normalization + weight sync
      ▼
gpt-sovits-backend :9880 (orin-nano)
      │  S1 → S2 inference
      ▼
WAV response (streamed back)

      ── or ──

Client Request
      │
      ▼
Piper server (pi4-worker-01)
      │  espeak-ng → ONNX → Raphael DSP
      ▼
WAV response
```

**Key ports:** GPT-SoVITS backend listens on **9880**. The adapter proxies to it at `127.0.0.1:9880`. The Piper server on pi4-worker-01 runs its own HTTP server (default port configured in `server.py`).

### Training Data Pipeline

1. Source anime vocal stems live in `/opt/raphael-tts-dataset/isolated/` (UVR-MDX-NET separated).
2. `run_sage_finetune.py` processes 8 verified clips through `ffmpeg` (highpass 80Hz, resample to 32kHz mono PCM S16LE), writes a `train.list` file, then runs GPT-SoVITS preprocessing (BERT feature extraction, HuBERT encoding) followed by S2 and S1 training steps.
3. The nightly optimizer repeats this cycle autonomously, comparing each new checkpoint against the incumbent using MFCC cosine similarity on benchmark outputs.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 18:57 UTC.*
