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

A FastAPI application at `/opt/raphael-multimodal/tts` that sits in front of the GPT-SoVITS backend. It provides:

- **Cadence normalization**: Rewrites Sage-style sentence openers (e.g., "Notice." → "Notice,") for consistent delivery.
- **Weight hot-swap**: Reads `/opt/gpt-sovits/custom_weights/best_voice_profile.json` and calls the backend's `/set_gpt_weights` and `/set_sovits_weights` endpoints to load the latest trained checkpoints without restarting the service.
- **DSP post-processing**: Applies pitch and harmonic shimmer effects defined in `/opt/raphael-multimodal/tts/kokoro/raphael_dsp.json`.
- **Streaming**: Chunks backend responses for low-latency playback.

The adapter exposes `/v1/audio/speech` (POST) and `/health` (GET) endpoints.

### Nightly Training Loop (orin-nano)

The script `autonomous_voice_optimizer.py` runs daily at 03:00 via `raphael-tts-nightly-train.timer`. It:

1. Stops inference services (`raphael-tts`, `gpt-sovits-backend`) to free the Orin Nano's unified memory.
2. Fine-tunes the model on 8 verified Great Sage clips using the GPT-SoVITS training pipeline (S1 BERT feature extraction → S2 VITS training).
3. Evaluates the new checkpoint against three benchmark prompts, generating candidate WAVs.
4. Computes MFCC-based similarity scores between the reference voice and synthesized output.
5. Promotes the best checkpoint to `best_voice_profile.json` if it scores higher than the current best (tracked in `state.json` and `history.jsonl`).
6. Restarts inference services.

### Piper TTS Server (pi4-worker-01)

A lightweight fallback running on the Raspberry Pi 4. It uses the **en_US-amy-medium** ONNX model via `onnxruntime` with CPU execution. The server:

- Converts text to phoneme IDs using `espeak-ng`.
- Synthesizes audio with tuned parameters: `noise_scale=0.25` (deadpan), `length_scale=0.88` (crisp), `noise_w=0.30` (even cadence).
- Applies **Raphael DSP**: a +4% pitch lift for a youthful tone and an 11ms harmonic shimmer (18% wet mix) for a "Voice of the World" effect.
- Exposes a simple HTTP server on port **5000** (default) with `/health` and `/synthesize` endpoints.

---

## 3. How It Is Deployed & Wired Together

### Ansible Playbooks

| Playbook | Target | Purpose |
|----------|--------|---------|
| `deploy-gpt-sovits.yml` | orin-nano | Installs system dependencies (CUDA 12.6, cuDNN 9, ffmpeg, sox), clones the GPT-SoVITS repo, creates the Python venv, and installs Jetson-specific wheels. |
| `finetune-gpt-sovits.yml` | orin-nano | Stops inference services, prepares the training directory, and runs the initial fine-tune on the 8 verified clips. |
| `nightly-tts-train.yml` | orin-nano | Deploys `autonomous_voice_optimizer.py`, configures the systemd service and timer (03:00 daily), and ensures the timer is active. |
| `deploy_tts.yml` | pi4-worker-01 | Writes the Piper server script with Raphael DSP tuning and restarts the service. |

### systemd Units & Timer

- **`gpt-sovits-backend.service`**: Runs the GPT-SoVITS inference API on port 9880.
- **`raphael-tts.service`**: Runs the FastAPI adapter sidecar.
- **`raphael-tts-nightly-train.service`**: A `oneshot` unit that executes `autonomous_voice_optimizer.py` with the correct `LD_LIBRARY_PATH` for CUDA libraries.
- **`raphael-tts-nightly-train.timer`**: Triggers the service daily at 03:00.

### Data Flow

1. **Training**: The nightly script reads isolated vocal stems from `/opt/raphael-tts-dataset/isolated`, trims and resamples them with `ffmpeg`, and writes a `train.list` file. It then invokes the GPT-SoVITS training pipeline, which outputs new `.pth` (S2) and `.ckpt` (S1) checkpoints to `/opt/gpt-sovits/custom_weights`.

2. **Evaluation**: After training, the script starts the backend, synthesizes three benchmark prompts, and computes MFCC similarity scores. Results are logged to `history.jsonl` and the best score is stored in `state.json`.

3. **Promotion**: If the new checkpoint scores higher, the script updates `best_voice_profile.json` with the new weight paths. The adapter sidecar reads this file on each request and hot-swaps the backend weights via HTTP calls to `/set_gpt_weights` and `/set_sovits_weights`.

4. **Inference**: Clients send text to the adapter's `/v1/audio/speech` endpoint. The adapter normalizes the text, syncs weights if needed, forwards the request to the backend on port 9880, applies DSP, and streams the audio back.

### Ports & Networking

| Service | Host | Port | Protocol |
|---------|------|------|----------|
| GPT-SoVITS backend | orin-nano | 9880 | HTTP |
| Raphael TTS adapter | orin-nano | (varies) | HTTP |
| Piper TTS server | pi4-worker-01 | 5000 | HTTP |

All services run locally on their respective hosts. The adapter communicates with the backend via `127.0.0.1:9880`. External clients (e.g., the multimodal orchestrator) connect to the adapter or Piper server directly.

### Key Files & Paths

- **Training clips**: `/opt/raphael-tts-dataset/isolated/raphael_XXXX_(Vocals)_UVR-MDX-NET-Inst_HQ_3.wav`
- **Prepared WAVs**: `/opt/raphael-tts-dataset/train_sage/wavs/sage_XXXX.wav`
- **Checkpoints**: `/opt/gpt-sovits/custom_weights/raphael_sage_e*.pth` (S2), `raphael_sage-e*.ckpt` (S1)
- **Best profile**: `/opt/gpt-sovits/custom_weights/best_voice_profile.json`
- **Eval history**: `/opt/raphael-tts-dataset/nightly_eval/history.jsonl`

The system is fully autonomous: no manual intervention is required after the initial fine-tune. The nightly loop ensures the voice model improves over time as new training data is added or as the optimizer explores different hyperparameters.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 06:58 AM EST.*
