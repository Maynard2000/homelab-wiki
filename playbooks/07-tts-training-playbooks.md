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

A FastAPI application at `/opt/raphael-multimodal/tts` that sits in front of the raw GPT-SoVITS backend. It provides:

- **Cadence normalization** — rewrites Sage-style prefixes ("Notice.", "Answer.", "Confirmed.") into comma-separated phrasing for more natural prosody.
- **Weight hot-swap** — reads `/opt/gpt-sovits/custom_weights/best_voice_profile.json` and calls the backend's `/set_gpt_weights` and `/set_sovits_weights` endpoints to swap checkpoints without restarting the service.
- **DSP post-processing** — applies pitch and harmonic shimmer effects defined in `raphael_dsp.json`.
- **Streaming** — proxies chunked audio from the backend for low-latency playback.

The adapter exposes `/v1/audio/speech` (POST) and `/health` (GET).

### Nightly Training Loop (orin-nano)

The script `autonomous_voice_optimizer.py` runs daily at **03:00** via `raphael-tts-nightly-train.timer`. Its workflow:

1. **Stop inference services** (`raphael-tts`, `gpt-sovits-backend`) to free the Orin Nano's unified memory.
2. **Fine-tune** GPT-SoVITS on the 8 verified Great Sage clips using the `run_sage_finetune.py` pipeline (phoneme extraction → BERT feature encoding → S2 VITS training → S1 BERT training).
3. **Evaluate** the new checkpoint by synthesizing 3 benchmark prompts, computing MFCC similarity against the reference clip, and writing results to `state.json` and `history.jsonl`.
4. **Promote** — if the candidate scores higher than the current best, copy weights to the active path and update `best_voice_profile.json`.
5. **Restart** inference services.

### Piper TTS Server (pi4-worker-01)

A lightweight fallback running on the Raspberry Pi 4. It uses the **en_US-amy-medium** ONNX model via `onnxruntime` (CPU). The server applies "Raphael DSP" — a +4% pitch lift and an 11ms harmonic shimmer at 18% wet mix — to give the voice a crystalline quality. It listens on a local port and exposes `/health` and a synthesis endpoint.

---

## 3. How It Is Deployed & Wired Together

### Ansible Playbooks

| Playbook | Target | Role |
|----------|--------|------|
| `deploy-gpt-sovits.yml` | orin-nano | Installs system deps (CUDA 12.6, cuDNN 9, ffmpeg, sox, cmake), clones the GPT-SoVITS repo, creates the Python venv with Jetson-specific wheels |
| `finetune-gpt-sovits.yml` | orin-nano | Stops inference services, prepares training directory, runs the fine-tune pipeline |
| `nightly-tts-train.yml` | orin-nano | Deploys `autonomous_voice_optimizer.py`, removes deprecated `nightly_tts_trainer.py`, installs the systemd oneshot service + 03:00 timer |
| `deploy_tts.yml` | pi4-worker-01 | Writes `/opt/piper/server.py` with the full Piper + DSP server code |

### systemd Units & Timer

The nightly training service is a `Type=oneshot` unit running as user `maynard`:

```ini
[Service]
Type=oneshot
User=maynard
WorkingDirectory=/opt/raphael-tts-dataset/train_sage
Environment=LD_LIBRARY_PATH=/opt/gpt-sovits/venv/lib/python3.10/site-packages/nvidia/cudss/lib:...:/usr/local/cuda-12.6/targets/aarch64-linux/lib:...
ExecStart=/opt/gpt-sovits/venv/bin/python3 -u /opt/raphael-tts-dataset/train_sage/autonomous_voice_optimizer.py
```

The timer (`raphael-tts-nightly-train.timer`) fires daily at 03:00, enabled and started by the playbook.

### Data Flow

```
[Source anime audio] → UVR separation → /opt/raphael-tts-dataset/isolated/
                                              ↓
                              ffmpeg trim + resample (32kHz mono)
                                              ↓
                         /opt/raphael-tts-dataset/train_sage/wavs/
                                              ↓
                    GPT-SoVITS fine-tune (S2 VITS → S1 BERT)
                                              ↓
                    /opt/gpt-sovits/custom_weights/raphael_sage-e*.pth
                                              ↓
                    Nightly eval (MFCC cosine similarity vs reference)
                                              ↓
                    best_voice_profile.json (promoted weights path)
                                              ↓
                    TTS adapter hot-swaps weights → backend port 9880
                                              ↓
                    /v1/audio/speech → streaming WAV to client
```

### Port Map

| Service | Port | Protocol |
|---------|------|----------|
| GPT-SoVITS backend | 9880 | HTTP (inference API) |
| Raphael TTS adapter | (FastAPI default, typically 8000) | HTTP (`/v1/audio/speech`) |
| Piper server (pi4) | (configured in server.py) | HTTP |

### Key File Paths

- **Voice profile**: `/opt/gpt-sovits/custom_weights/best_voice_profile.json` — stores active weight paths, reference audio, and synthesis parameters (top_k=5, top_p=0.85, temperature=0.55, speed_factor=1.06).
- **Training list**: `/opt/raphael-tts-dataset/train_sage/train.list` — pipe-delimited format: `wav_path|exp_name|lang|transcript`.
- **Eval history**: `/opt/raphael-tts-dataset/nightly_eval/history.jsonl` — append-only JSONL with per-night scores.
- **Inference config**: `/opt/gpt-sovits/repo/GPT_SoVITS/configs/tts_infer.yaml` — written by the trainer to point at the latest S1/S2 weights.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 22:50 UTC.*
