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

The core neural TTS model. It takes text plus a reference audio clip and produces speech that mimics the reference voice's timbre. Version 2 uses a two-stage architecture: **S1** (BERT-based text-to-semantic tokens) and **S2** (VITS-based semantic-to-waveform). The engine runs as a systemd service (`gpt-sovits-backend`) on port **9880**, exposing an HTTP API that accepts synthesis requests with a reference WAV, prompt text, and generation parameters (top_k, top_p, temperature).

### TTS Adapter Sidecar (orin-nano)

A FastAPI application (`tts_adapter_server.py`) that sits in front of the raw GPT-SoVITS backend. It adds three layers of polish:

1. **Cadence normalization** — rewrites Sage-style sentence openers ("Notice." → "Notice,") so the model produces consistent phrasing.
2. **Weight hot-swap** — reads `/opt/gpt-sovits/custom_weights/best_voice_profile.json` and calls the backend's `/set_gpt_weights` and `/set_sovits_weights` endpoints to load the latest promoted checkpoint without restarting the service.
3. **Streaming proxy** — forwards synthesis requests to port 9880 and streams back 4 KB chunks, enabling low-latency playback.

The adapter exposes `/health` (returns current weights, voice profile, engine version) and `/v1/audio/speech` (POST with `input`, `voice`, `speed`, `stream` fields).

### Nightly Training Loop (orin-nano)

The `autonomous_voice_optimizer.py` script runs as a systemd oneshot service triggered by `raphael-tts-nightly-train.timer` at **03:00 daily**. It performs a full cycle:

1. **Prep** — trims and resamples the 8 verified Great Sage clips (highpass 80 Hz, silence removal, 32 kHz mono PCM).
2. **Fine-tune** — runs GPT-SoVITS S1 and S2 training steps using CUDA on the Orin Nano's unified memory.
3. **Evaluate** — synthesizes 3 benchmark prompts, computes MFCC similarity against a reference clip, and scores the output.
4. **Promote** — if the candidate scores higher than the current best (tracked in `state.json`), copies the new `.pth`/`.ckpt` into the active weights path and appends to `history.jsonl`.

The script writes inference config (`tts_infer.yaml`) pointing to the latest weights and restarts `gpt-sovits-backend` to pick them up.

### Piper TTS Server (pi4-worker-01)

A lightweight fallback running on the Raspberry Pi 4. It uses the **en_US-amy-medium** ONNX model via `onnxruntime` (CPU provider). The server (`/opt/piper/server.py`) is a `ThreadingHTTPServer` that:

1. Converts text to phoneme IDs via `espeak-ng --ipa=3`.
2. Runs the ONNX model with tuned scales: `noise_scale=0.25` (deadpan), `length_scale=0.88` (crisp), `noise_w=0.30` (even cadence).
3. Applies **Raphael DSP**: +4% pitch lift (youthful/crystalline tone) and an 11 ms harmonic shimmer at 18% wet mix ("Voice of the World" effect).
4. Returns a raw WAV byte stream.

This provides a consistent voice identity on the Pi 4 without requiring GPU resources.

---

## 3. How It Is Deployed & Wired Together

### Ansible Playbooks

| Playbook | Target | Role |
|----------|--------|------|
| `deploy-gpt-sovits.yml` | orin-nano | Installs system deps (git, cmake, ffmpeg, sox, CUDA 12.6, cuDNN 9), clones GPT-SoVITS repo, creates venv with JetPack 6 CUDA 12.6 wheels |
| `finetune-gpt-sovits.yml` | orin-nano | Stops inference services to free unified memory, prepares training directory, runs initial fine-tune on verified clips |
| `nightly-tts-train.yml` | orin-nano | Deploys `autonomous_voice_optimizer.py`, configures systemd oneshot service + 03:00 timer |
| `deploy_tts.yml` | pi4-worker-01 | Writes Piper server script with Raphael DSP, sets system clock, restarts service |

### systemd Units & Timer (orin-nano)

The nightly training service is configured as:

```ini
[Service]
Type=oneshot
User=maynard
WorkingDirectory=/opt/raphael-tts-dataset/train_sage
Environment=LD_LIBRARY_PATH=/opt/gpt-sovits/venv/lib/python3.10/site-packages/nvidia/cudss/lib:...:/usr/local/cuda-12.6/...
ExecStart=/opt/gpt-sovits/venv/bin/python3 -u /opt/raphael-tts-dataset/train_sage/autonomous_voice_optimizer.py
```

The timer (`raphael-tts-nightly-train.timer`) fires daily at 03:00. The playbook reloads systemd and ensures both are enabled and started.

### Data Flow & Port Map

```
[User/Agent] → raphael-tts (FastAPI adapter, orin-nano)
                    │
                    ├─ cadence normalization
                    ├─ weight hot-swap → gpt-sovits-backend :9880
                    └─ stream synthesis ← :9880 response chunks
                                         ↓
                              [WAV streamed to caller]

[Timer 03:00] → autonomous_voice_optimizer.py
                    │
                    ├─ ffmpeg trim/prep (8 clips)
                    ├─ S1 + S2 training (CUDA)
                    ├─ eval via :9880 (3 benchmark prompts)
                    ├─ MFCC scoring vs reference
                    └─ promote best → custom_weights/ + state.json

[pi4-worker-01] → Piper server.py (HTTP)
                    │
                    ├─ espeak-ng → phoneme IDs
                    ├─ ONNX inference (CPU)
                    └─ Raphael DSP (+4% pitch, 11ms shimmer)
```

### Key Paths & Inter-Service Communication

- **Adapter → Backend**: HTTP to `127.0.0.1:9880` for synthesis and weight management.
- **Training → Backend**: Writes `tts_infer.yaml`, restarts `gpt-sovits-backend` via `systemctl`, waits 15 s for warm-up.
- **Weight promotion**: Copies `.pth`/`.ckpt` files into `/opt/gpt-sovits/custom_weights/`, updates `best_voice_profile.json` which the adapter reads on each request.
- **Memory management**: The `finetune-gpt-sovits.yml` playbook explicitly stops both `raphael-tts` and `gpt-sovits-backend` before training to free the Orin Nano's shared GPU/CPU memory pool.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 16:50 UTC.*
