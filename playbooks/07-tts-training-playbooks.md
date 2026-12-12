# TTS Training & Voice Model Playbooks

## Overview

The homelab maintains a custom text-to-speech voice — the **"Great Sage"** — across two machines. **orin-nano** runs the primary GPT-SoVITS v2 engine for high-quality voice cloning and hosts a FastAPI sidecar adapter. **worker-01** runs a lightweight Piper ONNX-based fallback server. An autonomous nightly training loop fine-tunes the voice model, evaluates it against benchmark prompts, and promotes the best checkpoint automatically.

---

## 1. What Is Installed & Configured

| Component | Host (`IP`) | Path / Service | Purpose |
|---|---|---|---|
| GPT-SoVITS v2 engine | `orin-nano` | `/opt/gpt-sovits/repo` | Core TTS model (voice cloning + synthesis) |
| Python venv | `orin-nano` | `/opt/gpt-sovits/venv` | Isolated Python 3.10 env with CUDA |
| Training dataset | `orin-nano` | `/opt/raphael-tts-dataset/train_sage` | 8 verified Great Sage clips (WAV) |
| Isolated source audio | `orin-nano` | `/opt/raphael-tts-dataset/isolated` | UVR-separated vocal stems |
| Custom weights | `orin-nano` | `/opt/gpt-sovits/custom_weights` | Trained `.pth` / `.ckpt` checkpoints |
| Nightly eval directory | `orin-nano` | `/opt/raphael-tts-dataset/nightly_eval` | Candidate WAVs, `state.json`, `history.jsonl` |
| TTS adapter (sidecar) | `orin-nano` | `/opt/raphael-multimodal/tts` | FastAPI proxy with DSP & weight hot-swap |
| Autonomous voice optimizer | `orin-nano` | `/opt/raphael-tts-dataset/train_sage/autonomous_voice_optimizer.py` | Fine-tune + eval + promote loop |
| Fine-tune runner | `orin-nano` | `run_sage_finetune.py` | 5-step GPT-SoVITS fine-tune pipeline |
| Piper TTS server | `worker-01` | `/opt/piper/server.py` | Lightweight ONNX fallback synthesis |

> **Note:** The deprecated `nightly_tts_trainer.py` has been removed from `train_sage/` by the `nightly-tts-train.yml` playbook and replaced by `autonomous_voice_optimizer.py`.

---

## 2. What Each Service Does (Plain English)

### GPT-SoVITS v2 (orin-nano, port 9880)

The primary speech engine. It takes text, a reference audio clip of the Great Sage's voice, and synthesizes new speech that sounds like that voice. It runs a GPT-style autoregressive model for prosody and a SoVITS (SoftVC VITS) model for waveform generation. The API accepts parameters like `top_k`, `top_p`, `temperature`, and `speed_factor` to control delivery style.

### TTS Adapter Sidecar (orin-nano, FastAPI)

A thin FastAPI layer (`tts_adapter_server.py`) that sits in front of GPT-SoVITS. It:

- **Normalizes cadence** — rewrites "Notice." → "Notice," to enforce the Great Sage's comma-pause delivery style.
- **Hot-swaps weights** — reads `/opt/gpt-sovits/custom_weights/best_voice_profile.json` and calls GPT-SoVITS's `set_gpt_weights` / `set_sovits_weights` endpoints when a new checkpoint is promoted.
- **Streams audio** — proxies chunked WAV responses from the backend for low-latency playback.
- **Applies DSP** — loads `raphael_dsp.json` for post-processing (pitch, shimmer).

### Autonomous Voice Optimizer (orin-nano)

A nightly script that:

1. Runs `run_sage_finetune.py` (5-step pipeline: phoneme extraction → BERT features → S2 data prep → GPT training → SoVITS training).
2. Synthesizes 3 benchmark prompts using the new checkpoint.
3. Evaluates output quality via **MFCC profile comparison** (Mel-frequency cepstral coefficients — a fingerprint of vocal timbre) against a reference clip.
4. If the candidate scores better than the current best, promotes it by writing `best_voice_profile.json` and backing up the previous weights to `backup_prev/`.
5. Logs results to `history.jsonl` and updates `state.json`.

### Piper TTS Server (worker-01)

A lightweight fallback using the `en_US-amy-medium` ONNX model. It applies custom "Raphael DSP" — a +4% pitch lift and an 11 ms harmonic shimmer (18% wet) — to give the output a crystalline quality. It uses `espeak-ng` for phonemization and `onnxruntime` with CPU inference. Serves WAV over HTTP with a `/health` endpoint.

---

## 3. How It's Deployed & Wired Together

### Ansible Playbooks

| Playbook | Target | Action |
|---|---|---|
| `nightly-tts-train.yml` | `orin-nano` | Removes deprecated trainer, deploys `autonomous_voice_optimizer.py`, configures sudoers for TTS systemctl control |
| `deploy_tts.yml` | `worker-01` | Writes updated `server.py` with DSP tuning, restarts Piper service |

### Data Flow (Training Loop)

1. **Source audio** lives in `/opt/raphael-tts-dataset/isolated/` — UVR-separated vocal stems (no background music).
2. `run_sage_finetune.py` processes 8 clips through ffmpeg (highpass 80 Hz, 32 kHz mono PCM), writes a `train.list`, then runs the 5-step GPT-SoVITS pipeline using pretrained models (`gsv-v2final-pretrained`).
3. New weights land in `/opt/gpt-sovits/custom_weights/`.
4. The optimizer evaluates against 3 benchmark prompts, comparing MFCC embeddings (20 coefficients, mean+std, L2-normalized) of candidate vs. reference.
5. On promotion, `best_voice_profile.json` is updated — the sidecar adapter picks it up on the next request and hot-swaps weights via the GPT-SoVITS API.

### Port Map

- **9880** — GPT-SoVITS inference API (orin-nano, localhost)
- **FastAPI sidecar** — exposed on orin-nano's standard TTS port (proxies to 9880 internally)
- **Piper** — worker-01 HTTP server (fallback synthesis)

### Sudoers & Permissions

The `nightly-tts-train.yml` playbook writes `/etc/sudoers.d/raphael-tts-train` granting user `maynard` passwordless `systemctl` control scoped to TTS services only — no blanket sudo.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **TTS** | Text-to-Speech | The core capability — converting text to the Great Sage's voice |
| **STT** | Speech-to-Text | The inverse pipeline (Whisper); shares audio infrastructure |
| **DSP** | Digital Signal Processing | Pitch shifting, shimmer/echo effects applied post-synthesis |
| **ONNX** | Open Neural Network Exchange | Portable model format used by Piper for CPU inference |
| **MFCC** | Mel-frequency Cepstral Coefficients | Audio fingerprint used to score voice similarity objectively |
| **UVR** | Universal Voice Remover | Tool that separates vocals from background music in source clips |
| **BERT** | Bidirectional Encoder Representations from Transformers | Provides linguistic features for GPT-SoVITS prosody modeling |
| **CUDA** | Compute Unified Device Architecture | NVIDIA GPU platform enabling fast inference on orin-nano

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 06:31 PM EST.*
