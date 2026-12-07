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

The core neural TTS model. It takes text plus a reference audio clip and produces speech that mimics the reference voice's timbre. Version 2 uses a two-stage architecture: **S1** (BERT-based text-to-semantic tokens) and **S2** (VITS-based semantic-to-waveform). The engine runs as a systemd service (`gpt-sovits-backend`) on port **9880**, exposing an HTTP API that accepts synthesis requests with parameters like `top_k`, `top_p`, `temperature`, and reference audio paths.

### TTS Adapter Sidecar (orin-nano)

A **FastAPI** application (`tts_adapter_server.py`) that sits in front of the raw GPT-SoVITS backend. It provides:

- **Cadence normalization** — rewrites Sage-style sentence openers ("Notice." → "Notice,") for natural prosody
- **Weight hot-swap** — detects when the nightly trainer promotes new checkpoints and calls the backend's `/set_gpt_weights` and `/set_sovits_weights` endpoints without restarting
- **Voice profile management** — reads `/opt/gpt-sovits/custom_weights/best_voice_profile.json` for the current best reference audio, sampling parameters, and speed factor
- **Streaming responses** — proxies chunked audio from the backend for low-latency playback

Exposed as the `raphael-tts` systemd service.

### Nightly Training Loop (orin-nano)

The `autonomous_voice_optimizer.py` script runs daily at **03:00** via `raphael-tts-nightly-train.timer`. It:

1. Stops inference services (`raphael-tts`, `gpt-sovits-backend`) to free the Orin Nano's unified memory
2. Fine-tunes the model on the 8 verified Great Sage clips using the GPT-SoVITS training pipeline (S2 VITS training, then S1 BERT training)
3. Restarts the backend and synthesizes **3 benchmark prompts**
4. Evaluates output quality using **MFCC profile similarity** (cosine distance between candidate and reference voice embeddings)
5. Promotes the best checkpoint to `best_voice_profile.json` if it scores above the current best
6. Logs results to `history.jsonl` and `state.json`

### Piper TTS Server (pi4-worker-01)

A lightweight fallback using the **en_US-amy-medium** ONNX model. The server (`/opt/piper/server.py`) applies custom **Raphael DSP**:

- **+4% pitch lift** for a youthful/crystalline tone
- **11ms harmonic shimmer** (18% wet delay mix) for a "Voice of the World" effect
- **Deadpan synthesis** parameters: `noise_scale=0.25`, `length_scale=0.88`, `noise_w=0.30`

Text is phonemized via `espeak-ng` and converted to phoneme IDs using the model's IPA map.

---

## 3. How It Is Deployed & Wired Together

### Ansible Playbooks

| Playbook | Target | Purpose |
|----------|--------|---------|
| `deploy-gpt-sovits.yml` | orin-nano | Installs system deps (CUDA 12.6, cuDNN 9, ffmpeg, sox), clones GPT-SoVITS repo, creates Python venv with JetPack 6 wheels |
| `finetune-gpt-sovits.yml` | orin-nano | Stops inference services, prepares training directory, runs initial fine-tune on Great Sage clips |
| `nightly-tts-train.yml` | orin-nano | Deploys `autonomous_voice_optimizer.py`, configures systemd service + 03:00 timer |
| `deploy_tts.yml` | pi4-worker-01 | Writes Piper server script with Raphael DSP, restarts service |

### systemd Units & Timer

**`raphael-tts-nightly-train.service`** (oneshot):
```ini
[Service]
Type=oneshot
User=maynard
WorkingDirectory=/opt/raphael-tts-dataset/train_sage
Environment=LD_LIBRARY_PATH=/opt/gpt-sovits/venv/lib/python3.10/site-packages/nvidia/cudss/lib:...
ExecStart=/opt/gpt-sovits/venv/bin/python3 -u /opt/raphael-tts-dataset/train_sage/autonomous_voice_optimizer.py
```

**`raphael-tts-nightly-train.timer`**: Triggers daily at **03:00**, enabled and started by the playbook.

### Data Flow

1. **Source audio** → UVR-separated vocal stems in `/opt/raphael-tts-dataset/isolated/` (e.g., `raphael_0008_(Vocals)_UVR-MDX-NET-Inst_HQ_3.wav`)
2. **Training prep** → `ffmpeg` trims silence, resamples to 32kHz mono, writes `train.list` with clip paths and transcripts
3. **Fine-tune** → GPT-SoVITS pipeline extracts BERT/HuBERT features, trains S2 (VITS) then S1 (BERT), outputs `.pth` and `.ckpt` to `/opt/gpt-sovits/custom_weights/`
4. **Evaluation** → Nightly script synthesizes benchmark prompts, computes MFCC embeddings, compares cosine similarity to reference
5. **Promotion** → Best checkpoint path written to `best_voice_profile.json`; adapter hot-swaps weights on next request
6. **Inference** → Client calls `raphael-tts` adapter → adapter normalizes text, syncs weights, proxies to `gpt-sovits-backend:9880` → streams WAV back

### Port Map

| Service | Port | Protocol |
|---------|------|----------|
| `gpt-sovits-backend` | 9880 | HTTP (JSON API) |
| `raphael-tts` adapter | 8000 (default FastAPI) | HTTP (OpenAI-compatible `/v1/audio/speech`) |
| Piper server (pi4) | 5000 (custom) | HTTP (JSON + WAV) |

### Key Files

- **Training clips**: 8 verified Great Sage lines (IDs 0008, 0009, 0021, 0026, 0038, 0113, 0134, 0161)
- **Benchmark prompts**: 3 system-status phrases for nightly eval
- **Voice profile**: `/opt/gpt-sovits/custom_weights/best_voice_profile.json` (reference audio, weights, sampling params)
- **Eval history**: `/opt/raphael-tts-dataset/nightly_eval/history.jsonl` (timestamped scores)

---

## Summary

The TTS stack is a **self-improving voice system**: nightly training on curated clips, automated quality evaluation, and seamless weight promotion. The Orin Nano handles high-fidelity cloning with GPT-SoVITS v2, while the Pi 4 provides a lightweight Piper fallback with custom DSP. All deployment and orchestration is managed via Ansible playbooks and systemd timers, with the adapter sidecar abstracting complexity from clients.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 04:50 AM EST.*
