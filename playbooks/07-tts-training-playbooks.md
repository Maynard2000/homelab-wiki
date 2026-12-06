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

The core neural TTS model. It takes text plus a reference audio clip and produces speech that mimics the reference voice's timbre. Version 2 uses a two-stage architecture: **S1** (BERT-based text-to-semantic tokens) and **S2** (VITS-based semantic-to-waveform). The engine runs as a systemd service (`gpt-sovits-backend`) on port **9880**, exposing an HTTP API for inference.

### TTS Adapter Sidecar (orin-nano)

A FastAPI application (`tts_adapter_server.py`) that sits in front of the GPT-SoVITS backend. It provides:

- **Cadence normalization** — rewrites Sage-style prefixes ("Notice.", "Answer.", "Confirmed.") into comma-separated form for natural prosody.
- **Weight hot-swap** — reads `/opt/gpt-sovits/custom_weights/best_voice_profile.json` and calls the backend's `set_gpt_weights` / `set_sovits_weights` endpoints when a new checkpoint is promoted, without restarting the service.
- **Streaming passthrough** — proxies synthesis requests to the backend and streams 4 KB chunks back to the caller.
- **Speed factor** — applies a default 1.06× speed multiplier for the Sage voice.

Exposed as the `raphael-tts` systemd service.

### Autonomous Nightly Trainer (orin-nano)

`autonomous_voice_optimizer.py` runs daily at **03:00** via `raphael-tts-nightly-train.timer`. The loop:

1. Stops `raphael-tts` and `gpt-sovits-backend` to free the Orin Nano's unified memory.
2. Fine-tunes S1 and S2 stages on the 8 verified clips using the GPT-SoVITS training scripts.
3. Restarts the backend, generates candidate WAVs from three benchmark prompts.
4. Evaluates each candidate via MFCC profile comparison against the reference clip.
5. Promotes the best checkpoint to `best_voice_profile.json` and archives the previous best to `backup_prev/`.
6. Logs results to `history.jsonl` and updates `state.json`.

### Piper TTS Server (pi4-worker-01)

A lightweight fallback running on the Raspberry Pi 4. Uses the **en_US-amy-medium** ONNX model via `onnxruntime` (CPU). The server (`/opt/piper/server.py`) applies custom **Raphael DSP**:

- **+4% pitch lift** for a youthful/crystalline tone.
- **11 ms harmonic shimmer** at 18% wet mix (a subtle echo effect).
- **Deadpan synthesis scales**: `noise_scale=0.25`, `length_scale=0.88` (crisp), `noise_w=0.30` (even cadence).

Text is phonemized via `espeak-ng` into IPA, mapped to Piper's phoneme ID map, then fed to the ONNX session. Output is raw PCM wrapped in a WAV header.

---

## 3. How It Is Deployed & Wired Together

### Ansible Playbooks

| Playbook | Target | What It Does |
|----------|--------|--------------|
| `deploy-gpt-sovits.yml` | orin-nano | Installs system deps (CUDA 12.6, cuDNN 9, ffmpeg, sox, cmake), clones the GPT-SoVITS repo, creates the Python venv with JetPack 6 / CUDA 12.6 wheels |
| `finetune-gpt-sovits.yml` | orin-nano | Stops inference services, prepares training directory, runs initial fine-tune on verified clips |
| `nightly-tts-train.yml` | orin-nano | Deploys `autonomous_voice_optimizer.py`, removes deprecated `nightly_tts_trainer.py`, installs the systemd oneshot service + 03:00 timer |
| `deploy_tts.yml` | pi4-worker-01 | Writes the Piper server script with Raphael DSP, configures the service |

### Systemd Units & Timer

The nightly training runs as a **oneshot** systemd unit:

```ini
[Service]
Type=oneshot
User=maynard
WorkingDirectory=/opt/raphael-tts-dataset/train_sage
Environment=LD_LIBRARY_PATH=/opt/gpt-sovits/venv/lib/python3.10/site-packages/nvidia/cudss/lib:...:/usr/local/cuda-12.6/targets/aarch64-linux/lib:...
ExecStart=/opt/gpt-sovits/venv/bin/python3 -u /opt/raphael-tts-dataset/train_sage/autonomous_voice_optimizer.py
```

The companion timer (`raphael-tts-nightly-train.timer`) fires daily at **03:00**. The `LD_LIBRARY_PATH` ensures CUDA 12.6 shared libraries (cudss, cusparselt, cupti) are resolvable on the Jetson's aarch64 platform.

### Data Flow

```
┌─────────────────────────────────────────────────────────────────┐
│  orin-nano                                                      │
│                                                                 │
│  [raphael-tts : FastAPI]  ──►  [gpt-sovits-backend :9880]      │
│         │  cadence norm              │  S1 → S2 → waveform      │
│         │  weight hot-swap           │                          │
│         │  streaming proxy           │                          │
│         ▼                           ▼                          │
│  best_voice_profile.json    custom_weights/*.pth, *.ckpt       │
│         ▲                           ▲                          │
│         │  promote best             │  nightly fine-tune       │
│         └───────────────────────────┘                          │
│              autonomous_voice_optimizer.py                     │
│              (03:00 timer, oneshot)                            │
└─────────────────────────────────────────────────────────────────┘

┌────────────────────────────┐
│  pi4-worker-01             │
│  [Piper server.py]         │
│   espeak-ng → IPA → ONNX  │
│   + Raphael DSP            │
│   (CPU, en_US-amy-medium)  │
└────────────────────────────┘
```

### Training Pipeline Detail

The fine-tune script (`run_sage_finetune.py`) processes 8 verified clips:

1. **Prep** — UVR-isolated stems from `/opt/raphael-tts-dataset/isolated/` are trimmed (highpass 80 Hz, silence removal), resampled to 32 kHz mono PCM, and written into `train.list`.
2. **S2 training** — VITS-based waveform model fine-tuned from `s2G2333k.pth` / `s2D2333k.pth` pretrained weights.
3. **S1 training** — BERT-based semantic token model fine-tuned from `s1bert25hz-5kh-longer-epoch=12-step=369668.ckpt`.
4. **Checkpoint selection** — The nightly optimizer compares new checkpoints against the current best using MFCC cosine similarity on benchmark outputs, promoting only improvements.

The inference config (`tts_infer.yaml`) is rewritten each cycle to point at the latest S1 `.ckpt` and S2 `.pth` files, then the backend is restarted to pick up the new weights.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 14:52 UTC.*
