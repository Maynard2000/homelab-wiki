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
The core neural TTS model. It takes text + a reference audio clip and produces speech that mimics the reference voice's timbre. Version 2 uses a two-stage architecture: **S1** (BERT-based text-to-semantic tokens) and **S2** (VITS-based semantic-to-waveform). The engine runs as a systemd service (`gpt-sovits-backend`) on port **9880**, exposing an HTTP API for inference.

### TTS Adapter / Sidecar (orin-nano)
A FastAPI application (`tts_adapter_server.py`) that sits in front of the GPT-SoVITS backend. It provides:

- **Cadence normalization** — rewrites Sage-style prefixes ("Notice.", "Answer.", "Confirmed.") into comma-separated phrasing for more natural prosody.
- **Weight hot-swap** — reads `/opt/gpt-sovits/custom_weights/best_voice_profile.json` and calls the backend's `set_gpt_weights` / `set_sovits_weights` endpoints to swap in the latest promoted checkpoint without restarting the service.
- **Streaming passthrough** — proxies synthesis requests to the backend and streams 4 KB chunks back to the caller.
- **Speed factor** — applies a default 1.06× speed multiplier for the Sage's crisp delivery.

The adapter exposes `/health` and `/v1/audio/speech` endpoints.

### Nightly Autonomous Trainer (orin-nano)
The script `autonomous_voice_optimizer.py` (replacing the deprecated `nightly_tts_trainer.py`) runs a full fine-tune → evaluate → promote cycle:

1. **Prepares training data** — trims and resamples the 8 verified Great Sage clips (IDs 0008, 0009, 0021, 0026, 0038, 0113, 0134, 0161) from the isolated UVR stems into 32 kHz mono WAVs, writing a `train.list` manifest.
2. **Fine-tunes S2 and S1** — runs GPT-SoVITS's data-prep, S2 VITS training, and S1 BERT training steps using the pretrained `gsv-v2final-pretrained` weights as starting points.
3. **Evaluates** — synthesizes 3 benchmark prompts via the backend, computes MFCC similarity against the reference clip, and scores the candidate.
4. **Promotes or rolls back** — if the candidate scores better than the current best (tracked in `state.json`), the new `.pth`/`.ckpt` files are copied into `custom_weights/` and a `best_voice_profile.json` is updated. Otherwise the previous checkpoint is restored from `backup_prev/`.
5. **Logs history** — appends a JSON line to `history.jsonl` with timestamp, score, and promotion decision.

A systemd oneshot service (`raphael-tts-nightly-train.service`) runs this script as user `maynard` with the full CUDA 12.6 `LD_LIBRARY_PATH`. A companion timer (`raphael-tts-nightly-train.timer`) fires daily at **03:00**.

### Piper TTS Server (pi4-worker-01)
A lightweight fallback running on the Raspberry Pi 4. It loads the `en_US-amy-medium` ONNX model via `onnxruntime` (CPU provider) and serves WAV synthesis over HTTP. The server applies **Raphael DSP**: a +4% pitch lift for a youthful/crystalline tone, plus an 11 ms harmonic shimmer at 18% wet mix. Synthesis parameters are tuned for deadpan delivery (`noise_scale=0.25`, `length_scale=0.88`, `noise_w=0.30`).

---

## 3. How It Is Deployed & Wired Together

### Ansible Playbooks

| Playbook | Target | What It Does |
|----------|--------|--------------|
| `deploy-gpt-sovits.yml` | orin-nano | Installs system packages (git-lfs, cmake, ffmpeg, sox, CUDA 12.6 libs, cuDNN 9), clones the GPT-SoVITS repo, creates the Python venv with JetPack 6 CUDA 12.6 wheels |
| `finetune-gpt-sovits.yml` | orin-nano | Stops `raphael-tts` and `gpt-sovits-backend` to free unified memory, creates training directories, runs the initial fine-tune |
| `nightly-tts-train.yml` | orin-nano | Removes deprecated `nightly_tts_trainer.py`, deploys `autonomous_voice_optimizer.py`, installs the systemd oneshot service + 03:00 timer, reloads systemd |
| `deploy_tts.yml` | pi4-worker-01 | Writes the Piper `server.py` with Raphael DSP, sets system clock, restarts the service |

### Data Flow

```
Source anime audio
  → UVR separation → /opt/raphael-tts-dataset/isolated/
  → ffmpeg trim/resample → /opt/raphael-tts-dataset/train_sage/wavs/
  → train.list manifest
  → GPT-SoVITS S2 + S1 fine-tune → custom_weights/*.pth, *.ckpt
  → nightly eval (benchmark synthesis + MFCC scoring)
  → promote → best_voice_profile.json
  → TTS adapter hot-swaps weights via backend API
  → /v1/audio/speech → caller
```

### Port & Service Map

| Service | Host | Port | Type |
|---------|------|------|------|
| `gpt-sovits-backend` | orin-nano | 9880 | systemd (long-running) |
| `raphael-tts` (adapter) | orin-nano | (FastAPI default) | systemd (long-running) |
| `raphael-tts-nightly-train` | orin-nano | — | systemd oneshot + timer @ 03:00 |
| Piper TTS | pi4-worker-01 | HTTP | raw script |

### Key Environment Details

The nightly training service sets `LD_LIBRARY_PATH` to include CUDA 12.6 libraries at `/usr/local/cuda/lib64`, `/usr/local/cuda-12.6/targets/aarch64-linux/lib`, and NVIDIA-specific paths under the venv's `site-packages/nvidia/`. The inference config (`tts_infer.yaml`) points to `chinese-roberta-wwm-ext-large` for BERT and `chinese-hubert-base` for HuBERT, running on CUDA in full precision (`is_half: False`).

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 13:03 UTC.*
