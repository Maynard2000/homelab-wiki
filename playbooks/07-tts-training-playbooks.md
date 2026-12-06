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

### TTS Adapter / Sidecar (orin-nano)

A FastAPI application (`tts_adapter_server.py`) that sits in front of the raw GPT-SoVITS backend. It handles:

- **Cadence normalization** — rewrites Sage-style sentence openers ("Notice." → "Notice,") for natural prosody.
- **Weight hot-swap** — reads `/opt/gpt-sovits/custom_weights/best_voice_profile.json` and calls the backend's `set_gpt_weights` / `set_sovits_weights` endpoints when the profile changes, enabling zero-downtime checkpoint promotion.
- **Streaming** — proxies the backend's WAV output in 4 KB chunks via `StreamingResponse` for low-latency playback.
- **DSP** — applies speed-factor adjustment (default 1.06×) and references a Raphael DSP profile at `/opt/raphael-multimodal/tts/kokoro/raphael_dsp.json`.

The adapter exposes `/health` (status + active weights) and `/v1/audio/speech` (POST with `input`, `voice`, `speed`, `stream` fields).

### Autonomous Nightly Trainer (orin-nano)

The script `autonomous_voice_optimizer.py` (formerly `nightly_tts_trainer.py`, now removed) runs a full fine-tune → evaluate → promote cycle:

1. **Prep** — trims and resamples the 8 verified Great Sage clips (IDs 0008–0161) to 32 kHz mono PCM via `ffmpeg`, writing a `train.list` for GPT-SoVITS.
2. **Fine-tune** — invokes GPT-SoVITS's S2 (VITS) and S1 (BERT) training steps using pretrained models from `gsv-v2final-pretrained/`.
3. **Evaluate** — synthesizes 3 benchmark prompts through the live backend on port 9880, extracts MFCC profiles from reference and candidate WAVs, and scores similarity.
4. **Promote** — if the candidate scores above the incumbent, copies new `.pth`/`.ckpt` files into `custom_weights/`, backs up the previous best to `backup_prev/`, and updates `best_voice_profile.json`.
5. **Log** — appends results to `history.jsonl` and updates `state.json` with the current best score and timestamp.

A systemd oneshot service (`raphael-tts-nightly-train.service`) executes this script daily at **03:00** via `raphael-tts-nightly-train.timer`. The service runs as user `maynard` with `LD_LIBRARY_PATH` pointing to CUDA 12.6 and cuDNN libraries inside the venv.

### Piper TTS Server (pi4-worker-01)

A lightweight fallback using the **en_US-amy-medium** ONNX model. The server (`/opt/piper/server.py`) is a `ThreadingHTTPServer` that:

- Converts text to phoneme IDs via `espeak-ng --ipa=3`.
- Runs inference with `onnxruntime` (CPU provider), using tuned scales: `noise_scale=0.25` (deadpan), `length_scale=0.88` (crisp), `noise_w=0.30` (even cadence).
- Applies **Raphael DSP**: +4% pitch lift (youthful/crystalline tone) and an 11 ms harmonic shimmer at 18% wet mix ("Voice of the World" effect).
- Returns raw 16-bit PCM WAV with a proper RIFF header.

---

## 3. How It Is Deployed & Wired Together

### Ansible Playbooks

| Playbook | Target | Key Actions |
|----------|--------|-------------|
| `deploy-gpt-sovits.yml` | orin-nano | Installs system deps (git-lfs, cmake, ffmpeg, sox, CUDA 12.6, cuDNN 9), clones GPT-SoVITS repo, creates venv with JetPack 6 CUDA 12.6 wheels |
| `finetune-gpt-sovits.yml` | orin-nano | Stops `raphael-tts` and `gpt-sovits-backend` to free unified memory, ensures training dir exists, runs initial fine-tune |
| `nightly-tts-train.yml` | orin-nano | Removes deprecated `nightly_tts_trainer.py`, deploys `autonomous_voice_optimizer.py`, creates systemd oneshot service + 03:00 timer |
| `deploy_tts.yml` | pi4-worker-01 | Writes `/opt/piper/server.py` with full Piper + Raphael DSP implementation, restarts service |

### Data Flow & Ports

```
[Client] → :8080/v1/audio/speech → [raphael-tts adapter (FastAPI)]
                                          │
                                          ├─ sync_backend_weights() → :9880/set_gpt_weights
                                          ├─ sync_backend_weights() → :9880/set_sovits_weights
                                          └─ POST :9880/tts → [gpt-sovits-backend]
                                                                    │
                                                                    └─ WAV stream (4KB chunks)
                                          │
                                          └─ normalize_sage_cadence() + speed DSP → [Client]

[Client] → :5000/ → [Piper server (pi4-worker-01)]
                        └─ espeak-ng → ONNX inference → Raphael DSP → WAV
```

### systemd Units (orin-nano)

| Unit | Type | Schedule | ExecStart |
|------|------|----------|-----------|
| `gpt-sovits-backend` | service | always-on | GPT-SoVITS inference API on port 9880 |
| `raphael-tts` | service | always-on | FastAPI adapter (sidecar) |
| `raphael-tts-nightly-train.service` | oneshot | 03:00 daily | `python3 -u autonomous_voice_optimizer.py` |
| `raphael-tts-nightly-train.timer` | timer | daily 03:00 | Triggers the oneshot above |

### Key File Paths & Relationships

- **Source audio** (`/opt/raphael-tts-dataset/isolated/raphael_<id>_(Vocals)_UVR-MDX-NET-Inst_HQ_3.wav`) → trimmed/resampled → **training WAVs** (`train_sage/wavs/sage_<id>.wav`)
- **Training output** → `custom_weights/raphael_sage_e*.pth` (S2) + `raphael_sage-e*.ckpt` (S1)
- **Promotion** → `custom_weights/best_voice_profile.json` → read by adapter → hot-swapped into backend
- **Eval artifacts** → `nightly_eval/cand_*.wav`, `state.json`, `history.jsonl`

The nightly trainer stops both inference services before training (to reclaim the Orin Nano's unified memory), runs the full pipeline, then restarts `gpt-sovits-backend` and writes the inference config (`tts_infer.yaml`) pointing to the latest checkpoint files.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 20:53 UTC.*
