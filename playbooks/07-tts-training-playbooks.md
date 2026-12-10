# TTS Training & Voice Model Playbooks

## Overview

The homelab maintains a custom text-to-speech voice — the **"Great Sage"** — across two primary machines. **orin-nano** runs the primary GPT-SoVITS v2 engine for high-quality voice cloning and hosts a FastAPI sidecar adapter. **pi4-worker-01** runs a lightweight Piper ONNX-based fallback server. A nightly training loop autonomously fine-tunes the voice model, evaluates it against benchmark prompts, and promotes the best checkpoint automatically.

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
| Piper TTS server | `pi4-worker-01` | `/opt/piper/server.py` | Lightweight ONNX fallback synthesis |

---

## 2. What Each Service Does (Plain English)

### GPT-SoVITS v2 (orin-nano)

The primary synthesis engine. It takes a short reference audio clip of the Great Sage voice and clones its timbre, cadence, and emotional register to speak arbitrary new text. It runs on port **9880** and exposes endpoints for inference and weight hot-swapping (`set_gpt_weights`, `set_sovits_weights`).

### TTS Adapter Sidecar (orin-nano)

A FastAPI application (`tts_adapter_server.py`) that sits in front of GPT-SoVITS. It:

- Normalizes "Sage cadence" text (e.g., converting `"Notice."` → `"Notice, "`)
- Loads a voice profile from `/opt/gpt-sovits/custom_weights/best_voice_profile.json`
- Hot-swaps GPT and SoVITS weights on the backend when the profile changes
- Streams audio chunks back to callers via `/v1/audio/speech`
- Exposes `/health` with current weight and engine status

### Nightly Training Loop (orin-nano)

`nightly_tts_trainer.py` orchestrates an autonomous fine-tune cycle:

1. **Prepares** 8 verified clips (trimmed, resampled to 32 kHz mono via ffmpeg)
2. **Fine-tunes** GPT-SoVITS using `run_sage_finetune.py` (5-step pipeline: phoneme extraction → BERT features → S2 GPT training → S2 D training → checkpoint export)
3. **Evaluates** the new checkpoint against 3 benchmark prompts by synthesizing audio and comparing MFCC profiles against a reference embedding
4. **Promotes** the best checkpoint to `custom_weights/` if it scores above the current best, backing up the previous winner to `backup_prev/`

State is tracked in `state.json` and append-only `history.jsonl`.

### Piper Fallback Server (pi4-worker-01)

Deployed via `deploy_tts.yml` Ansible playbook. Runs a `ThreadingHTTPServer` using the `en_US-amy-medium` ONNX model with:

- **espeak-ng** phonemization → ID mapping → ONNX inference
- **Raphael DSP**: +4% pitch lift (youthful/crystalline tone) and an 11 ms harmonic shimmer at 18% wet mix
- Synthesis scales: `noise_scale=0.25` (deadpan), `length_scale=0.88` (crisp), `noise_w=0.30` (even cadence)
- Outputs 16-bit PCM WAV with a hand-crafted RIFF header

---

## 3. How It's Deployed & Wired Together

### Ports & Endpoints

| Service | Port | Protocol |
|---------|------|----------|
| GPT-SoVITS engine | 9880 | HTTP (internal) |
| TTS Adapter sidecar | 8080 | HTTP (external) |
| Piper fallback | 5000 | HTTP |

### Data Flow

1. **Caller** → TTS Adapter (`/v1/audio/speech`) on orin-nano
2. Adapter normalizes text, syncs weights to GPT-SoVITS backend (port 9880)
3. GPT-SoVITS synthesizes audio; adapter streams chunks back
4. If orin-nano is unavailable, callers fall back to **pi4-worker-01** Piper server

### Deployment Mechanism

- **pi4-worker-01**: `deploy_tts.yml` Ansible playbook writes `server.py` directly via `raw` module (with privilege escalation via `doas`/`sudo`), sets system clock, and restarts the service.
- **orin-nano**: Scripts are run manually or via cron. The nightly trainer is invoked as a standalone Python process using the isolated venv at `/opt/gpt-sovits/venv/bin/python3`.

### Key File Paths

- Voice profile: `/opt/gpt-sovits/custom_weights/best_voice_profile.json`
- DSP config: `/opt/raphael-multimodal/tts/kokoro/raphael_dsp.json`
- Reference audio (default): `sage_0026_trim.wav`
- Pretrained models: `/opt/gpt-sovits/repo/GPT_SoVITS/pretrained_models/gsv-v2final-pretrained/`

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 09:16 PM EST.*
