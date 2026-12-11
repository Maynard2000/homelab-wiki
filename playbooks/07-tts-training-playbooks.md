# TTS Training & Voice Model Playbooks

## Overview

The homelab maintains a custom text-to-speech voice — the **"Great Sage"** — across two primary machines. **orin-nano** runs the primary GPT-SoVITS v2 engine for high-quality voice cloning and hosts a FastAPI sidecar adapter. **worker-01** runs a lightweight Piper ONNX-based fallback server. A nightly training loop autonomously fine-tunes the voice model, evaluates it against benchmark prompts, and promotes the best checkpoint automatically.

---

## 1. What Is Installed & Configured

| Component | Host (`IP`) | Path / Service | Purpose |
|-----------|-------------|----------------|---------|
| GPT-SoVITS v2 engine | `orin-nano` | `/opt/gpt-sovits/repo` | Core TTS model (voice cloning + synthesis) |
| Python venv | `orin-nano` | `/opt/gpt-sovits/venv` | Isolated Python 3.10 env with CUDA |
| Training dataset | `orin-nano` | `/opt/raphael-tts-dataset/train_sage` | 8 verified Great Sage clips (WAV) |
| Isolated source audio | `orin-nano` | `/opt/raphael-tts-dataset/isolated` | UVR-separated vocal stems |
| Custom weights | `orin-nano` | `/opt/gpt-sovits/custom_weights` | Trained `.pth` / `.ckpt` checkpoints |
| Nightly eval directory | `orin-nano` | `/opt/raphael-tts-dataset/nightly_eval` | Candidate WAVs, `state.json`, `history.jsonl` |
| TTS adapter (sidecar) | `orin-nano` | `/opt/raphael-multimodal/tts` | FastAPI proxy with DSP & weight hot-swap |
| Nightly training script | `orin-nano` | `nightly_tts_trainer.py` | Fine-tune + eval + promote loop |
| Fine-tune runner | `orin-nano` | `run_sage_finetune.py` | 5-step GPT-SoVITS fine-tune pipeline |
| Piper TTS server | `worker-01` | `/opt/piper/server.py` | Lightweight ONNX fallback synthesis |

---

## 2. What Each Service Does (Plain English)

### GPT-SoVITS v2 Engine (`orin-nano`)

The core synthesis engine. It takes a short reference audio clip (the "Great Sage" voice), extracts phoneme and BERT features, and generates new speech in that voice from arbitrary text. It listens on **port 9880** and exposes endpoints for weight hot-swapping (`set_gpt_weights`, `set_sovits_weights`) and streaming TTS generation.

### TTS Adapter Sidecar (`orin-nano`)

A FastAPI server that sits in front of GPT-SoVITS. It:

- Normalizes "Sage cadence" text (e.g., converting `"Notice."` → `"Notice,"` for natural prosody)
- Loads a voice profile from `/opt/gpt-sovits/custom_weights/best_voice_profile.json`
- Hot-swaps GPT and SoVITS weights on the backend when the profile changes
- Applies DSP post-processing (pitch lift, harmonic shimmer) via `raphael_dsp.json`
- Streams audio chunks back to the caller at **port 8880**

### Nightly Training Loop (`nightly_tts_trainer.py`)

A cron-driven script that:

1. Trims and prepares 8 verified Great Sage clips (highpass filter, silence removal, resample to 32 kHz mono)
2. Runs a 5-step fine-tune via `run_sage_finetune.py`
3. Synthesizes 3 benchmark prompts with the new checkpoint
4. Evaluates quality using MFCC profile similarity against a reference clip
5. Promotes the best checkpoint to `custom_weights/` or rolls back to `backup_prev/`
6. Logs results to `history.jsonl` and updates `state.json`

### Fine-Tune Runner (`run_sage_finetune.py`)

Orchestrates the GPT-SoVITS v2 fine-tuning pipeline in 5 steps:

- **Step 1:** Extract phonemes & BERT features from training clips
- **Step 2:** Fine-tune SoVITS S2 encoder (GPT weights)
- **Step 3:** Fine-tune SoVITS S2 decoder (duration predictor)
- **Step 4:** Fine-tune BERT alignment model
- **Step 5:** Export final `.pth` / `.ckpt` to `custom_weights/`

Uses pretrained models from `gsv-v2final-pretrained/` as the starting point.

### Piper TTS Server (`worker-01`)

A lightweight fallback using ONNX Runtime on CPU. It:

- Uses the `en_US-amy-medium` ONNX model
- Converts text → IPA phonemes via `espeak-ng`
- Applies Raphael DSP: +4% pitch lift, 11ms harmonic shimmer (18% wet)
- Uses tuned inference scales: `noise_scale=0.25`, `length_scale=0.88`, `noise_w=0.30`
- Serves WAV over HTTP (health endpoint at `/health`)

---

## 3. How It's Deployed & Wired Together

### Deployment

The `deploy_tts.yml` Ansible playbook targets `worker-01` and:

- Sets the system clock to a fixed timestamp (for reproducible builds)
- Writes `/opt/piper/server.py` with the full Piper server code
- Restarts the Piper service via `doas`/`sudo`

### Data Flow

```
[User Request]
      │
      ▼
ai-master ──► orin-nano:8880 (TTS Adapter)
                    │
                    ▼
              orin-nano:9880 (GPT-SoVITS v2)
                    │
                    ▼
              [Streaming WAV chunks]
```

- **Primary path:** `ai-master` sends text to `orin-nano:8880` (FastAPI adapter), which proxies to the GPT-SoVITS engine on `127.0.0.1:9880` and streams back audio.
- **Fallback path:** If orin-nano is unavailable, requests route to `worker-01`'s Piper server for lower-quality but always-available synthesis.

### Key Ports

| Service | Port | Protocol |
|---------|------|----------|
| TTS Adapter (FastAPI) | 8880 | HTTP |
| GPT-SoVITS v2 engine | 9880 | HTTP |
| Piper fallback | 5000 | HTTP |

### Training Data Pipeline

1. Source audio lives in `/opt/raphael-tts-dataset/isolated/` (UVR-separated vocal stems from anime episodes)
2. `run_sage_finetune.py` copies clips → applies ffmpeg filters → writes `train.list`
3. GPT-SoVITS consumes `train.list` for feature extraction and training
4. Output checkpoints land in `/opt/gpt-sovits/custom_weights/`
5. `best_voice_profile.json` points the adapter at the current best weights

### Voice Profile

The adapter reads `/opt/gpt-sovits/custom_weights/best_voice_profile.json` which specifies:

- `gpt_weights` / `sovits_weights`: paths to `.pth` files
- `ref_audio_path`: reference clip for voice cloning
- `top_k`, `top_p`, `temperature`: sampling parameters
- `speed_factor`: playback speed multiplier (default 1.06×)

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 07:55 PM EST.*
