# TTS Training & Voice Model Playbooks

## Overview

The homelab maintains a custom text-to-speech voice — the **"Great Sage"** — across two primary machines: **orin-nano** (NVIDIA Jetson Orin Nano, GPU training and inference) and **pi4-worker-01** (Raspberry Pi 4, lightweight fallback). A third node, **z170n** (GTX 1080 Ti), hosts a supplementary Piper training pipeline. The system uses **GPT-SoVITS v2** for high-quality voice cloning on the Orin Nano and **Piper** (ONNX-based) as a lighter-weight server on the Pi 4. A nightly training loop autonomously fine-tunes the voice model, evaluates it against benchmark prompts, and promotes the best checkpoint automatically.

---

## 1. What Is Installed & Configured

| Component | Host (`IP`) | Path / Service | Purpose |
|-----------|-------------|----------------|---------|
| GPT-SoVITS v2 engine | `orin-nano` | `/opt/gpt-sovits/repo` | Core TTS model (voice cloning + synthesis) |
| Python venv | `orin-nano` | `/opt/gpt-sovits/venv` | Isolated Python 3.10 env with CUDA 12.6 |
| Training dataset | `orin-nano` | `/opt/raphael-tts-dataset/train_sage` | 8 verified Great Sage clips (WAV) |
| Isolated source audio | `orin-nano` | `/opt/raphael-tts-dataset/isolated` | UVR-separated vocal stems |
| Custom weights | `orin-nano` | `/opt/gpt-sovits/custom_weights` | Trained `.pth` / `.ckpt` checkpoints |
| Nightly eval directory | `orin-nano` | `/opt/raphael-tts-dataset/nightly_eval` | Candidate WAVs, `state.json`, `history.jsonl` |
| TTS adapter (sidecar) | `orin-nano` | `/opt/raphael-multimodal/tts` | FastAPI proxy with DSP & weight hot-swap |
| Nightly training script | `orin-nano` | `autonomous_voice_optimizer.py` | Fine-tune + eval + promote loop |
| systemd timer | `orin-nano` | `raphael-tts-nightly-train.timer` | Triggers nightly training |
| Piper TTS server | `pi4-worker-01` | `/opt/piper/server.py` | Lightweight ONNX TTS fallback |
| Piper voice model | `pi4-worker-01` | `/opt/piper/voices/en_US-amy-medium.onnx` | Base ONNX voice model |
| Piper training pipeline | `z170n` | `/opt/raphael-train` | Fine-tune pipeline on GTX 1080 Ti |

---

## 2. What Each Service Does (Plain English)

### GPT-SoVITS v2 (orin-nano)

The primary voice engine. It takes a short reference audio clip of the "Great Sage" voice and clones its timbre, cadence, and character to synthesize new speech from arbitrary text. The backend listens on **port 9880** and exposes endpoints for inference (`/tts`), weight swapping (`set_gpt_weights`, `set_sovits_weights`), and health checks.

### TTS Adapter Sidecar (orin-nano)

A **FastAPI** proxy at `/opt/raphael-multimodal/tts/tts_adapter_server.py` that sits in front of GPT-SoVITS. It:

- Normalizes "Great Sage" cadence (e.g., converts `"Notice. text"` → `"Notice, text"`)
- Applies a speed factor (default **1.06×**) and tuned sampling parameters (`top_k=5`, `top_p=0.85`, `temperature=0.55`)
- Hot-swaps GPT and SoVITS weights when a new best checkpoint is promoted
- Streams audio chunks back to callers in 4 KB pieces for low-latency playback
- Exposes `/health` and `/v1/audio/speech` endpoints

### Piper TTS Server (pi4-worker-01)

A lightweight fallback using the `en_US-amy-medium` ONNX model via `onnxruntime` with `CPUExecutionProvider`. The server (`/opt/piper/server.py`) applies custom **Raphael DSP**:

- **+4% pitch lift** for a youthful, crystalline tone
- **11 ms harmonic shimmer** (18% wet mix) for a subtle "Voice of the World" echo effect
- Deadpan delivery via `noise_scale=0.25`, crisp pacing via `length_scale=0.88`

Text is phonemized through `espeak-ng` (IPA mode), mapped to phoneme IDs, and fed to the ONNX session. Output is raw PCM wrapped in a WAV header.

### Nightly Training Loop (orin-nano)

The `autonomous_voice_optimizer.py` script runs a full cycle:

1. **Prepares** 8 verified clips from `/opt/raphael-tts-dataset/isolated` — trims silence, applies highpass at 80 Hz, resamples to 32 kHz mono
2. **Fine-tunes** GPT-SoVITS v2 using pretrained Stage 1 and Stage 2 models (`s2G2333k.pth`, `s1bert25hz` checkpoint) with BERT and HuBERT feature extractors
3. **Evaluates** the candidate against 3 benchmark prompts (e.g., *"Notice, power distribution across all cluster nodes is stable"*)
4. **Scores** output quality using MFCC profile comparison against a reference WAV
5. **Promotes** the best checkpoint to `/opt/gpt-sovits/custom_weights` if it beats the current score, backing up the previous best to `backup_prev/`

### Piper Training Pipeline (z170n)

Deployed via `deploy_raphael_train_z170n.yml`, this playbook installs system dependencies (ffmpeg, espeak-ng, libsndfile, build-essential) and sets up a Python venv at `/opt/raphael-train/.venv`. It downloads a base checkpoint from Hugging Face (`rhasspy/piper-checkpoints`) and fine-tunes the Piper model on the GTX 1080 Ti.

---

## 3. How It's Deployed & Wired Together

### Ansible Playbooks

| Playbook | Target | Action |
|----------|--------|--------|
| `deploy_tts.yml` | `pi4-worker-01` | Writes `server.py`, restarts Piper |
| `deploy_raphael_train_z170n.yml` | `z170n` | Installs deps, sets up training venv |
| `deploy-orin-multimodal.yml` | `orin-nano` | Deploys TTS sidecar adapter |

### Data Flow

1. **Training data** flows from `/opt/raphael-tts-dataset/isolated` (UVR-separated vocals) → ffmpeg preprocessing → `/opt/raphael-tts-dataset/train_sage/wavs/`
2. **Fine-tuning** runs via `run_sage_finetune.py` using the GPT-SoVITS venv, writing experiment logs to `train_sage/logs/raphael_sage/`
3. **Evaluation** hits the GPT-SoVITS backend at `127.0.0.1:9880`, generates candidate WAVs in `nightly_eval/`, and scores them via MFCC cosine similarity
4. **Promotion** copies winning weights to `custom_weights/` and updates `best_voice_profile.json`
5. **Inference** requests arrive at the TTS adapter sidecar → cadence normalization → weight sync → GPT-SoVITS backend → streamed WAV response
6. **Fallback** requests route to `pi4-worker-01`'s Piper server for lightweight synthesis

### Key Ports & Endpoints

- **GPT-SoVITS backend**: `127.0

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 01:58 AM EST.*
