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

The core neural TTS model. It takes text plus a reference audio clip and produces speech that mimics the reference voice's timbre. Version 2 uses a two-stage architecture: **S1** (BERT-based text-to-semantic tokens) and **S2** (VITS-based semantic-to-waveform). The engine runs as a systemd service (`gpt-sovits-backend`) on port **9880**, exposing an HTTP API for inference and weight hot-swapping.

### TTS Adapter Sidecar (orin-nano)

A FastAPI application (`tts_adapter_server.py`) that sits in front of the GPT-SoVITS backend. It handles:

- **Cadence normalization** — rewrites Sage-style sentence openers ("Notice." → "Notice,") for natural prosody.
- **Weight hot-swap** — reads `/opt/gpt-sovits/custom_weights/best_voice_profile.json` and calls the backend's `set_gpt_weights` / `set_sovits_weights` endpoints when the profile changes, avoiding a full restart.
- **Streaming** — proxies chunked audio from the backend so clients get low-latency playback.
- **DSP** — applies a `speed_factor` (default 1.06) and references a golden clip (`sage_0026_trim.wav`) as the default voice reference.

The adapter exposes `/health` and `/v1/audio/speech` (POST).

### Autonomous Nightly Trainer (orin-nano)

`autonomous_voice_optimizer.py` replaces the deprecated `nightly_tts_trainer.py`. It runs as a `oneshot` systemd service triggered by `raphael-tts-nightly-train.timer` at **03:00 daily**. The script:

1. Stops inference services to free the Orin Nano's unified memory.
2. Fine-tunes S1 and S2 stages using the 8 verified clips.
3. Starts the backend, synthesizes **3 benchmark prompts**, and scores each candidate via MFCC cosine similarity against the reference embedding.
4. Promotes the best checkpoint to `custom_weights/` and updates `best_voice_profile.json`.
5. Logs results to `history.jsonl` and current state to `state.json`.

### Piper TTS Server (pi4-worker-01)

A lightweight fallback running on the Pi 4. It loads the `en_US-amy-medium` ONNX model via `onnxruntime` (CPU provider) and applies **Raphael DSP**: a +4% pitch lift for a youthful/crystalline tone and an 11 ms harmonic shimmer at 18% wet mix. Phonemization uses `espeak-ng --ipa=3`. The server listens on a simple HTTP interface with `/health` and synthesis endpoints, producing 16-bit PCM WAV output.

---

## 3. How It Is Deployed & Wired Together

### Ansible Playbooks

| Playbook | Target | Key Actions |
|----------|--------|-------------|
| `deploy-gpt-sovits.yml` | orin-nano | Installs system deps (ffmpeg, sox, CUDA 12.6, cuDNN 9), clones GPT-SoVITS repo, creates venv with JetPack 6 CUDA 12.6 wheels |
| `finetune-gpt-sovits.yml` | orin-nano | Stops `raphael-tts` + `gpt-sovits-backend`, prepares training directory, runs initial fine-tune on verified clips |
| `nightly-tts-train.yml` | orin-nano | Removes deprecated trainer, deploys `autonomous_voice_optimizer.py`, creates systemd oneshot service + 03:00 timer |
| `deploy_tts.yml` | pi4-worker-01 | Writes `/opt/piper/server.py` with Piper ONNX inference + Raphael DSP, restarts service |

### systemd Units & Timer (orin-nano)

The nightly training service is a `Type=oneshot` unit running as user `maynard`:

```ini
[Service]
Type=oneshot
User=maynard
WorkingDirectory=/opt/raphael-tts-dataset/train_sage
Environment=LD_LIBRARY_PATH=/opt/gpt-sovits/venv/lib/python3.10/site-packages/nvidia/cudss/lib:...
ExecStart=/opt/gpt-sovits/venv/bin/python3 -u /opt/raphael-tts-dataset/train_sage/autonomous_voice_optimizer.py
```

The timer (`raphael-tts-nightly-train.timer`) fires daily at 03:00, enabled and started by the playbook.

### Data Flow & Port Map

```
Client Request
      │
      ▼
raphael-tts (FastAPI adapter, orin-nano)
      │  POST /v1/audio/speech
      │  → normalize cadence
      │  → sync weights via hot-swap
      ▼
gpt-sovits-backend (:9880, orin-nano)
      │  S1 (BERT → semantic tokens)
      │  S2 (VITS → waveform)
      ▼
WAV stream → client

[Fallback path]
Client → pi4-worker-01 Piper server
         → espeak-ng phonemization
         → ONNX inference (CPU)
         → Raphael DSP (pitch + shimmer)
         → WAV response
```

### Training Pipeline Internals

The fine-tune script (`run_sage_finetune.py`) processes 8 clips through a 5-step pipeline:

1. **Preparation** — ffmpeg trims UVR-isolated vocals to 32 kHz mono, writes `train.list`.
2. **Feature extraction** — BERT + HuBERT embeddings from pretrained models (`chinese-roberta-wwm-ext-large`, `chinese-hubert-base`).
3. **S2 training** — VITS waveform model fine-tuned from `s2G2333k.pth` / `s2D2333k.pth`.
4. **S1 training** — BERT-based token predictor fine-tuned from `s1bert25hz-5kh-longer-epoch=12-step=369668.ckpt`.
5. **Weight export** — checkpoints saved to `/opt/gpt-sovits/custom_weights/` as `raphael_sage_e*.pth` and `raphael_sage-e*.ckpt`.

The nightly optimizer then writes `tts_infer.yaml` pointing to the latest weights and restarts the backend for evaluation.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 10:14 PM EST.*
