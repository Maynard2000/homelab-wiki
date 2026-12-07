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

A FastAPI application (`tts_adapter_server.py`) that sits in front of the raw GPT-SoVITS backend. It adds three layers of polish:

1. **Cadence normalization** — rewrites sentence-initial keywords like "Notice." or "Answer." into comma-separated form so the model produces natural Great Sage speech patterns.
2. **Weight hot-swap** — reads `/opt/gpt-sovits/custom_weights/best_voice_profile.json` and calls the backend's `/set_gpt_weights` and `/set_sovits_weights` endpoints to load the latest promoted checkpoint without restarting the service.
3. **DSP post-processing** — applies speed factor (default 1.06×) and references a DSP profile at `/opt/raphael-multimodal/tts/kokoro/raphael_dsp.json`.

The adapter exposes `/v1/audio/speech` (POST) and `/health` (GET), streaming WAV chunks back to callers.

### Piper TTS Server (pi4-worker-01)

A lightweight fallback running on the Raspberry Pi 4. It uses the **en_US-amy-medium** ONNX model via `onnxruntime` with CPU execution. The server (`/opt/piper/server.py`) is a threaded HTTP server that:

- Converts text to phoneme IDs using `espeak-ng --ipa=3`
- Runs inference with tuned scales: `noise_scale=0.25` (deadpan), `length_scale=0.88` (crisp), `noise_w=0.30` (even cadence)
- Applies **Raphael DSP**: a +4% pitch lift for a youthful/crystalline tone, plus an 11ms harmonic shimmer at 18% wet mix for a subtle "Voice of the World" effect
- Returns raw PCM wrapped in a WAV header

### Nightly Training Loop (orin-nano)

The `autonomous_voice_optimizer.py` script (replacing the deprecated `nightly_tts_trainer.py`) orchestrates a full fine-tune-evaluate-promote cycle:

1. **Prepare** — trims and resamples the 8 verified Great Sage clips (IDs 0008–0161) to 32 kHz mono PCM via ffmpeg with silence removal and highpass filtering.
2. **Fine-tune** — runs GPT-SoVITS S1 and S2 training stages using pretrained models (`s2G2333k.pth`, `s1bert25hz-5kh-longer-epoch=12-step=369668.ckpt`, Chinese BERT and HuBERT bases).
3. **Evaluate** — synthesizes 3 benchmark prompts through the inference backend, extracts MFCC profiles (20 coefficients, mean+std, L2-normalized) from both reference and candidate WAVs, and scores similarity.
4. **Promote** — if the candidate scores above the incumbent, copies new weights to the active path and updates `best_voice_profile.json`. Logs results to `history.jsonl` and maintains `state.json`.

---

## 3. How It Is Deployed & Wired Together

### Ansible Playbooks

| Playbook | Target | Key Actions |
|----------|--------|-------------|
| `deploy-gpt-sovits.yml` | orin-nano | Installs system packages (git-lfs, cmake, ffmpeg, sox, CUDA 12.6 libs, cuDNN 9), clones GPT-SoVITS repo, creates Python venv with Jetson-specific wheels from `jp6-cu126` release |
| `finetune-gpt-sovits.yml` | orin-nano | Stops `raphael-tts` and `gpt-sovits-backend` to free unified memory, ensures training directory exists, runs initial fine-tune |
| `nightly-tts-train.yml` | orin-nano | Removes deprecated trainer, deploys `autonomous_voice_optimizer.py`, installs systemd oneshot service + timer at 03:00 daily |
| `deploy_tts.yml` | pi4-worker-01 | Writes Piper server script with Raphael DSP, configures and restarts the service |

### Systemd Units & Timer

The nightly training service is a **oneshot** unit running as user `maynard` from the training directory. It sets `LD_LIBRARY_PATH` to include CUDA 12.6 libraries, cuDSS, cuSPARSE LT, and NVIDIA Tegra-specific paths. The timer (`raphael-tts-nightly-train.timer`) fires daily at **03:00**.

### Data Flow & Port Map

```
[Caller] → :9881 (raphael-tts adapter)
              │
              ├─ cadence normalization
              ├─ weight hot-swap → :9880/set_gpt_weights, :9880/set_sovits_weights
              └─ inference request → :9880 (gpt-sovits-backend)
                                        │
                                        └─ GPU inference → WAV stream back

[Caller] → pi4-worker-01 (Piper)
              │
              ├─ espeak-ng → phoneme IDs
              ├─ ONNX inference (CPU)
              └─ Raphael DSP → WAV response

[Nightly 03:00] → autonomous_voice_optimizer.py
              ├─ ffmpeg prep (8 clips → 32kHz mono)
              ├─ S1 + S2 training (CUDA)
              ├─ eval via :9880 inference + MFCC scoring
              └─ promote best checkpoint → best_voice_profile.json
```

The adapter on port **9881** is the single entry point for consumers. It shields callers from backend restarts during weight swaps and ensures consistent voice quality through cadence rules and DSP. The Pi 4 Piper server operates independently as a lower-fidelity fallback when the Orin Nano is unavailable or during training windows.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 02:02 PM EST.*
