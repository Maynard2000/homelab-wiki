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
The core neural TTS model. It takes text + a reference audio clip and produces speech that mimics the reference voice's timbre. Version 2 uses a two-stage architecture: **S1** (BERT-based text-to-semantic tokens) and **S2** (VITS-based semantic-to-waveform). The engine runs as a systemd service (`gpt-sovits-backend`) on port **9880**, exposing an HTTP API for inference and weight hot-swapping.

### TTS Adapter / Sidecar (orin-nano)
A FastAPI application (`tts_adapter_server.py`) that sits in front of the GPT-SoVITS backend. It provides:

- **Cadence normalization** — rewrites Sage-style sentence openers (e.g., `"Notice. …"` → `"Notice, …"`) for natural prosody.
- **Weight hot-swap** — reads `/opt/gpt-sovits/custom_weights/best_voice_profile.json` and calls the backend's `set_gpt_weights` / `set_sovits_weights` endpoints when the profile changes, enabling zero-downtime model promotion.
- **Streaming passthrough** — proxies the backend's chunked WAV response to clients via `StreamingResponse`.
- **Speed factor** — applies a default 1.06× speed multiplier from the voice profile.

### Autonomous Voice Optimizer (orin-nano)
The nightly brain (`autonomous_voice_optimizer.py`, formerly `nightly_tts_trainer.py`). Each run:

1. **Trims & prepares** the 8 verified Great Sage clips (highpass at 80 Hz, silence removal, resample to 32 kHz mono).
2. **Fine-tunes** S2 and S1 stages using GPT-SoVITS's training scripts with pretrained checkpoints (`s2G2333k.pth`, `s1bert25hz-5kh-longer-epoch=12-step=369668.ckpt`).
3. **Evaluates** the new checkpoint by synthesizing 3 benchmark prompts via the inference API on `127.0.0.1:9880`.
4. **Scores** output using MFCC profile similarity (20-dim MFCC mean+std vectors, L2-normalized cosine comparison against the reference clip).
5. **Promotes or rolls back** — if the score improves, the best weights are saved to `best_voice_profile.json`; otherwise the previous checkpoint is restored from `backup_prev/`.
6. **Logs** results to `history.jsonl` and `state.json` for audit.

### Piper TTS Server (pi4-worker-01)
A lightweight fallback using the `en_US-amy-medium` ONNX model via `onnxruntime` (CPU). It applies **Raphael DSP**: a +4% pitch lift for a youthful/crystalline tone and an 11 ms harmonic shimmer at 18% wet mix. Inference parameters are tuned for a deadpan delivery (`noise_scale=0.25`, `length_scale=0.88`, `noise_w=0.30`). Serves WAV over a simple `ThreadingHTTPServer`.

---

## 3. How It Is Deployed & Wired Together

### Ansible Playbooks

| Playbook | Target | Key Actions |
|----------|--------|-------------|
| `deploy-gpt-sovits.yml` | orin-nano | Installs system deps (git-lfs, cmake, ffmpeg, sox, CUDA 12.6, cuDNN 9), clones GPT-SoVITS repo, creates venv with JetPack 6 CUDA 12.6 wheels |
| `finetune-gpt-sovits.yml` | orin-nano | Stops `raphael-tts` and `gpt-sovits-backend` to free unified memory, creates training directory, runs initial fine-tune |
| `nightly-tts-train.yml` | orin-nano | Removes deprecated `nightly_tts_trainer.py`, deploys `autonomous_voice_optimizer.py`, configures systemd oneshot service + 03:00 daily timer |
| `deploy_tts.yml` | pi4-worker-01 | Writes Piper `server.py` with Raphael DSP, starts the HTTP server |

### Systemd & Timer (orin-nano)

The nightly training runs as a **oneshot** systemd unit under user `maynard`:

```
ExecStart=/opt/gpt-sovits/venv/bin/python3 -u /opt/raphael-tts-dataset/train_sage/autonomous_voice_optimizer.py
```

`LD_LIBRARY_PATH` is set to include CUDA 12.6 libraries, cuDSS, and cuSPARSE LT from the venv's `site-packages/nvidia/` tree plus system paths. The timer (`raphael-tts-nightly-train.timer`) fires daily at **03:00**.

### Data Flow

```
[Anime source audio]
        │  UVR-MDX-NET separation
        ▼
/opt/raphael-tts-dataset/isolated/  (vocal stems)
        │  ffmpeg trim + resample
        ▼
/opt/raphael-tts-dataset/train_sage/wavs/  (training clips)
        │  GPT-SoVITS S2 + S1 fine-tune
        ▼
/opt/gpt-sovits/custom_weights/  (checkpoints)
        │  nightly eval via port 9880
        ▼
/opt/raphael-tts-dataset/nightly_eval/  (scores, history)
        │  promote best
        ▼
best_voice_profile.json  ──►  TTS adapter hot-swaps weights
```

### Port Map

| Service | Port | Protocol |
|---------|------|----------|
| GPT-SoVITS backend | 9880 | HTTP (inference + weight management) |
| Raphael TTS adapter | (FastAPI default) | HTTP (`/v1/audio/speech`, `/health`) |
| Piper server | (ThreadingHTTPServer) | HTTP (WAV synthesis) |

The training script stops both `raphael-tts` and `gpt-sovits-backend` before fine-tuning to reclaim the Orin Nano's unified GPU memory, then restarts the backend after training completes (with a 15-second warm-up sleep before evaluation begins).

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 10:47 UTC.*
